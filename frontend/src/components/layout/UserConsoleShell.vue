<template>
  <div class="user-console-theme min-h-screen bg-[#fffaf5] text-slate-900">
    <header class="sticky top-0 z-30 border-b border-orange-100 bg-white/95 shadow-sm shadow-orange-950/[0.03] backdrop-blur-xl">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex h-16 items-center justify-between">
          <div class="flex min-w-0 items-center gap-3">
            <router-link to="/" class="flex min-w-0 items-center gap-3">
              <img
                v-if="siteLogo"
                :src="siteLogo"
                :alt="siteName"
                class="h-10 w-10 rounded-xl object-contain ring-1 ring-orange-100"
              />
              <span
                v-else
                class="inline-flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-gradient-to-br from-[#d87757] to-[#c55d3d] text-sm font-bold text-white shadow-lg shadow-orange-950/20"
              >
                CZ
              </span>
              <span class="truncate text-lg font-bold text-slate-900">{{ siteName }}</span>
            </router-link>

            <nav class="ml-5 hidden items-center gap-4 text-sm font-medium md:flex xl:gap-6">
              <router-link
                v-for="item in navItems"
                :key="item.path"
                :to="item.path"
                class="inline-flex h-16 items-center border-b-2 transition"
                :class="isActive(item.path) ? 'border-[#d87757] text-[#d87757]' : 'border-transparent text-slate-600 hover:text-[#d87757]'"
              >
                {{ item.label }}
              </router-link>
            </nav>
          </div>

          <div class="flex items-center gap-2 sm:gap-3">
            <router-link
              to="/docs"
              class="hidden items-center gap-2 rounded-xl border border-orange-100 bg-white px-3 py-2 text-sm font-semibold text-slate-600 transition hover:text-[#d87757] sm:inline-flex"
            >
              <Icon name="book" size="sm" />
              教程
            </router-link>
            <LocaleSwitcher />
            <div class="hidden rounded-xl bg-orange-50 px-3 py-2 text-sm font-semibold text-[#d87757] ring-1 ring-orange-100 sm:block">
              ${{ userBalance }}
            </div>
            <div class="relative" ref="menuRef">
              <button
                type="button"
                class="flex items-center gap-2 rounded-xl border border-orange-100 bg-white p-1.5 transition hover:bg-orange-50"
                @click="userMenuOpen = !userMenuOpen"
              >
                <span class="flex h-8 w-8 items-center justify-center rounded-lg bg-gradient-to-br from-[#d87757] to-[#c55d3d] text-sm font-bold text-white">
                  {{ userInitials }}
                </span>
                <span class="hidden max-w-32 truncate text-left text-sm font-semibold text-slate-800 md:block">{{ displayName }}</span>
                <Icon name="chevronDown" size="sm" class="hidden text-slate-400 md:block" />
              </button>
              <div v-if="userMenuOpen" class="absolute right-0 mt-2 w-64 overflow-hidden rounded-2xl border border-orange-100 bg-white shadow-xl shadow-orange-950/[0.08]">
                <div class="border-b border-orange-100 px-4 py-3">
                  <p class="truncate text-sm font-semibold text-slate-900">{{ displayName }}</p>
                  <p class="truncate text-xs text-slate-500">{{ user?.email }}</p>
                </div>
                <router-link to="/profile" class="flex items-center gap-2 px-4 py-3 text-sm text-slate-600 hover:bg-orange-50 hover:text-[#d87757]" @click="userMenuOpen = false">
                  <Icon name="user" size="sm" />
                  个人资料
                </router-link>
                <router-link to="/keys" class="flex items-center gap-2 px-4 py-3 text-sm text-slate-600 hover:bg-orange-50 hover:text-[#d87757]" @click="userMenuOpen = false">
                  <Icon name="key" size="sm" />
                  API Key
                </router-link>
                <button type="button" class="flex w-full items-center gap-2 border-t border-orange-100 px-4 py-3 text-left text-sm text-rose-600 hover:bg-rose-50" @click="handleLogout">
                  <Icon name="login" size="sm" class="rotate-180" />
                  退出登录
                </button>
              </div>
            </div>
            <button
              type="button"
              class="inline-flex h-10 w-10 items-center justify-center rounded-xl border border-orange-100 bg-white text-slate-700 md:hidden"
              aria-label="打开菜单"
              @click="mobileOpen = !mobileOpen"
            >
              <Icon :name="mobileOpen ? 'x' : 'menu'" size="md" />
            </button>
          </div>
        </div>

        <div v-if="mobileOpen" class="border-t border-orange-100 py-3 md:hidden">
          <nav class="grid gap-1">
            <router-link
              v-for="item in navItems"
              :key="item.path"
              :to="item.path"
              class="flex items-center gap-3 rounded-xl px-3 py-3 text-sm font-medium transition"
              :class="isActive(item.path) ? 'bg-orange-50 text-[#d87757]' : 'text-slate-600 hover:bg-orange-50 hover:text-[#d87757]'"
              @click="mobileOpen = false"
            >
              <Icon :name="item.icon" size="sm" />
              <span>{{ item.label }}</span>
            </router-link>
          </nav>
        </div>
      </div>
    </header>

    <main class="px-4 py-8 sm:px-6 lg:px-8">
      <div class="mx-auto max-w-7xl">
        <section class="mb-6 flex flex-col gap-4 rounded-2xl border border-orange-100 bg-white px-5 py-5 shadow-lg shadow-orange-950/[0.035] sm:flex-row sm:items-center sm:justify-between">
          <div>
            <p class="text-sm font-semibold text-[#d87757]">控制台</p>
            <h1 class="mt-1 text-2xl font-bold tracking-normal text-slate-900">{{ pageTitle }}</h1>
            <p v-if="pageDescription" class="mt-1 text-sm leading-6 text-slate-500">{{ pageDescription }}</p>
          </div>
          <div class="grid grid-cols-1 gap-3 sm:min-w-[360px] sm:grid-cols-2">
            <div class="rounded-xl bg-[#fffaf5] px-4 py-3 ring-1 ring-orange-100">
              <p class="text-xs text-slate-500">余额</p>
              <p class="mt-1 text-xl font-bold text-[#d87757]">${{ userBalance }}</p>
            </div>
            <router-link
              to="/keys"
              class="group rounded-xl border border-orange-100 bg-white px-4 py-3 text-slate-700 transition hover:border-[#d87757]/30 hover:bg-orange-50"
            >
              <div class="flex items-center justify-between gap-3">
                <div>
                  <p class="text-xs text-slate-500">快捷入口</p>
                  <p class="mt-1 text-sm font-semibold text-slate-900">创建 API Key</p>
                </div>
                <span class="inline-flex h-9 w-9 items-center justify-center rounded-lg bg-orange-50 text-[#d87757] transition group-hover:bg-white">
                  <Icon name="key" size="sm" />
                </span>
              </div>
            </router-link>
          </div>
        </section>

        <slot />
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import LocaleSwitcher from '@/components/common/LocaleSwitcher.vue'
import Icon from '@/components/icons/Icon.vue'
import { useAppStore, useAuthStore } from '@/stores'
import { sanitizeUrl } from '@/utils/url'

