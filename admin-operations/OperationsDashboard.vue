<!-- 经营概览工作台（遵循美拓 60-30-7-3 Bento 卡片、黑色毛玻璃分段切换与 9 档字阶；页面零说明废话，口径说明仅保留于代码注释） -->
<!-- 统计口径说明（仅代码内部留存）：
     1. 期间指标（财务核心指标、趋势图、经营明细、分布图、业务排行）按所选北京时间日期范围统计；
     2. 账户与资源快照展示更新时实时总量与可用余额，不随日期筛选回溯；
     3. 各趋势分组独立单位，不同来源分别汇总，不计算现金利润；任务统计仅涵盖接入统一任务记录的顶层任务。 -->
<template>
    <div class="operations-dashboard">
        <!-- 顶部筛选与刷新控制栏（首屏直接进入业务操作，不重复渲染页面大标题） -->
        <section class="operations-toolbar" aria-label="统计日期筛选">
            <div class="operations-toolbar__left">
                <div class="segment-pill" role="group" aria-label="统计时间范围">
                    <button
                        v-for="item in ranges"
                        :key="item.value"
                        type="button"
                        class="segment-pill__btn"
                        :aria-pressed="range === item.value"
                        @click="selectRange(item.value)"
                    >
                        {{ item.label }}
                    </button>
                </div>
                <div v-if="range === 'custom'" class="custom-range">
                    <el-date-picker
                        v-model="dates"
                        type="daterange"
                        class="pc-library-filter"
                        value-format="YYYY-MM-DD"
                        format="YYYY-MM-DD"
                        range-separator="至"
                        start-placeholder="开始日期"
                        end-placeholder="结束日期"
                        :disabled-date="futureDate"
                        aria-label="自定义统计日期"
                    />
                    <el-button type="primary" @click="applyDates">查询</el-button>
                </div>
            </div>
            <div class="refresh-area">
                <span class="refresh-time">{{ rangeText }}</span>
                <span class="refresh-divider" aria-hidden="true"></span>
                <span class="refresh-time">{{ updatedText }}</span>
                <el-button :loading="loading" @click="refresh">刷新数据</el-button>
            </div>
            <p v-if="dateError" class="error-text" role="alert">
                {{ dateError }}
            </p>
        </section>

        <section v-if="error" class="operations-panel failure" role="alert">
            <h2>运营数据加载失败</h2>
            <p>{{ error }}</p>
            <el-button type="primary" @click="refresh">重试</el-button>
        </section>

        <div
            v-if="loading && !data"
            class="operations-panel"
            aria-busy="true"
            aria-label="正在加载运营数据"
        >
            <el-skeleton :rows="8" animated />
        </div>

        <template v-if="data">
            <el-alert
                v-if="data.status === 'error'"
                title="统计来源暂不可用，请刷新重试"
                type="warning"
                :closable="false"
                show-icon
            />

            <!-- 期间财务核心指标（4 列纯白 Bento 卡片 + tabular-nums 28px 大数字） -->
            <section class="headline-metrics" aria-label="期间财务核心指标">
                <article
                    v-for="item in metricLayout.highlights"
                    :key="item.key"
                    class="headline-card"
                    :style="metricAccent(item.tone)"
                >
                    <div class="headline-topline">
                        <span class="metric-badge" aria-hidden="true">
                            <el-icon :size="20">
                                <component :is="metricIcons[item.icon]" />
                            </el-icon>
                        </span>
                        <el-tooltip :content="metricHelp(item.metric)" placement="top">
                            <span
                                class="metric-info"
                                tabindex="0"
                                :aria-label="metricHelp(item.metric)"
                            >
                                <el-icon :size="16"><InfoFilled /></el-icon>
                            </span>
                        </el-tooltip>
                    </div>
                    <h2 class="headline-label">
                        {{ item.metric?.label || item.label }}
                    </h2>
                    <div class="headline-value">
                        <span
                            v-if="item.key !== 'paid_orders' && item.metric?.value != null"
                            class="headline-currency"
                            >¥</span
                        >
                        <span>{{ formatHeadlineValue(item.metric?.value, item.key) }}</span>
                        <small>{{ item.metric?.unit || item.unit }}</small>
                    </div>
                    <div class="headline-footer">
                        <div
                            class="headline-comparison"
                            :class="`is-${metricComparison(item.metric).state}`"
                        >
                            <span>{{ metricComparison(item.metric).label }}</span>
                            <b v-if="metricComparison(item.metric).value">
                                <el-icon aria-hidden="true">
                                    <TopRight v-if="metricComparison(item.metric).state === 'up'" />
                                    <BottomRight
                                        v-else-if="metricComparison(item.metric).state === 'down'"
                                    />
                                    <Minus v-else />
                                </el-icon>
                                {{ metricComparison(item.metric).value }}
                            </b>
                        </div>
                        <p class="headline-previous">
                            {{ metricComparison(item.metric).previous || '\u00A0' }}
                        </p>
                    </div>
                </article>
            </section>

            <!-- 业务趋势（标题与黑色毛玻璃分段页签同行，零多余文字占用视口） -->
            <section class="operations-panel trend-panel">
                <div class="panel-heading">
                    <h2>业务趋势</h2>
                    <div class="segment-pill" role="tablist" aria-label="业务趋势分类">
                        <button
                            v-for="item in trendGroups"
                            :key="item.key"
                            type="button"
                            role="tab"
                            class="segment-pill__btn"
                            :aria-selected="trendKey === item.key"
                            @click="trendKey = item.key"
                        >
                            {{ item.label }}
                        </button>
                    </div>
                </div>
                <v-charts
                    v-if="currentSeries.length"
                    class="trend-chart"
                    :option="trendOption"
                    autoresize
                    :update-options="{ notMerge: true }"
                    :aria-label="trendDescription"
                />
                <el-empty v-else :image-size="64" description="暂无趋势数据" />
            </section>

            <!-- 期间经营明细（纯白面板 + 无边框冷灰平铺子格，禁止卡片套卡片） -->
            <section class="operations-panel business-metrics" aria-label="期间经营明细">
                <div class="panel-heading">
                    <h2>期间经营明细</h2>
                    <span class="panel-meta">
                        {{ data.range.start_date }} 至 {{ data.range.end_date }}
                    </span>
                </div>
                <dl class="detail-metrics-grid">
                    <div
                        v-for="item in detailMetrics"
                        :key="item.metric.key"
                        class="detail-metric"
                        :style="{ '--detail-span': item.span }"
                    >
                        <span class="detail-category">{{ item.category }}</span>
                        <dt>
                            <span>{{ item.metric.label }}</span>
                            <el-tooltip :content="metricHelp(item.metric)" placement="top">
                                <span
                                    class="metric-info"
                                    tabindex="0"
                                    :aria-label="metricHelp(item.metric)"
                                >
                                    <el-icon :size="14"><InfoFilled /></el-icon>
                                </span>
                            </el-tooltip>
                        </dt>
                        <dd class="detail-value">
                            {{ formatValue(item.metric.value, item.metric.unit === '%' ? 2 : 6) }}
                            <small>{{ item.metric.unit }}</small>
                        </dd>
                        <dd class="detail-comparison">
                            <span>{{ metricComparison(item.metric).label }}</span>
                            <b v-if="metricComparison(item.metric).value">
                                {{ metricComparison(item.metric).value }}
                            </b>
                        </dd>
                    </div>
                </dl>
            </section>

            <!-- 账户与资源快照 -->
            <section class="operations-panel snapshot-panel">
                <div class="panel-heading">
                    <h2>账户与资源快照</h2>
                    <span class="snapshot-time">
                        <el-icon aria-hidden="true"><Clock /></el-icon>
                        {{ updatedText }}
                    </span>
                </div>
                <dl class="snapshot-grid">
                    <div v-for="metric in snapshots" :key="metric.key" class="snapshot-item">
                        <dt>
                            <span>{{ metric.label }}</span>
                            <el-tooltip :content="metricHelp(metric)" placement="top">
                                <span
                                    class="metric-info"
                                    tabindex="0"
                                    :aria-label="metricHelp(metric)"
                                >
                                    <el-icon :size="14"><InfoFilled /></el-icon>
                                </span>
                            </el-tooltip>
                        </dt>
                        <dd>
                            {{ formatValue(metric.value, 6) }}
                            <small>{{ metric.unit }}</small>
                        </dd>
                        <span v-if="metric.status !== 'ready'" class="snapshot-unavailable">
                            暂不可用
                        </span>
                    </div>
                </dl>
            </section>

            <!-- 分布统计 3 列 Bento 卡 -->
            <div class="distribution-grid">
                <section v-for="item in distributions" :key="item.key" class="operations-panel">
                    <div class="panel-heading">
                        <h2>{{ item.label }}</h2>
                        <span class="panel-meta">{{ item.unit }}</span>
                    </div>
                    <v-charts
                        v-if="item.status === 'ready' && item.data.some((row) => row.value > 0)"
                        class="pie-chart"
                        :option="pieOption(item)"
                        autoresize
                        :update-options="{ notMerge: true }"
                        :aria-label="chartSummary(item.label, item.data, item.unit)"
                    />
                    <el-empty
                        v-else
                        :image-size="64"
                        :description="item.status === 'ready' ? '暂无数据' : '暂不可用'"
                    />
                </section>
            </div>

            <!-- 业务排行（标题与黑色毛玻璃切换同行 + 14px 表格） -->
            <section class="operations-panel">
                <div class="panel-heading">
                    <h2>业务排行</h2>
                    <div class="segment-pill" role="tablist" aria-label="业务排行维度">
                        <button
                            v-for="item in rankings"
                            :key="item.key"
                            type="button"
                            role="tab"
                            class="segment-pill__btn"
                            :aria-selected="rankingKey === item.key"
                            @click="rankingKey = item.key"
                        >
                            {{ item.label }}
                        </button>
                    </div>
                </div>
                <el-table
                    :data="currentRanking?.rows || []"
                    :empty-text="
                        currentRanking?.status === 'ready' ? '暂无排行数据' : '统计暂不可用'
                    "
                    table-layout="auto"
                >
                    <el-table-column type="index" label="排名" width="72" />
                    <el-table-column
                        prop="name"
                        label="名称"
                        min-width="160"
                        show-overflow-tooltip
                    />
                    <el-table-column
                        :label="`${currentRanking?.key === 'apps_by_points' || currentRanking?.key === 'tenants_by_points' ? '租户已结算点数' : '任务量'}（${currentRanking?.unit || ''}）`"
                        min-width="200"
                    >
                        <template #default="{ row }">
                            <div class="ranking-value">
                                <el-progress
                                    :percentage="rankPercent(row.value)"
                                    :show-text="false"
                                />
                                <b>{{ formatValue(row.value, 6) }}</b>
                            </div>
                        </template>
                    </el-table-column>
                    <el-table-column
                        v-if="currentRanking?.key === 'apps_by_points'"
                        label="用户已结算点数"
                        min-width="150"
                    >
                        <template #default="{ row }">
                            {{ formatValue(row.secondary_value, 6) }}
                        </template>
                    </el-table-column>
                </el-table>
            </section>
        </template>
    </div>
