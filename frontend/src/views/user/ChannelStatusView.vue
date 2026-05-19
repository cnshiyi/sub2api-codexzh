<template>
  <AppLayout>
    <div class="space-y-6">
      <section class="rounded-2xl border border-orange-100 bg-white p-5 shadow-lg shadow-orange-950/[0.035]">
        <div class="flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between">
          <div>
            <p class="text-sm font-semibold text-[#d87757]">Channel Status</p>
            <h2 class="mt-1 text-2xl font-semibold tracking-normal text-slate-900">模型通道状态</h2>
            <p class="mt-2 text-sm leading-6 text-slate-600">查看 Codex、Claude、Gemini 等通道可用性、延迟和调度状态。</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <div class="inline-flex rounded-xl border border-orange-100 bg-[#fffaf5] p-1 text-sm">
              <button
                v-for="opt in windowOptions"
                :key="opt.value"
                type="button"
                class="rounded-lg px-3 py-1.5 font-semibold transition"
                :class="currentWindow === opt.value ? 'bg-white text-[#d87757] shadow-sm' : 'text-slate-500 hover:text-slate-900'"
                @click="handleWindowChange(opt.value)"
              >
                {{ opt.label }}
              </button>
            </div>
            <button
              type="button"
              class="inline-flex h-10 items-center gap-2 rounded-xl border border-orange-100 bg-white px-4 text-sm font-semibold text-slate-700 hover:bg-orange-50"
              :disabled="loading"
              @click="manualReload"
            >
              <Icon name="refresh" size="sm" :class="loading ? 'animate-spin' : ''" />
              刷新
            </button>
          </div>
        </div>
        <div v-if="loadFailed" class="mt-4 rounded-xl border border-orange-100 bg-[#fffaf5] px-4 py-3 text-sm leading-6 text-slate-600">
          当前监控接口暂时不可用，先展示演示通道，避免控制台空白。
        </div>
      </section>

      <div class="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
        <button
          v-for="item in displayItems"
          :key="item.id"
          type="button"
          class="rounded-2xl border border-orange-100 bg-white p-5 text-left shadow-lg shadow-orange-950/[0.035] transition hover:-translate-y-0.5 hover:shadow-xl"
          @click="openDetail(item)"
        >
          <div class="flex items-start justify-between gap-3">
            <div>
              <p class="text-base font-semibold text-slate-900">{{ item.name }}</p>
              <p class="mt-1 font-mono text-xs text-slate-500">{{ item.primary_model }}</p>
            </div>
            <span class="rounded-full px-2.5 py-1 text-xs font-semibold" :class="statusBadgeClass(item.primary_status)">
              {{ statusLabel(item.primary_status) }}
            </span>
          </div>
          <div class="mt-5 grid grid-cols-3 gap-2">
            <div class="rounded-xl bg-[#fffaf5] p-3 ring-1 ring-orange-100">
              <p class="text-xs text-slate-500">可用率</p>
              <p class="mt-1 text-lg font-semibold text-[#d87757]">{{ formatAvailability(resolveAvailability(item)) }}</p>
            </div>
            <div class="rounded-xl bg-[#fffaf5] p-3 ring-1 ring-orange-100">
              <p class="text-xs text-slate-500">延迟</p>
              <p class="mt-1 text-lg font-semibold text-slate-900">{{ formatLatency(item.primary_latency_ms) }}ms</p>
            </div>
            <div class="rounded-xl bg-[#fffaf5] p-3 ring-1 ring-orange-100">
              <p class="text-xs text-slate-500">分组</p>
              <p class="mt-1 truncate text-sm font-semibold text-slate-900">{{ item.group_name || '-' }}</p>
            </div>
          </div>
          <div class="mt-5 flex flex-wrap gap-2">
            <span
              v-for="model in item.extra_models"
              :key="model.model"
              class="rounded-full bg-orange-50 px-2.5 py-1 text-xs font-semibold text-[#d87757]"
            >
              {{ model.model }}
            </span>
            <span v-if="item.extra_models.length === 0" class="rounded-full bg-slate-50 px-2.5 py-1 text-xs font-semibold text-slate-500">
              单模型通道
            </span>
          </div>
        </button>
      </div>
    </div>
  </AppLayout>
</template>

<script setup lang="ts">
import { ref, reactive, computed, onMounted, onBeforeUnmount, watch } from 'vue'
import { useAppStore } from '@/stores/app'
import { extractApiErrorMessage } from '@/utils/apiError'
import {
  list as listChannelMonitorViews,
  status as fetchChannelMonitorDetail,
  type UserMonitorView,
  type UserMonitorDetail,
} from '@/api/channelMonitor'
import AppLayout from '@/components/layout/AppLayout.vue'
import Icon from '@/components/icons/Icon.vue'
import { DEFAULT_INTERVAL_SECONDS, STATUS_OPERATIONAL } from '@/constants/channelMonitor'
import { useAutoRefresh } from '@/composables/useAutoRefresh'
import { useChannelMonitorFormat } from '@/composables/useChannelMonitorFormat'

type MonitorWindow = '7d' | '15d' | '30d'

const appStore = useAppStore()
const { statusLabel, statusBadgeClass, formatLatency } = useChannelMonitorFormat()

// ── State ──
const items = ref<UserMonitorView[]>([])
const loading = ref(false)
const loadFailed = ref(false)
const currentWindow = ref<MonitorWindow>('7d')
const detailCache = reactive<Record<number, UserMonitorDetail>>({})