type IconName = InstanceType<typeof Icon>['$props']['name']

const route = useRoute()
const router = useRouter()
const appStore = useAppStore()
const authStore = useAuthStore()

const mobileOpen = ref(false)
const userMenuOpen = ref(false)
const menuRef = ref<HTMLElement | null>(null)
let hadDarkClass = false

const user = computed(() => authStore.user)
const siteName = computed(() => appStore.siteName || appStore.cachedPublicSettings?.site_name || 'Sub2API')
const siteLogo = computed(() => sanitizeUrl(appStore.siteLogo || appStore.cachedPublicSettings?.site_logo || '', { allowRelative: true, allowDataUrl: true }))
const userBalance = computed(() => (user.value?.balance ?? 0).toFixed(2))
const displayName = computed(() => user.value?.username || user.value?.email?.split('@')[0] || 'User')
const userInitials = computed(() => displayName.value.slice(0, 2).toUpperCase())

const navItems = computed<Array<{ path: string; label: string; icon: IconName }>>(() => [
  { path: '/dashboard', label: '仪表盘', icon: 'grid' },
  { path: '/keys', label: 'API Key', icon: 'key' },
  { path: '/usage', label: '使用记录', icon: 'chart' },
  { path: '/monitor', label: '渠道状态', icon: 'server' },
  { path: '/redeem', label: '兑换', icon: 'gift' },
  { path: '/profile', label: '个人资料', icon: 'user' },
])

const pageTitle = computed(() => {
  const item = navItems.value.find((nav) => isActive(nav.path))
  return item?.label || (route.meta.title as string) || '控制台'
})

const pageDescription = computed(() => {
  const descriptions: Record<string, string> = {
    '/dashboard': '查看余额、Key、请求量和最近使用情况。',
    '/keys': '创建、停用、轮换和限制你的项目 Key。',
    '/usage': '核对每一次请求的 Tokens、费用和状态。',
    '/monitor': '查看模型通道可用性和最近健康状态。',
    '/redeem': '使用兑换码为账户充值或激活套餐。',
    '/profile': '管理资料、登录方式和账号安全。',
  }
  return descriptions[route.path] || ''
})

function isActive(path: string) {
  return route.path === path || route.path.startsWith(`${path}/`)
}

async function handleLogout() {
  userMenuOpen.value = false
  try {
    await authStore.logout()
  } catch (error) {
    console.error('Logout error:', error)
  }
  await router.push('/login')
}

function handleClickOutside(event: MouseEvent) {
  if (menuRef.value && !menuRef.value.contains(event.target as Node)) {
    userMenuOpen.value = false
  }
}

onMounted(() => {
  hadDarkClass = document.documentElement.classList.contains('dark')
  document.documentElement.classList.remove('dark')
  document.addEventListener('click', handleClickOutside)
})

onBeforeUnmount(() => {
  if (hadDarkClass) document.documentElement.classList.add('dark')
  document.removeEventListener('click', handleClickOutside)
})
</script>