</template>

<script setup lang="ts">
import {
    computed,
    onActivated,
    onDeactivated,
    onBeforeUnmount,
    onMounted,
    ref,
    watch
} from 'vue'
import { LineChart, PieChart } from 'echarts/charts'
import {
    AriaComponent,
    GridComponent,
    LegendComponent,
    TooltipComponent
} from 'echarts/components'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import vCharts from 'vue-echarts'
import {
    Wallet,
    VideoPlay,
    CircleCheck,
    User,
    Coin,
    ShoppingBag,
    DataAnalysis,
    InfoFilled,
    TopRight,
    BottomRight,
    Minus,
    Clock
} from '@element-plus/icons-vue'
import {
    metricComparison,
    formatHeadlineValue,
    detailColumnSpans
} from './metric-presentation'
import type {
    Distribution,
    Metric,
    OperationsData,
    OperationsParams,
    Ranking
} from './model'
import { chartSummary, trendGroups, organizeMetrics } from './model'
import type { MetricTone } from './model'
import { createRequestScope, formatValue, validateDateRange } from './request'

use([
    CanvasRenderer,
    LineChart,
    PieChart,
    AriaComponent,
    GridComponent,
    LegendComponent,
    TooltipComponent
])

const props = defineProps<{
    scope: 'platform' | 'tenant'
    loader: (params: OperationsParams) => Promise<OperationsData>
    identity: string
    getIdentity: () => string
    theme: {
        primary: string
        success: string
        warning: string
        danger: string
        info: string
    }
    dark: boolean
}>()
const data = ref<OperationsData | null>(null),
    loading = ref(false),
    error = ref('')
