<template>
  <AppLayout>
    <div class="space-y-6">
      <div v-if="loading" class="flex items-center justify-center rounded-2xl border border-orange-100 bg-white py-12"><LoadingSpinner /></div>
      <template v-else>
        <div
          v-if="loadFailed"
          class="rounded-2xl border border-orange-100 bg-[#fffaf5] p-5 text-sm leading-6 text-slate-600"
        >
          当前后端数据暂时不可用，先展示控制台预览数据；页面结构和入口仍可继续调试。
        </div>
        <UserDashboardStats :stats="displayStats" :balance="user?.balance || 359.86" :is-simple="authStore.isSimpleMode" />
        <UserDashboardCharts v-model:startDate="startDate" v-model:endDate="endDate" v-model:granularity="granularity" :loading="loadingCharts" :trend="trendData" :models="modelStats" @dateRangeChange="loadCharts" @granularityChange="loadCharts" @refresh="refreshAll" />
        <div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
          <div class="lg:col-span-2"><UserDashboardRecentUsage :data="recentUsage" :loading="loadingUsage" /></div>
          <div class="lg:col-span-1"><UserDashboardQuickActions /></div>
        </div>
      </template>
    </div>
  </AppLayout>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'; import { useAuthStore } from '@/stores/auth'; import { usageAPI, type UserDashboardStats as UserStatsType } from '@/api/usage'
import AppLayout from '@/components/layout/AppLayout.vue'; import LoadingSpinner from '@/components/common/LoadingSpinner.vue'
import UserDashboardStats from '@/components/user/dashboard/UserDashboardStats.vue'; import UserDashboardCharts from '@/components/user/dashboard/UserDashboardCharts.vue'
import UserDashboardRecentUsage from '@/components/user/dashboard/UserDashboardRecentUsage.vue'; import UserDashboardQuickActions from '@/components/user/dashboard/UserDashboardQuickActions.vue'
import type { UsageLog, TrendDataPoint, ModelStat } from '@/types'

const authStore = useAuthStore(); const user = computed(() => authStore.user)
const stats = ref<UserStatsType | null>(null); const loading = ref(false); const loadingUsage = ref(false); const loadingCharts = ref(false)
const loadFailed = ref(false)
const trendData = ref<TrendDataPoint[]>([]); const modelStats = ref<ModelStat[]>([]); const recentUsage = ref<UsageLog[]>([])

const formatLD = (d: Date) => d.toISOString().split('T')[0]
const startDate = ref(formatLD(new Date(Date.now() - 6 * 86400000))); const endDate = ref(formatLD(new Date())); const granularity = ref('day')

const fallbackStats: UserStatsType = {
  total_api_keys: 3,
  active_api_keys: 2,
  total_requests: 12848,
  total_input_tokens: 18640000,
  total_output_tokens: 9960000,
  total_cache_creation_tokens: 4260000,
  total_cache_read_tokens: 11200000,
  total_tokens: 28600000,
  total_cost: 359.86,
  total_actual_cost: 289.42,
  today_requests: 1248,
  today_input_tokens: 824000,
  today_output_tokens: 348000,
  today_cache_creation_tokens: 96000,
  today_cache_read_tokens: 462000,
  today_tokens: 1172000,
  today_cost: 15.62,
  today_actual_cost: 12.48,
  average_duration_ms: 820,
  rpm: 42,
  tpm: 128000,
}

const fallbackTrend: TrendDataPoint[] = Array.from({ length: 7 }, (_, index) => ({
  date: formatLD(new Date(Date.now() - (6 - index) * 86400000)),
  requests: 860 + index * 72,
  input_tokens: 420000 + index * 52000,
  output_tokens: 180000 + index * 24000,
  cache_creation_tokens: 42000 + index * 3000,
  cache_read_tokens: 180000 + index * 36000,
  total_tokens: 600000 + index * 76000,
  cost: 7.2 + index * 1.15,
  actual_cost: 5.8 + index * 0.94,
}))

