<template>
  <div class="rounded-2xl border border-orange-100 bg-white shadow-lg shadow-orange-950/[0.035]">
    <div class="flex items-center justify-between border-b border-orange-100 px-6 py-4">
      <h2 class="text-lg font-semibold text-slate-900">{{ t('dashboard.recentUsage') }}</h2>
      <span class="rounded-full bg-orange-50 px-3 py-1 text-xs font-semibold text-[#d87757] ring-1 ring-orange-100">{{ t('dashboard.last7Days') }}</span>
    </div>
    <div class="p-6">
      <div v-if="loading" class="flex items-center justify-center py-12">
        <LoadingSpinner size="lg" />
      </div>
      <div v-else-if="data.length === 0" class="py-8">
        <EmptyState :title="t('dashboard.noUsageRecords')" :description="t('dashboard.startUsingApi')" />
      </div>
      <div v-else class="space-y-3">
        <div v-for="log in data" :key="log.id" class="flex items-center justify-between rounded-xl bg-[#fffaf5] p-4 ring-1 ring-orange-100 transition-colors hover:bg-orange-50">
          <div class="flex items-center gap-4">
            <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-white text-[#d87757] ring-1 ring-orange-100">
              <Icon name="beaker" size="md" />
            </div>
            <div>
              <p class="text-sm font-medium text-slate-900">{{ log.model }}</p>
              <p class="text-xs text-slate-500">{{ formatDateTime(log.created_at) }}</p>
            </div>
          </div>
          <div class="text-right">
            <p class="text-sm font-semibold">
              <span class="text-[#d87757]" :title="t('dashboard.actual')">${{ formatCost(log.actual_cost) }}</span>
              <span class="font-normal text-slate-400" :title="t('dashboard.standard')"> / ${{ formatCost(log.total_cost) }}</span>
            </p>
            <p class="text-xs text-slate-500">{{ (log.input_tokens + log.output_tokens).toLocaleString() }} tokens</p>
          </div>
        </div>

        <router-link to="/usage" class="flex items-center justify-center gap-2 py-3 text-sm font-medium text-[#d87757] transition-colors hover:text-[#c55d3d]">
          {{ t('dashboard.viewAllUsage') }}
          <Icon name="arrowRight" size="sm" />
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import LoadingSpinner from '@/components/common/LoadingSpinner.vue'
import EmptyState from '@/components/common/EmptyState.vue'
import Icon from '@/components/icons/Icon.vue'
import { formatDateTime } from '@/utils/format'
import type { UsageLog } from '@/types'

defineProps<{
  data: UsageLog[]
  loading: boolean
}>()
const { t } = useI18n()
const formatCost = (c: number) => c.toFixed(4)
</script>