const range = ref('7d'),
    dates = ref<string[] | null>(null),
    dateError = ref(''),
    trendKey = ref('cash'),
    rankingKey = ref('apps_by_tasks')
const ranges = [
    { value: 'today', label: '今天' },
    { value: 'yesterday', label: '昨天' },
    { value: '7d', label: '近7天' },
    { value: '30d', label: '近30天' },
    { value: 'custom', label: '自定义' }
]
const requests = createRequestScope(props.getIdentity)
let alive = true
let wasDeactivated = false
const updatedText = computed(() =>
    data.value
        ? new Date(data.value.updated_at * 1000).toLocaleString('zh-CN', {
              timeZone: 'Asia/Shanghai',
              hour12: false
          })
        : '—'
)
const rangeText = computed(() =>
    data.value
        ? `${data.value.range.start_date} 至 ${data.value.range.end_date}`
        : '—'
)
const metricLayout = computed(() =>
    organizeMetrics(data.value?.metrics || [], props.scope)
)
const detailMetrics = computed(() => {
    const items = metricLayout.value.groups.flatMap((group) =>
        group.metrics.map((metric) => ({ metric, category: group.label }))
    )
    const spans = detailColumnSpans(items.length)
    return items.map((item, index) => ({ ...item, span: spans[index] }))
})
const metricIcons = {
    wallet: Wallet,
    task: VideoPlay,
    success: CircleCheck,
    account: User,
    points: Coin,
    trade: ShoppingBag,
    activity: DataAnalysis
}
const metricAccent = (tone: MetricTone) => ({
    '--metric-accent': props.theme[tone]
})
const snapshots = computed(() => metricLayout.value.snapshots)
const palette = computed(() => [
    props.theme.primary,
    props.theme.success,
    props.theme.warning,
    props.theme.danger,
    props.theme.info
])
const reducedMotion = ref(
    typeof window !== 'undefined' &&
        window.matchMedia('(prefers-reduced-motion: reduce)').matches
)
let motion: MediaQueryList | undefined
const motionChanged = (event: MediaQueryListEvent) => {
    reducedMotion.value = event.matches
}
const chartTokens = ref({ text: '#59595f', border: 'rgba(30, 35, 51, 0.08)' })
function readChartTokens() {
    const styles = window.getComputedStyle(document.documentElement)
    chartTokens.value = {
        text:
            styles.getPropertyValue('--pc-vi-text-secondary').trim() ||
            styles.getPropertyValue('--el-text-color-regular').trim() ||
            (props.dark ? '#c7cad4' : '#59595f'),
        border:
            styles.getPropertyValue('--pc-vi-separator').trim() ||
            styles.getPropertyValue('--el-border-color-light').trim() ||
            (props.dark ? 'rgba(255,255,255,0.08)' : 'rgba(30, 35, 51, 0.08)')
    }
}
watch(() => [props.dark, props.theme], readChartTokens, {
    deep: true,
    flush: 'post'
})
const textColor = computed(() => chartTokens.value.text),
    axisColor = computed(() => chartTokens.value.border)
