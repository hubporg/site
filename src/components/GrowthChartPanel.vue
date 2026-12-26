<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { Puzzle, Code2, TriangleAlert } from 'lucide-vue-next'

interface BrowserCount {
    chromium?: number
    firefox?: number
}

interface Series {
    key: string
    label: string
    color: string
    values: number[]
}

interface AnimSeries extends Series {
    opacity: number
}

type Dimension = 'browser' | 'version'

const props = defineProps<{
    /** 数据来源：浏览器扩展 / 油猴脚本 */
    source: 'extension' | 'userscript'
    title: string
    /** 版本代际徽章，如 1.x / 0.x */
    badge: string
    /** 当前指标名称，用于疑似刷量文案 */
    metricLabel: string
    /** 疑似刷量的绝对增量门槛，由外层按指标传入 */
    floor: number
    dimension: Dimension
    dates: string[]
    /** 该来源的每日累计合计 */
    total: number[]
    /** 该来源的每日按版本累计（只含应画成折线的官方版本） */
    byVersion: Record<string, number>[]
    /** 每日浏览器分布；接口没有按来源拆分，只有扩展图拿到全量口径，脚本图为 null */
    browser: BrowserCount[] | null
}>()

const TOTAL_COLOR = '#3B82F6'
const VERSION_COLORS = ['#8B5CF6', '#06B6D4', '#F97316', '#EC4899', '#14B8A6', '#EAB308']
const ANOMALY_RATIO = 6
const DUR = 650

// 高度固定；宽度跟随容器，保证左右并排和手机单列时字号都不被缩放
const H = 236
const PAD = { top: 16, right: 16, bottom: 28, left: 48 }
const plotH = H - PAD.top - PAD.bottom

const wrapEl = ref<HTMLDivElement | null>(null)
const svgW = ref(560)
const plotW = computed(() => svgW.value - PAD.left - PAD.right)
let ro: ResizeObserver | null = null

onMounted(() => {
    if (!wrapEl.value) return
    ro = new ResizeObserver((entries) => {
        const w = entries[0]?.contentRect.width
        if (w && w > 0) svgW.value = Math.round(w)
    })
    ro.observe(wrapEl.value)
})

function compareSemver(a: string, b: string) {
    const pa = a.split('.').map(Number)
    const pb = b.split('.').map(Number)
    for (let i = 0; i < Math.max(pa.length, pb.length); i++) {
        const diff = (pa[i] || 0) - (pb[i] || 0)
        if (diff !== 0) return diff
    }
    return 0
}

const hasBrowser = computed(() => Array.isArray(props.browser) && props.browser.length > 0)

const series = computed<Series[]>(() => {
    const list: Series[] = [
        { key: 'total', label: '合计', color: TOTAL_COLOR, values: props.total }
    ]
    if (props.dimension === 'browser') {
        if (hasBrowser.value) {
            const rows = props.browser ?? []
            list.push(
                { key: 'chromium', label: 'Chromium', color: '#A855F7', values: rows.map((b) => b.chromium ?? 0) },
                { key: 'firefox', label: 'Firefox', color: '#F97316', values: rows.map((b) => b.firefox ?? 0) }
            )
        }
        return list
    }
    const versions = new Set<string>()
    for (const day of props.byVersion) {
        for (const v of Object.keys(day)) versions.add(v)
    }
    ;[...versions].sort(compareSemver).forEach((v, i) => {
        list.push({
            key: 'v' + v,
            label: 'v' + v,
            color: VERSION_COLORS[i % VERSION_COLORS.length],
            values: props.byVersion.map((day) => day[v] ?? 0)
        })
    })
    return list
})

const maxYTarget = computed(() => Math.max(1, ...series.value.flatMap((s) => s.values)))

const browserNote = computed(() => {
    if (props.dimension !== 'browser') return ''
    if (!hasBrowser.value) {
        return props.source === 'userscript'
            ? '接口未提供脚本的浏览器分布，仅展示合计'
            : '接口未提供浏览器分布，仅展示合计'
    }
    return 'Chromium / Firefox 为全量口径，接口未按来源细分'
})

// 动画渲染态：切换指标/维度时在数值间插值，形成上下浮动过渡
const display = ref<AnimSeries[]>([])
const displayMaxY = ref(1)
let raf = 0

