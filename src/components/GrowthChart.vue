<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { TrendingUp, Loader2, AlertCircle } from 'lucide-vue-next'
import GrowthChartPanel from '@/components/GrowthChartPanel.vue'

interface BrowserCount {
    chromium?: number
    firefox?: number
}

interface DayData {
    total_jumps?: number
    total_installs?: number
    jumps_by_browser?: BrowserCount
    installs_by_browser?: BrowserCount
    jumps_by_version?: Record<string, number>
    installs_by_version?: Record<string, number>
    jumps_by_source?: Record<string, number>
    installs_by_source?: Record<string, number>
    jumps_by_source_version?: Record<string, Record<string, number>>
    installs_by_source_version?: Record<string, Record<string, number>>
}

interface DayRecord {
    date: string
    data: DayData
}

interface Payload {
    records: DayRecord[]
}

type Metric = 'jumps' | 'installs'
type Dimension = 'browser' | 'version'
type SourceKey = 'extension' | 'userscript'

interface SourceTrend {
    total: number[]
    byVersion: Record<string, number>[]
    browser: BrowserCount[] | null
}

const props = withDefaults(defineProps<{
    /** 官方扩展主版本，拿不到发布清单时用于回退判断 */
    extensionMajor?: number
    /** GitHub Releases 实际正式发布过的扩展版本号；拿不到时为 null，退回主版本判断。油猴脚本不适用 */
    extensionReleases?: string[] | null
}>(), { extensionMajor: 1 })

const URL = 'https://hubp.tbedu.top/last60days.json'
const CACHE_KEY = 'hubp:last60days'
const TTL_MS = 60 * 60 * 1000

const metrics: { key: Metric; label: string }[] = [
    { key: 'jumps', label: '加速跳转' },
    { key: 'installs', label: '安装更新' }
]
// 判定疑似刷量时的绝对门槛：跳转和安装的量级差一个数量级
const ANOMALY_ABS_FLOOR: Record<Metric, number> = { jumps: 3000, installs: 1000 }
const dimensions: { key: Dimension; label: string }[] = [
    { key: 'browser', label: '按浏览器' },
    { key: 'version', label: '按版本' }
]

const records = ref<DayRecord[]>([])
const metric = ref<Metric>('jumps')
const dimension = ref<Dimension>('browser')
const loading = ref(true)
const error = ref<string | null>(null)

function readCache(): { t: number; records: DayRecord[] } | null {
    try {
        const raw = localStorage.getItem(CACHE_KEY)
        if (!raw) return null
        const c = JSON.parse(raw) as { t: number; records: DayRecord[] }
        if (!c || typeof c.t !== 'number' || !Array.isArray(c.records)) return null
        return c
    } catch {
        return null
    }
}

async function load() {
    loading.value = true
    error.value = null
    try {
        const cached = readCache()
        if (cached && Date.now() - cached.t < TTL_MS) {
            records.value = cached.records
            return
        }
        const res = await fetch(URL, { cache: 'no-cache' })
        if (!res.ok) throw new Error(`HTTP ${res.status}`)
        const json = (await res.json()) as Payload
        const list = Array.isArray(json.records) ? json.records : []
        records.value = list
        try {
            localStorage.setItem(CACHE_KEY, JSON.stringify({ t: Date.now(), records: list }))
        } catch {
            /* quota exceeded / disabled */
        }
    } catch (e) {
        error.value = e instanceof Error ? e.message : '加载失败'
    } finally {
        loading.value = false
    }
}

onMounted(load)

const dates = computed(() => records.value.map((r) => r.date))
const metricLabel = computed(() => metrics.find((m) => m.key === metric.value)?.label ?? '')
const anomalyFloor = computed(() => ANOMALY_ABS_FLOOR[metric.value])

function isSemver(v: string) {
    return /^\d+(\.\d+)*$/.test(v)
}

// 旧快照没有 by_source 字段，只能按主版本回推：0.x 是油猴脚本，1.x 是浏览器扩展
function isUserscriptVersion(v: string) {
    return isSemver(v) && Number(v.split('.')[0]) === 0
}

// 扩展官方版本：只认 GitHub Releases 实际正式发布过的版本号；拿不到清单时退回主版本判断。
// 油猴脚本版本不走这套发布白名单
function isOfficialExtensionVersion(v: string) {
    if (!isSemver(v)) return false
    const released = props.extensionReleases
    if (released && released.length) return released.includes(v)
    const major = Number(v.split('.')[0])
    return major > 0 && major <= props.extensionMajor
}

function pickVersions(src: Record<string, number>, keep: (v: string) => boolean) {
    const out: Record<string, number> = {}
    for (const [v, n] of Object.entries(src)) {
        if (keep(v)) out[v] = n ?? 0
    }
    return out
}