const currentSeries = computed(() => {
    const keys =
        trendGroups.find((item) => item.key === trendKey.value)?.keys || []
    return (
        data.value?.trend.series.filter((item) => keys.includes(item.key)) || []
    )
})
const trendDescription = computed(() =>
    currentSeries.value
        .map(
            (item) =>
                `${item.label}：${item.data.filter((value) => value !== null).length}个${data.value?.range.bucket === 'hour' ? '小时' : '日期'}观测值，期间合计${formatValue(
                    item.data.some((value) => value !== null)
                        ? item.data.reduce<number>(
                              (sum, value) => sum + (value ?? 0),
                              0
                          )
                        : null,
                    6
                )}${item.unit}`
        )
        .join('；')
)
const chartBase = computed(() => ({
    color: palette.value,
    animation: !reducedMotion.value,
    animationDuration: 500,
    animationDurationUpdate: 500,
    aria: { enabled: true },
    textStyle: {
        color: textColor.value,
        fontFamily: '"HarmonyOS Sans", "HarmonyOS Sans SC", "PingFang SC", "Microsoft YaHei", Arial, sans-serif'
    },
    legend: { type: 'scroll', textStyle: { color: textColor.value } },
    tooltip: { confine: true }
}))
const taskColor = (key: string) => {
    if (key === 'success') return props.theme.success
    if (key === 'failed') return props.theme.danger
    if (['canceled', 'cancelled', 'cancel'].includes(key))
        return props.theme.info
    if (key === 'total') return props.theme.primary
    return props.theme.warning
}
const trendOption = computed(() => ({
    ...chartBase.value,
    tooltip: { trigger: 'axis', confine: true },
    grid: { left: 20, right: 24, top: 48, bottom: 16, containLabel: true },
    legend: { ...chartBase.value.legend, top: 2 },
    xAxis: {
        type: 'category',
        boundaryGap: false,
        data: data.value?.trend.labels || [],
        axisLabel: { color: textColor.value },
        axisLine: { lineStyle: { color: axisColor.value } }
    },
    yAxis: {
        type: 'value',
        name: currentSeries.value[0]?.unit || '',
        axisLabel: { color: textColor.value },
        splitLine: { lineStyle: { color: axisColor.value } }
    },
    series: currentSeries.value.map((item) => ({
        name: item.label,
        type: 'line',
        smooth: false,
        showSymbol: false,
        connectNulls: false,
        lineStyle: {
            width: 2,
            ...(item.key.startsWith('task_')
                ? { color: taskColor(item.key.slice(5)) }
                : {})
        },
        ...(item.key.startsWith('task_')
            ? { itemStyle: { color: taskColor(item.key.slice(5)) } }
            : {}),
        data: item.data
    }))
}))
const distributionDefs = computed(() => [
    { key: 'task_status', label: '任务状态分布', unit: '个', source: 'tasks' },
    { key: 'cash_sources', label: '收款来源', unit: '元', source: 'payments' },
    ...(props.scope === 'tenant'
        ? [
              {
                  key: 'point_issuance',
                  label: '点数发放来源',
                  unit: '点',
                  source: 'user_points'
              }
          ]
        : [])
])
const distributions = computed<Distribution[]>(() =>
    distributionDefs.value.map(
        (def) =>
            data.value?.distributions.find((item) => item.key === def.key) || {
                ...def,
                status: 'unavailable',
                data: []
            }
    )
)
const pieOption = (item: Distribution) => ({
    ...chartBase.value,
    tooltip: {
        trigger: 'item',
        confine: true,
        valueFormatter: (value: number) =>
            `${formatValue(value, 6)} ${item.unit}`
    },
    legend: { ...chartBase.value.legend, bottom: 0 },
    series: [
        {
            type: 'pie',
            radius: ['50%', '72%'],
            center: ['50%', '43%'],
            avoidLabelOverlap: true,
            label: { show: false },
            emphasis: { label: { show: false }, scale: !reducedMotion.value },
            data: item.data.map((row) => ({
                name: row.name,
                value: row.value,
                ...(item.key === 'task_status'
                    ? { itemStyle: { color: taskColor(row.key) } }
                    : {})
            }))
        }
    ]
})
const rankingDefs = computed(() => [
    { key: 'apps_by_tasks', label: '应用任务排行', unit: '个' },
    { key: 'apps_by_points', label: '应用结算点数排行', unit: '点' },
    props.scope === 'tenant'
        ? { key: 'users_by_tasks', label: '用户任务排行', unit: '个' }
        : { key: 'tenants_by_points', label: '租户结算点数排行', unit: '点' }
])
const rankings = computed<Ranking[]>(() =>
    rankingDefs.value.map(
        (def) =>
            data.value?.rankings.find((item) => item.key === def.key) || {
                ...def,
                status: 'unavailable',
                rows: []
            }
    )
)
const currentRanking = computed(() =>
    rankings.value.find((item) => item.key === rankingKey.value)
)
const rankPercent = (value: number) =>
    Math.max(
        0,
        Math.min(
            100,
            (Number(value) /
                Math.max(
                    ...(currentRanking.value?.rows.map((row) =>
                        Number(row.value)
                    ) || []),
                    1
                )) *
                100
        )
    )