const easeInOut = (p: number) => (p < 0.5 ? 4 * p * p * p : 1 - Math.pow(-2 * p + 2, 3) / 2)

function animateTo(target: Series[], targetMax: number) {
    cancelAnimationFrame(raf)
    const prev = new Map(display.value.map((s) => [s.key, s]))
    const targetKeys = new Set(target.map((s) => s.key))

    const items = target.map((t) => {
        const cur = prev.get(t.key)
        return {
            key: t.key,
            label: t.label,
            color: t.color,
            fromValues: cur ? cur.values.slice() : t.values.slice(),
            toValues: t.values.slice(),
            fromOpacity: cur ? cur.opacity : 0,
            toOpacity: 1
        }
    })
    for (const cur of display.value) {
        if (!targetKeys.has(cur.key)) {
            items.push({
                key: cur.key,
                label: cur.label,
                color: cur.color,
                fromValues: cur.values.slice(),
                toValues: cur.values.slice(),
                fromOpacity: cur.opacity,
                toOpacity: 0
            })
        }
    }

    const first = display.value.length === 0
    const fromMax = first ? targetMax : displayMaxY.value
    const start = performance.now()

    const step = (now: number) => {
        const p = Math.min(1, (now - start) / DUR)
        const e = easeInOut(p)
        displayMaxY.value = fromMax + (targetMax - fromMax) * e
        display.value = items.map((it) => ({
            key: it.key,
            label: it.label,
            color: it.color,
            opacity: it.fromOpacity + (it.toOpacity - it.fromOpacity) * e,
            values: it.fromValues.map((v, i) => v + (it.toValues[i] - v) * e)
        }))
        if (p < 1) {
            raf = requestAnimationFrame(step)
        } else {
            display.value = items
                .filter((it) => it.toOpacity > 0)
                .map((it) => ({
                    key: it.key,
                    label: it.label,
                    color: it.color,
                    opacity: it.toOpacity,
                    values: it.toValues
                }))
            displayMaxY.value = targetMax
        }
    }
    raf = requestAnimationFrame(step)
}

watch(series, (next) => animateTo(next, maxYTarget.value), { immediate: true })

onUnmounted(() => {
    cancelAnimationFrame(raf)
    ro?.disconnect()
})

function xAt(i: number, n: number) {
    return PAD.left + (n <= 1 ? 0 : (i * plotW.value) / (n - 1))
}

function yAt(v: number) {
    return PAD.top + plotH * (1 - v / displayMaxY.value)
}

function linePath(values: number[]) {
    const n = values.length
    if (!n) return ''
    return values
        .map((v, i) => `${i === 0 ? 'M' : 'L'}${xAt(i, n).toFixed(1)} ${yAt(v).toFixed(1)}`)
        .join(' ')
}

function compact(n: number) {
    if (n >= 1e6) return (n / 1e6).toFixed(1).replace(/\.0$/, '') + 'M'
    if (n >= 1e3) return (n / 1e3).toFixed(n >= 1e4 ? 0 : 1).replace(/\.0$/, '') + 'k'
    return String(Math.round(n))
}

function shortDate(d: string) {
    const parts = d.split('-')
    return parts.length === 3 ? `${parts[1]}/${parts[2]}` : d
}

const gridLines = computed(() => {
    const lines: { y: number; label: string }[] = []
    for (let i = 0; i <= 4; i++) {
        lines.push({
            y: PAD.top + (plotH * i) / 4,
            label: compact(displayMaxY.value * (1 - i / 4))
        })
    }
    return lines
})

const xLabels = computed(() => {
    const n = props.dates.length
    if (!n) return []
    const idxs = [0, Math.round((n - 1) / 4), Math.round((n - 1) / 2), Math.round((3 * (n - 1)) / 4), n - 1]
    return [...new Set(idxs)].map((i) => ({ x: xAt(i, n), label: shortDate(props.dates[i]) }))
})

const hoverIndex = ref<number | null>(null)

const hover = computed(() => {
    const i = hoverIndex.value
    if (i === null || !props.dates[i]) return null
    return {
        x: xAt(i, props.dates.length),
        date: props.dates[i],
        points: display.value.map((s) => ({
            key: s.key,
            label: s.label,
            color: s.color,
            value: Math.round(s.values[i] ?? 0),
            y: yAt(s.values[i] ?? 0)
        }))
    }
})