const fallbackModels: ModelStat[] = [
  { model: 'gpt-5.5-codex', requests: 684, input_tokens: 8200000, output_tokens: 4200000, cache_creation_tokens: 1600000, cache_read_tokens: 5200000, total_tokens: 12400000, cost: 148.2, actual_cost: 119.4, account_cost: 86.1 },
  { model: 'gpt-5-codex-high', requests: 312, input_tokens: 6100000, output_tokens: 3900000, cache_creation_tokens: 1200000, cache_read_tokens: 2800000, total_tokens: 10000000, cost: 136.4, actual_cost: 109.8, account_cost: 78.3 },
  { model: 'claude-sonnet', requests: 168, input_tokens: 2400000, output_tokens: 1280000, cache_creation_tokens: 620000, cache_read_tokens: 1600000, total_tokens: 3680000, cost: 46.9, actual_cost: 38.2, account_cost: 27.6 },
  { model: 'gemini-pro', requests: 84, input_tokens: 980000, output_tokens: 580000, cache_creation_tokens: 180000, cache_read_tokens: 620000, total_tokens: 1560000, cost: 16.1, actual_cost: 12.02, account_cost: 8.5 },
]

const fallbackRecentUsage: UsageLog[] = [
  { id: 9001, user_id: 1, api_key_id: 1, account_id: null, request_id: 'req_demo_9001', model: 'gpt-5.5-codex', group_id: null, subscription_id: null, input_tokens: 24800, output_tokens: 9100, cache_creation_tokens: 0, cache_read_tokens: 15100, cache_creation_5m_tokens: 0, cache_creation_1h_tokens: 0, input_cost: 0, output_cost: 0, cache_creation_cost: 0, cache_read_cost: 0, total_cost: 0.1969, actual_cost: 0.1575, rate_multiplier: 1, billing_type: 0, stream: true, duration_ms: 860, first_token_ms: 420, image_count: 0, image_size: null, user_agent: 'Codex CLI', cache_ttl_overridden: false, created_at: new Date().toISOString() },
  { id: 9002, user_id: 1, api_key_id: 1, account_id: null, request_id: 'req_demo_9002', model: 'claude-sonnet', group_id: null, subscription_id: null, input_tokens: 18000, output_tokens: 6200, cache_creation_tokens: 0, cache_read_tokens: 9800, cache_creation_5m_tokens: 0, cache_creation_1h_tokens: 0, input_cost: 0, output_cost: 0, cache_creation_cost: 0, cache_read_cost: 0, total_cost: 0.0465, actual_cost: 0.0372, rate_multiplier: 1, billing_type: 0, stream: true, duration_ms: 1120, first_token_ms: 510, image_count: 0, image_size: null, user_agent: 'Claude Code', cache_ttl_overridden: false, created_at: new Date(Date.now() - 18 * 60000).toISOString() },
]

const displayStats = computed(() => stats.value || fallbackStats)

const applyFallbackDashboard = () => {
  loadFailed.value = true
  if (!stats.value) stats.value = fallbackStats
  if (trendData.value.length === 0) trendData.value = fallbackTrend
  if (modelStats.value.length === 0) modelStats.value = fallbackModels
  if (recentUsage.value.length === 0) recentUsage.value = fallbackRecentUsage
}

const loadStats = async () => { loading.value = true; try { await authStore.refreshUser(); stats.value = await usageAPI.getDashboardStats(); loadFailed.value = false } catch (error) { console.error('Failed to load dashboard stats:', error); applyFallbackDashboard() } finally { loading.value = false } }
const loadCharts = async () => { loadingCharts.value = true; try { const res = await Promise.all([usageAPI.getDashboardTrend({ start_date: startDate.value, end_date: endDate.value, granularity: granularity.value as any }), usageAPI.getDashboardModels({ start_date: startDate.value, end_date: endDate.value })]); trendData.value = res[0].trend || []; modelStats.value = res[1].models || [] } catch (error) { console.error('Failed to load charts:', error); applyFallbackDashboard() } finally { loadingCharts.value = false } }
const loadRecent = async () => { loadingUsage.value = true; try { const res = await usageAPI.getByDateRange(startDate.value, endDate.value); recentUsage.value = res.items.slice(0, 5) } catch (error) { console.error('Failed to load recent usage:', error); applyFallbackDashboard() } finally { loadingUsage.value = false } }
const refreshAll = () => { loadStats(); loadCharts(); loadRecent() }

onMounted(() => { refreshAll() })
</script>