function metricHelp(metric?: Metric) {
    if (!metric) return '暂未返回数据'
    const source = data.value?.sources.find(
        (item) => item.key === metric.source
    )
    return `${metric.note}。${source?.label || ''}：${source?.note || ''}`
}
function futureDate(date: Date) {
    const today = new Date().toLocaleDateString('en-CA', {
        timeZone: 'Asia/Shanghai'
    })
    return (
        date.getFullYear() +
            '-' +
            String(date.getMonth() + 1).padStart(2, '0') +
            '-' +
            String(date.getDate()).padStart(2, '0') >
        today
    )
}
async function refresh() {
    if (!alive || !props.getIdentity()) return
    if (range.value === 'custom') {
        dateError.value = validateDateRange(dates.value)
        if (
            !dateError.value &&
            dates.value &&
            futureDate(new Date(`${dates.value[1]}T00:00:00`))
        )
            dateError.value = '结束日期不能晚于今天'
        if (dateError.value) return
    }
    const current = requests.begin()
    loading.value = true
    error.value = ''
    data.value = null
    const params: OperationsParams = { range: range.value }
    if (range.value === 'custom' && dates.value) {
        params.start_date = dates.value[0]
        params.end_date = dates.value[1]
    }
    try {
        const result = await props.loader(params)
        if (!alive || !current()) return
        if (
            result.schema_version !== 1 ||
            result.scope !== props.scope ||
            !Array.isArray(result.metrics) ||
            !Array.isArray(result.sources) ||
            !Array.isArray(result.rankings) ||
            !Array.isArray(result.trend?.series) ||
            !result.range
        )
            throw Error('统计数据格式或账户范围不匹配')
        data.value = result
        if (
            !result.rankings.some(
                (item: Ranking) => item.key === rankingKey.value
            )
        )
            rankingKey.value = result.rankings[0]?.key || 'apps_by_tasks'
    } catch {
        if (alive && current())
            error.value =
                '请检查网络后重试。若持续失败，请联系管理员检查统计接口。'
    } finally {
        if (alive && current()) loading.value = false
    }
}
function selectRange(nextRange: string) {
    if (range.value === nextRange) return
    range.value = nextRange
    changeRange()
}
function changeRange() {
    dateError.value = ''
    requests.invalidate()
    data.value = null
    error.value = ''
    loading.value = false
    if (range.value !== 'custom') void refresh()
}
function applyDates() {
    void refresh()
}
watch(
    () => props.identity,
    () => {
        requests.invalidate()
        data.value = null
        error.value = ''
        loading.value = false
        if (props.identity) {
            void refresh()
        }
    },
    { flush: 'sync' }
)
onMounted(() => {
    readChartTokens()
    motion = window.matchMedia('(prefers-reduced-motion: reduce)')
    motion.addEventListener?.('change', motionChanged)
    void refresh()
})
onDeactivated(() => {
    alive = false
    wasDeactivated = true
    requests.invalidate()
    loading.value = false
})
onActivated(() => {
    if (!wasDeactivated) return
    alive = true
    wasDeactivated = false
    void refresh()
})
onBeforeUnmount(() => {
    alive = false
    requests.invalidate()
    motion?.removeEventListener?.('change', motionChanged)
})
</script>