// 左右两图分别取接口里的来源数据；来源拆分字段是后加的，旧快照按版本号回推：
// 0.x 都算油猴脚本，其余（含 unknown 版本）归浏览器扩展，保证历史曲线能衔接上
const panels = computed<Record<SourceKey, SourceTrend>>(() => {
    const extension: SourceTrend = { total: [], byVersion: [], browser: [] }
    const userscript: SourceTrend = { total: [], byVersion: [], browser: null }
    const extBrowser: BrowserCount[] = []
    const jumps = metric.value === 'jumps'

    for (const r of records.value) {
        const d = r.data
        const total = (jumps ? d.total_jumps : d.total_installs) ?? 0
        const byVersionAll = (jumps ? d.jumps_by_version : d.installs_by_version) ?? {}
        const bySource = jumps ? d.jumps_by_source : d.installs_by_source
        const bySourceVersion = jumps ? d.jumps_by_source_version : d.installs_by_source_version
        const browserCount = (jumps ? d.jumps_by_browser : d.installs_by_browser) ?? {}

        if (bySource) {
            extension.total.push(bySource.extension ?? 0)
            userscript.total.push(bySource.userscript ?? 0)
        } else {
            const script = pickVersions(byVersionAll, isUserscriptVersion)
            const scriptTotal = Object.values(script).reduce((sum, n) => sum + n, 0)
            extension.total.push(Math.max(0, total - scriptTotal))
            userscript.total.push(scriptTotal)
        }

        if (bySourceVersion) {
            extension.byVersion.push(pickVersions(bySourceVersion.extension ?? {}, isOfficialExtensionVersion))
            // 脚本版本不过滤：来源已是 userscript，只排除 unknown、非版本号等无法成线的键
            userscript.byVersion.push(pickVersions(bySourceVersion.userscript ?? {}, isSemver))
        } else {
            // 旧快照按版本号回推来源归属；历史脚本版本均为 0.x
            extension.byVersion.push(pickVersions(byVersionAll, isOfficialExtensionVersion))
            userscript.byVersion.push(pickVersions(byVersionAll, isUserscriptVersion))
        }

        // 接口的浏览器分布没有按来源细分，只能给扩展图当全量口径；脚本图只画合计
        extBrowser.push(browserCount)
    }

    extension.browser = extBrowser
    return { extension, userscript }
})
</script>

<template>
    <div class="card p-5">
        <div class="flex flex-wrap items-center gap-2 mb-3">
            <div class="flex items-center gap-2 mr-auto">
                <TrendingUp class="h-4 w-4 text-brand-500" />
                <h3 class="text-sm font-semibold">近 60 天增长趋势</h3>
            </div>
            <div class="flex items-center gap-1 rounded-md border border-ink-200 dark:border-ink-800 p-0.5 text-xs">
                <button v-for="m in metrics" :key="m.key" class="px-2.5 py-1 rounded transition-colors"
                    :class="metric === m.key
                        ? 'bg-brand-500/10 text-brand-600 dark:text-brand-400'
                        : 'text-soft hover:text-ink-900 dark:hover:text-ink-100'"
                    @click="metric = m.key">
                    {{ m.label }}
                </button>
            </div>
            <div class="flex items-center gap-1 rounded-md border border-ink-200 dark:border-ink-800 p-0.5 text-xs">
                <button v-for="d in dimensions" :key="d.key" class="px-2.5 py-1 rounded transition-colors"
                    :class="dimension === d.key
                        ? 'bg-brand-500/10 text-brand-600 dark:text-brand-400'
                        : 'text-soft hover:text-ink-900 dark:hover:text-ink-100'"
                    @click="dimension = d.key">
                    {{ d.label }}
                </button>
            </div>
        </div>

        <div v-if="loading" class="h-[220px] flex items-center justify-center text-soft text-sm gap-2">
            <Loader2 class="h-4 w-4 animate-spin" />
            正在加载趋势数据…
        </div>
        <div v-else-if="error" class="h-[220px] flex items-center justify-center text-soft text-sm gap-2">
            <AlertCircle class="h-4 w-4 text-orange-500" />
            趋势数据暂不可用（{{ error }}）
        </div>

        <div v-else class="grid lg:grid-cols-2">
            <!-- 左：浏览器扩展；右：油猴脚本。两图纵轴各自独立，脚本量级小也能看清 -->
            <div class="min-w-0 lg:pr-5">
                <GrowthChartPanel
                    source="extension"
                    title="浏览器扩展"
                    :badge="`${props.extensionMajor}.x`"
                    :metric-label="metricLabel"
                    :floor="anomalyFloor"
                    :dimension="dimension"
                    :dates="dates"
                    :total="panels.extension.total"
                    :by-version="panels.extension.byVersion"
                    :browser="panels.extension.browser"
                />
            </div>
            <div class="min-w-0 border-t border-ink-200 dark:border-ink-800 pt-4 mt-4 lg:mt-0 lg:pt-0 lg:border-t-0 lg:border-l lg:pl-5">
                <GrowthChartPanel
                    source="userscript"
                    title="油猴脚本"
                    badge="0.x"
                    :metric-label="metricLabel"
                    :floor="anomalyFloor"
                    :dimension="dimension"
                    :dates="dates"
                    :total="panels.userscript.total"
                    :by-version="panels.userscript.byVersion"
                    :browser="null"
                />
            </div>
        </div>

        <p class="text-xs text-soft mt-3 font-mono">
            数据源 hubp.tbedu.top/last60days.json · 每日累计快照 · 本地缓存 1 小时 · 左右纵轴各自独立
        </p>
    </div>
</template>