// 提示框跟随指针：水平跟手、垂直优先放到折线另一侧，并始终夹在图内
const tipEl = ref<HTMLDivElement | null>(null)
const tipPos = ref<{ left: number; top: number } | null>(null)
// 记录当前朝向，折线中点附近加一点迟滞，避免指针微动时提示框上下抖动
let lastBelow: boolean | null = null

function onMove(e: PointerEvent) {
    const n = props.dates.length
    const svg = e.currentTarget as SVGSVGElement
    const rect = svg.getBoundingClientRect()
    if (n < 2 || rect.width === 0 || rect.height === 0) return

    const xs = ((e.clientX - rect.left) * svgW.value) / rect.width
    const ratio = (xs - PAD.left) / plotW.value
    const i = Math.round(ratio * (n - 1))
    hoverIndex.value = Math.min(n - 1, Math.max(0, i))

    // 指针的归一化位置用于水平跟手；像素位置用于把提示框夹在图内
    const x = Math.min(1, Math.max(0, (e.clientX - rect.left) / rect.width))
    const pointerPx = Math.min(rect.height, Math.max(0, e.clientY - rect.top))
    const pointerY = (pointerPx * H) / rect.height

    // 折线整体在指针上方就把提示框放到下方，反之放上方
    const ys = display.value.map((s) => yAt(s.values[i] ?? 0))
    const lineMid = ys.length ? (Math.min(...ys) + Math.max(...ys)) / 2 : pointerY
    let below: boolean
    if (lastBelow === null || Math.abs(pointerY - lineMid) > 12) {
        below = lineMid < pointerY
    } else {
        below = lastBelow
    }

    // 首次还没有 tipEl 时按行数估算高度
    const tipH = tipEl.value?.offsetHeight ?? (display.value.length + 1) * 19 + 16
    const gap = 12
    const margin = 6
    if (e.pointerType === 'touch') {
        // 触屏优先放在手指上方（手指会挡住下方），上方放不下再退回原朝向
        if (pointerPx - gap - tipH >= margin) below = false
    }
    const topPx = below ? pointerPx + gap : pointerPx - gap - tipH
    // 上下都放不下完整提示框时就近贴边，不溢出到图下方的告警条和说明上
    const maxTop = Math.max(margin, rect.height - margin - tipH)

    lastBelow = below
    tipPos.value = { left: x * 100, top: Math.min(Math.max(topPx, margin), maxTop) }
}

function onLeave() {
    hoverIndex.value = null
    tipPos.value = null
    lastBelow = null
}

function median(values: number[]) {
    const sorted = [...values].sort((a, b) => a - b)
    const mid = sorted.length >> 1
    return sorted.length % 2 ? sorted[mid] : (sorted[mid - 1] + sorted[mid]) / 2
}

// 疑似刷量检测：接口返回的是累计快照，先差分出每日新增，再和此前 7 天的日增中位数比较
// 每个来源只看自己的合计序列，互不影响
const anomaly = computed(() => {
    const values = props.total
    if (values.length < 9) return null
    const deltas: number[] = []
    for (let i = 1; i < values.length; i++) deltas.push(values[i] - values[i - 1])
    let latest: { date: string; delta: number; baseline: number; ratio: number } | null = null
    for (let i = 7; i < deltas.length; i++) {
        const baseline = median(deltas.slice(i - 7, i))
        const delta = deltas[i]
        // 绝对增量够大，且远超近期常态，才判为疑似刷量
        if (delta >= props.floor && delta >= baseline * ANOMALY_RATIO) {
            latest = {
                date: props.dates[i + 1],
                delta,
                baseline,
                ratio: delta / Math.max(1, baseline)
            }
        }
    }
    return latest
})

const anomalyText = computed(() => {
    const a = anomaly.value
    if (!a) return null
    return {
        date: a.date,
        label: props.metricLabel,
        delta: Math.round(a.delta).toLocaleString(),
        ratio: a.ratio >= 10 ? String(Math.round(a.ratio)) : a.ratio.toFixed(1)
    }
})
</script>