const fallbackItems: UserMonitorView[] = [
  {
    id: 9001,
    name: 'OpenAI Codex 主通道',
    provider: 'openai',
    group_name: 'Codex 默认组',
    primary_model: 'gpt-5.5-codex',
    primary_status: STATUS_OPERATIONAL,
    primary_latency_ms: 820,
    primary_ping_latency_ms: 126,
    availability_7d: 99.6,
    extra_models: [
      { model: 'gpt-5-codex-high', status: STATUS_OPERATIONAL, latency_ms: 940 },
      { model: 'gpt-5-codex-medium', status: STATUS_OPERATIONAL, latency_ms: 760 },
    ],
    timeline: [],
  },
  {
    id: 9002,
    name: 'Claude Code 兼容通道',
    provider: 'anthropic',
    group_name: '长上下文组',
    primary_model: 'claude-sonnet',
    primary_status: STATUS_OPERATIONAL,
    primary_latency_ms: 1120,
    primary_ping_latency_ms: 180,
    availability_7d: 98.8,
    extra_models: [
      { model: 'claude-haiku', status: STATUS_OPERATIONAL, latency_ms: 680 },
    ],
    timeline: [],
  },
  {
    id: 9003,
    name: 'Gemini CLI 备用通道',
    provider: 'gemini',
    group_name: '快速响应组',
    primary_model: 'gemini-pro',
    primary_status: STATUS_OPERATIONAL,
    primary_latency_ms: 640,
    primary_ping_latency_ms: 98,
    availability_7d: 99.1,
    extra_models: [],
    timeline: [],
  },
]

let abortController: AbortController | null = null

const autoRefresh = useAutoRefresh({
  storageKey: 'channel-status-auto-refresh',
  intervals: [30, 60, 120] as const,
  defaultInterval: DEFAULT_INTERVAL_SECONDS,
  onRefresh: () => reload(true),
  shouldPause: () => document.hidden || loading.value,
})
const countdown = autoRefresh.countdown

const displayItems = computed(() => items.value.length > 0 ? items.value : (loadFailed.value ? fallbackItems : items.value))

const windowOptions: Array<{ value: MonitorWindow; label: string }> = [
  { value: '7d', label: '7 天' },
  { value: '15d', label: '15 天' },
  { value: '30d', label: '30 天' },
]

// ── Loaders ──
async function reload(silent = false) {
  if (abortController) abortController.abort()
  const ctrl = new AbortController()
  abortController = ctrl
  if (!silent) loading.value = true
  try {
    const res = await listChannelMonitorViews({ signal: ctrl.signal })
    if (ctrl.signal.aborted || abortController !== ctrl) return
    items.value = res.items || []
    loadFailed.value = false
  } catch (err: unknown) {
    const e = err as { name?: string; code?: string }
    if (e?.name === 'AbortError' || e?.code === 'ERR_CANCELED') return
    loadFailed.value = true
    if (items.value.length === 0) items.value = fallbackItems
  } finally {
    if (abortController === ctrl) {
      if (!silent) loading.value = false
      countdown.value = DEFAULT_INTERVAL_SECONDS
      abortController = null
    }
  }
}

async function manualReload() {
  await reload(false)
  // After base reload, refresh any cached detail records so non-7d availability
  // values stay in sync without forcing the user to switch tabs again.
  if (currentWindow.value !== '7d') {
    await Promise.all(items.value.map(it => loadDetail(it.id, true)))
  }
}

async function loadDetail(id: number, force = false) {
  if (!force && detailCache[id]) return
  try {
    detailCache[id] = await fetchChannelMonitorDetail(id)
  } catch (err: unknown) {
    appStore.showError(extractApiErrorMessage(err, '通道详情加载失败'))
  }
}

async function ensureDetailsForWindow() {
  if (currentWindow.value === '7d') return
  await Promise.all(items.value.map(it => loadDetail(it.id)))
}

// ── Handlers ──
async function handleWindowChange(value: MonitorWindow) {
  currentWindow.value = value
  await ensureDetailsForWindow()
}

function openDetail(row: UserMonitorView) {
  void loadDetail(row.id)
}

watch(items, () => {
  void ensureDetailsForWindow()
})

watch(
  () => appStore.cachedPublicSettings?.channel_monitor_enabled,
  (enabled) => {
    if (enabled === false) autoRefresh.stop()
    else if (autoRefresh.enabled.value) autoRefresh.start()
  },
)

onMounted(() => {
  void reload(false)
  if (appStore.cachedPublicSettings?.channel_monitor_enabled !== false) {
    autoRefresh.setEnabled(true)
  }
})

onBeforeUnmount(() => {
  if (abortController) abortController.abort()
})

function resolveAvailability(item: UserMonitorView): number | null {
  if (currentWindow.value === '7d') return item.availability_7d ?? null
  const detail = detailCache[item.id]
  if (!detail) return item.availability_7d ?? null
  const primary = detail.models.find(model => model.model === item.primary_model)
  if (!primary) return item.availability_7d ?? null
  return currentWindow.value === '15d' ? primary.availability_15d ?? null : primary.availability_30d ?? null
}

function formatAvailability(value: number | null): string {
  if (value == null || Number.isNaN(value)) return '-'
  return `${value.toFixed(1)}%`
}
</script>