<style scoped>
.operations-dashboard {
    display: grid;
    gap: 16px;
    min-width: 0;
    color: var(--pc-vi-text, #1c1c1e);
    font-size: var(--font-size-body-medium, 14px);
    line-height: var(--line-height-body-medium, 22px);
}

/* 顶部筛选与刷新栏：首屏零废话直入业务操作 */
.operations-toolbar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 12px 16px;
    padding: 12px 16px;
    background: var(--pc-vi-surface, #ffffff);
    border: 1px solid var(--pc-vi-separator, rgba(30, 35, 51, 0.08));
    border-radius: var(--pc-radius, 20px);
}

.operations-toolbar__left {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 12px;
    min-width: 0;
}

/* 黑色毛玻璃分段切换器（符合美拓双极色彩铁律） */
.segment-pill {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 4px;
    border-radius: 9999px;
    background: var(--pc-track-muted, rgba(118, 118, 140, 0.1));
    max-width: 100%;
    overflow-x: auto;
    scrollbar-width: none;
}
.segment-pill::-webkit-scrollbar {
    display: none;
}

.segment-pill__btn {
    appearance: none;
    border: none;
    background: transparent;
    height: 36px;
    padding: 0 16px;
    border-radius: 9999px;
    font-family: var(--font-family-ui);
    font-size: var(--font-size-mark-medium, 14px);
    font-weight: 500;
    line-height: var(--line-height-mark-medium, 22px);
    color: var(--pc-vi-text-secondary, #59595f);
    white-space: nowrap;
    cursor: pointer;
    transition: background var(--pc-duration-menu, 200ms)
            var(--pc-ease-standard, cubic-bezier(0.2, 0.8, 0.2, 1)),
        color var(--pc-duration-menu, 200ms)
            var(--pc-ease-standard, cubic-bezier(0.2, 0.8, 0.2, 1));
}

.segment-pill__btn:not([aria-pressed='true']):not([aria-selected='true']):hover {
    color: var(--pc-vi-text, #1c1c1e);
    background: rgba(255, 255, 255, 0.56);
}

.segment-pill__btn[aria-pressed='true'],
.segment-pill__btn[aria-selected='true'] {
    background: var(
        --pc-segment-selected-bg,
        linear-gradient(180deg, rgba(43, 43, 48, 0.94), rgba(22, 22, 26, 0.89))
    );
    color: #ffffff;
    font-weight: 600;
    box-shadow: var(
        --pc-shadow-segment-active,
        inset 0 1px 0 rgba(255, 255, 255, 0.42),
        inset 0 0 0 0.5px rgba(255, 255, 255, 0.4),
        0 3px 10px rgba(22, 22, 26, 0.2)
    );
    backdrop-filter: blur(14px) saturate(155%);
}

.custom-range {
    display: flex;
    align-items: center;
    gap: 8px;
    min-width: 0;
    flex-wrap: wrap;
}
.custom-range :deep(.el-date-editor) {
    width: 280px;
    max-width: 100%;
}

.refresh-area {
    display: flex;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
}

.refresh-time {
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
    font-variant-numeric: tabular-nums;
}

.refresh-divider {
    width: 1px;
    height: 12px;
    background: var(--pc-vi-separator, rgba(30, 35, 51, 0.08));
}

.operations-panel {
    min-width: 0;
    padding: 20px;
    background: var(--pc-vi-surface, #ffffff);
    border: 1px solid var(--pc-vi-separator, rgba(30, 35, 51, 0.08));
    border-radius: var(--pc-radius, 20px);
}

.panel-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    margin-bottom: 16px;
}

.operations-panel h2 {
    margin: 0;
    font-size: var(--font-size-title-medium, 16px);
    font-weight: 600;
    line-height: var(--line-height-title-medium, 24px);
    color: var(--pc-vi-text, #1c1c1e);
}

.panel-meta,
.snapshot-time {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
}

/* 4 列纯白核心财务指标 Bento 卡 */
.headline-metrics {
    display: grid;
    grid-auto-rows: 1fr;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 12px;
}

.headline-card {
    display: flex;
    flex-direction: column;
    min-width: 0;
    padding: 20px;
    background: var(--pc-vi-surface, #ffffff);
    border: 1px solid var(--pc-vi-separator, rgba(30, 35, 51, 0.08));
    border-radius: var(--pc-radius, 20px);
}

.headline-topline {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 16px;
}

.metric-badge {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    flex-shrink: 0;
    background: var(--pc-workspace-background, #f5f7fa);
    color: var(--metric-accent, var(--brand-primary, #4f46e5));
}

.headline-label {
    margin: 0;
    font-size: var(--font-size-body-medium, 14px);
    font-weight: 400;
    line-height: var(--line-height-body-medium, 22px);
    color: var(--pc-vi-text-secondary, #59595f);
}

.headline-value {
    display: flex;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 4px;
    margin-top: 8px;
    margin-bottom: 16px;
    font-size: var(--font-size-headline-medium, 28px);
    font-weight: 600;
    line-height: var(--line-height-headline-medium, 36px);
    color: var(--pc-vi-text, #1c1c1e);
    font-variant-numeric: tabular-nums;
    overflow-wrap: anywhere;
}

.headline-currency {
    font-size: var(--font-size-title-large, 20px);
    font-weight: 500;
    line-height: var(--line-height-title-large, 28px);
}

.headline-value small,
.detail-value small,
.snapshot-item small {
    font-size: var(--font-size-body-small, 12px);
    font-weight: 400;
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
}

.headline-footer {
    margin-top: auto;
    padding-top: 12px;
    border-top: 1px solid var(--pc-vi-separator, rgba(30, 35, 51, 0.08));
}

.headline-comparison {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 4px 8px;
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
}

.headline-comparison b {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    font-size: var(--font-size-mark-small, 12px);
    font-weight: 500;
    color: var(--pc-vi-text, #1c1c1e);
    font-variant-numeric: tabular-nums;
}

.headline-comparison.is-up b {
    color: var(--pc-vi-success, #248a52);
}

.headline-comparison.is-down b {
    color: var(--pc-vi-danger, #d92d20);
}

.headline-previous {
    margin: 4px 0 0;
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
    font-variant-numeric: tabular-nums;
    overflow-wrap: anywhere;
}

/* 期间经营明细 & 快照：纯白面板内平铺冷灰无边框子格（无嵌套描边噪音） */
.detail-metrics-grid {
    display: grid;
    grid-template-columns: repeat(12, minmax(0, 1fr));
    grid-auto-rows: 1fr;
    gap: 12px;
    margin: 0;
}

.detail-metric {
    grid-column: span var(--detail-span);
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    min-width: 0;
    padding: 16px;
    background: var(--pc-workspace-background, #f5f7fa);
    border-radius: var(--pc-radius, 20px);
}

.detail-category {
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
}

.detail-metric dt,
.snapshot-item dt {
    display: flex;
    align-items: center;
    gap: 6px;
    min-width: 0;
    font-size: var(--font-size-body-medium, 14px);
    line-height: var(--line-height-body-medium, 22px);
    color: var(--pc-vi-text-secondary, #59595f);
}

.detail-metric dt > span:first-child {
    overflow-wrap: anywhere;
}

.detail-value {
    margin: 0;
    display: flex;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 4px;
    min-width: 0;
    font-size: var(--font-size-title-large, 20px);
    font-weight: 600;
    line-height: var(--line-height-title-large, 28px);
    color: var(--pc-vi-text, #1c1c1e);
    font-variant-numeric: tabular-nums;
    overflow-wrap: anywhere;
}

.detail-comparison {
    margin: auto 0 0;
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 4px 8px;
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
}

.detail-comparison b {
    font-weight: 500;
    color: var(--pc-vi-text, #1c1c1e);
    font-variant-numeric: tabular-nums;
}

.metric-info {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    color: var(--pc-vi-text-supporting, #8a8a8f);
    cursor: help;
    border-radius: 50%;
    transition: color var(--pc-duration-menu, 200ms)
        var(--pc-ease-standard, cubic-bezier(0.2, 0.8, 0.2, 1));
}

.metric-info:hover {
    color: var(--pc-vi-text, #1c1c1e);
}

.snapshot-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 12px;
    margin: 0;
}

.snapshot-item {
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    gap: 8px;
    min-width: 0;
    padding: 16px;
    background: var(--pc-workspace-background, #f5f7fa);
    border-radius: var(--pc-radius, 20px);
}

.snapshot-item dd {
    display: flex;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 4px;
    margin: 0;
    font-size: var(--font-size-title-large, 20px);
    line-height: var(--line-height-title-large, 28px);
    font-weight: 600;
    color: var(--pc-vi-text, #1c1c1e);
    font-variant-numeric: tabular-nums;
    overflow-wrap: anywhere;
}

.snapshot-unavailable {
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
    color: var(--pc-vi-text-supporting, #8a8a8f);
}

.trend-chart {
    height: 300px;
    width: 100%;
}

.distribution-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 12px;
    min-width: 0;
}

.pie-chart {
    height: 240px;
    width: 100%;
}

.ranking-value {
    display: flex;
    align-items: center;
    gap: 12px;
}
.ranking-value :deep(.el-progress) {
    width: 140px;
    max-width: 45%;
}
.ranking-value b {
    font-size: var(--font-size-body-medium, 14px);
    font-weight: 500;
    font-variant-numeric: tabular-nums;
}

.error-text {
    width: 100%;
    margin: 0;
    color: var(--pc-vi-danger, #d92d20);
    font-size: var(--font-size-body-small, 12px);
    line-height: var(--line-height-body-small, 20px);
}

.failure p {
    color: var(--pc-vi-text-secondary, #59595f);
    margin: 12px 0 16px;
}

@media (max-width: 1200px) {
    .detail-metric {
        grid-column: auto;
    }
    .detail-metric:last-child:nth-child(odd) {
        grid-column: 1 / -1;
    }
    .headline-metrics,
    .detail-metrics-grid,
    .snapshot-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
    .distribution-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 767px) {
    .panel-heading {
        align-items: flex-start;
        flex-direction: column;
        gap: 12px;
    }
    .distribution-grid,
    .headline-metrics,
    .detail-metrics-grid,
    .snapshot-grid {
        grid-template-columns: 1fr;
    }
    .operations-panel,
    .headline-card {
        padding: 16px;
    }
    .segment-pill__btn {
        height: 44px;
    }
    .custom-range {
        width: 100%;
    }
    .custom-range :deep(.el-date-editor) {
        width: 100%;
        min-width: 0;
    }
}

@media (prefers-reduced-motion: reduce) {
    .operations-dashboard :deep(*),
    .operations-dashboard :deep(*::before),
    .operations-dashboard :deep(*::after) {
        animation: none !important;
        transition: none !important;
    }
}
</style>