<template>
    <div class="min-w-0" :data-chart-source="source">
        <div class="flex flex-wrap items-center gap-2 mb-2">
            <Puzzle v-if="source === 'extension'" class="h-4 w-4 text-brand-500" />
            <Code2 v-else class="h-4 w-4 text-accent" />
            <h4 class="text-sm font-semibold">{{ title }}</h4>
            <span
                class="text-[10px] font-mono text-soft rounded border border-ink-200 dark:border-ink-800 px-1.5 py-px">{{
                    badge }}</span>
        </div>

        <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-xs font-mono text-soft mb-2 min-h-[1rem]">
            <span v-for="s in series" :key="s.key" class="inline-flex items-center gap-1.5">
                <span class="h-2 w-2 rounded-full" :style="{ backgroundColor: s.color }" />
                {{ s.label }} {{ (s.values.at(-1) ?? 0).toLocaleString() }}
            </span>
        </div>

        <p v-if="browserNote" class="text-[11px] leading-relaxed text-soft mb-2">{{ browserNote }}</p>

        <div ref="wrapEl" class="relative">
            <svg :viewBox="`0 0 ${svgW} ${H}`" data-chart-svg
                class="block w-full h-auto text-ink-200 dark:text-ink-800" @pointermove="onMove"
                @pointerdown="onMove" @pointerleave="onLeave" @pointercancel="onLeave">
                <g>
                    <line v-for="(g, i) in gridLines" :key="'grid' + i" :x1="PAD.left" :x2="svgW - PAD.right"
                        :y1="g.y" :y2="g.y" stroke="currentColor" stroke-width="1" />
                </g>

                <g class="fill-ink-400 font-mono" font-size="10">
                    <text v-for="(g, i) in gridLines" :key="'yl' + i" :x="PAD.left - 8" :y="g.y + 3"
                        text-anchor="end">{{ g.label }}</text>
                </g>

                <path v-for="s in display" :key="'line-' + s.key" :d="linePath(s.values)" fill="none"
                    :stroke="s.color" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"
                    :style="{ opacity: s.opacity }" vector-effect="non-scaling-stroke" />

                <g class="fill-ink-400 font-mono" font-size="10">
                    <text v-for="(l, i) in xLabels" :key="'xl' + i" :x="l.x" :y="H - 8"
                        text-anchor="middle">{{ l.label }}</text>
                </g>

                <g v-if="hover">
                    <line :x1="hover.x" :x2="hover.x" :y1="PAD.top" :y2="PAD.top + plotH" stroke="currentColor"
                        stroke-width="1" stroke-dasharray="3 3" />
                    <circle v-for="p in hover.points" :key="'dot-' + p.key" :cx="hover.x" :cy="p.y" r="3.5"
                        :fill="p.color" :style="{ opacity: p.value === 0 ? 0.35 : 1 }" />
                </g>
            </svg>

            <div v-if="hover && tipPos" ref="tipEl" data-chart-tooltip
                class="pointer-events-none absolute z-10 whitespace-nowrap rounded-lg border border-ink-200 dark:border-ink-800 bg-white/95 dark:bg-ink-950/95 backdrop-blur px-3 py-2 text-xs shadow-soft"
                :style="{
                    left: `clamp(96px, ${tipPos.left}%, calc(100% - 96px))`,
                    top: `${tipPos.top}px`,
                    transform: 'translate(-50%, 0)'
                }">
                <p class="font-mono text-soft mb-1">{{ hover.date }}</p>
                <p v-for="p in hover.points" :key="'tip-' + p.key" class="font-mono flex items-center gap-1.5">
                    <span class="h-2 w-2 rounded-full" :style="{ backgroundColor: p.color }" />
                    {{ p.label }} {{ p.value.toLocaleString() }}
                </p>
            </div>
        </div>

        <div v-if="anomalyText" data-chart-anomaly
            class="mt-3 flex items-start gap-2 rounded-md border border-amber-500/30 bg-amber-500/10 px-3 py-2 text-xs text-amber-700 dark:text-amber-400">
            <TriangleAlert class="h-3.5 w-3.5 mt-[1px] flex-shrink-0" />
            <p class="leading-relaxed">
                疑似接口被刷量：{{ anomalyText.date }}「{{ anomalyText.label }}」单日新增 <span class="font-mono">{{
                    anomalyText.delta }}</span>，约为近期常态的 {{ anomalyText.ratio }} 倍，折线趋势仅供参考。
            </p>
        </div>
    </div>
</template>
