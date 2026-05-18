<template>
  <div class="overflow-hidden rounded-2xl border border-orange-100 bg-white shadow-lg shadow-orange-950/[0.035]">
    <div class="border-b border-orange-100 px-6 py-4">
      <h2 class="text-base font-semibold text-slate-900">{{ t('dashboard.quickActions') }}</h2>
    </div>
    <div class="space-y-3 p-4">
      <button @click="router.push('/keys')" class="group flex w-full items-center gap-4 rounded-xl bg-[#fffaf5] p-4 text-left ring-1 ring-orange-100 transition-all duration-200 hover:bg-orange-50 hover:shadow-sm">
        <div class="flex h-12 w-12 flex-shrink-0 items-center justify-center rounded-xl bg-white text-[#d87757] ring-1 ring-orange-100 transition-transform group-hover:scale-105">
          <Icon name="key" size="lg" />
        </div>
        <div class="min-w-0 flex-1">
          <p class="text-sm font-semibold text-slate-900">{{ t('dashboard.createApiKey') }}</p>
          <p class="text-xs text-slate-500">{{ t('dashboard.generateNewKey') }}</p>
        </div>
        <Icon
          name="chevronRight"
          size="md"
          class="text-orange-300 transition-colors group-hover:text-[#d87757]"
        />
      </button>

      <button @click="router.push('/usage')" class="group flex w-full items-center gap-4 rounded-xl bg-[#fffaf5] p-4 text-left ring-1 ring-orange-100 transition-all duration-200 hover:bg-orange-50 hover:shadow-sm">
        <div class="flex h-12 w-12 flex-shrink-0 items-center justify-center rounded-xl bg-white text-[#d87757] ring-1 ring-orange-100 transition-transform group-hover:scale-105">
          <Icon name="chart" size="lg" />
        </div>
        <div class="min-w-0 flex-1">
          <p class="text-sm font-semibold text-slate-900">{{ t('dashboard.viewUsage') }}</p>
          <p class="text-xs text-slate-500">{{ t('dashboard.checkDetailedLogs') }}</p>
        </div>
        <Icon
          name="chevronRight"
          size="md"
          class="text-orange-300 transition-colors group-hover:text-[#d87757]"
        />
      </button>

      <button @click="router.push('/redeem')" class="group flex w-full items-center gap-4 rounded-xl bg-[#fffaf5] p-4 text-left ring-1 ring-orange-100 transition-all duration-200 hover:bg-orange-50 hover:shadow-sm">
        <div class="flex h-12 w-12 flex-shrink-0 items-center justify-center rounded-xl bg-white text-[#d87757] ring-1 ring-orange-100 transition-transform group-hover:scale-105">
          <Icon name="gift" size="lg" />
        </div>
        <div class="min-w-0 flex-1">
          <p class="text-sm font-semibold text-slate-900">{{ t('dashboard.redeemCode') }}</p>
          <p class="text-xs text-slate-500">{{ t('dashboard.addBalanceWithCode') }}</p>
        </div>
        <Icon
          name="chevronRight"
          size="md"
          class="text-orange-300 transition-colors group-hover:text-[#d87757]"
        />
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import Icon from '@/components/icons/Icon.vue'
const router = useRouter()
const { t } = useI18n()
</script>
