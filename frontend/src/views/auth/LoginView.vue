<template>
  <div class="min-h-screen bg-[#fffaf5] text-slate-900">
    <header class="border-b border-orange-100 bg-white/90 backdrop-blur-xl">
      <nav class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <router-link to="/" class="flex items-center gap-3">
          <img
            v-if="siteLogo"
            :src="siteLogo"
            :alt="siteName"
            class="h-10 w-10 rounded-xl object-contain ring-1 ring-orange-100"
          />
          <span
            v-else
            class="inline-flex h-10 w-10 items-center justify-center rounded-xl bg-gradient-to-br from-[#d87757] to-[#c55d3d] text-sm font-bold text-white shadow-lg shadow-orange-950/20"
          >
            CZ
          </span>
          <span class="text-lg font-bold text-slate-900">{{ siteName }}</span>
        </router-link>
        <div class="flex items-center gap-4 text-sm font-medium text-slate-600">
          <router-link to="/docs" class="hidden hover:text-[#d87757] sm:inline">教程</router-link>
          <router-link to="/pricing" class="hidden hover:text-[#d87757] sm:inline">定价</router-link>
          <router-link to="/console" class="hover:text-[#d87757]">控制台</router-link>
        </div>
      </nav>
    </header>

    <main class="relative isolate overflow-hidden px-4 py-10 sm:px-6 lg:px-8">
      <div class="absolute inset-0 -z-10 bg-[linear-gradient(rgba(216,119,87,0.08)_1px,transparent_1px),linear-gradient(90deg,rgba(216,119,87,0.08)_1px,transparent_1px)] bg-[size:96px_96px]"></div>
      <div class="mx-auto grid min-h-[calc(100vh-8.5rem)] max-w-7xl items-center gap-10 lg:grid-cols-[1fr_460px]">
        <section class="py-8">
          <div class="inline-flex items-center gap-2 rounded-full border border-[#d87757]/20 bg-white px-4 py-2 text-sm font-medium text-[#d87757] shadow-lg shadow-orange-950/10">
            <Icon name="sparkles" size="sm" />
            为 Codex、Claude Code、Gemini CLI 准备
          </div>
          <h1 class="mt-8 max-w-3xl text-5xl font-bold leading-tight tracking-normal text-slate-900 sm:text-6xl">
            登录后进入你的
            <span class="text-[#d87757]">AI 编程控制台</span>
          </h1>
          <p class="mt-6 max-w-2xl text-lg leading-8 text-slate-600">
            管理员进入原生 Sub2API 后台维护账号池、渠道和运营配置；普通用户进入新版控制台查看余额、Key、套餐、调用日志和模型配置。
          </p>

          <div class="mt-8 grid max-w-3xl gap-4 sm:grid-cols-3">
            <div v-for="item in loginHighlights" :key="item.title" class="rounded-2xl border border-orange-100 bg-white p-5 shadow-lg shadow-orange-950/[0.04]">
              <Icon :name="item.icon" size="lg" class="text-[#d87757]" />
              <p class="mt-3 text-sm font-semibold text-slate-900">{{ item.title }}</p>
              <p class="mt-1 text-sm leading-6 text-slate-500">{{ item.description }}</p>
            </div>
          </div>

          <div class="mt-8 max-w-3xl overflow-hidden rounded-2xl border border-slate-200 bg-[#0b1020] shadow-2xl shadow-orange-950/20">
            <div class="flex items-center justify-between border-b border-white/[0.06] px-4 py-3">
              <div class="flex items-center gap-2">
                <span class="h-3 w-3 rounded-full bg-rose-500"></span>
                <span class="h-3 w-3 rounded-full bg-amber-400"></span>
                <span class="h-3 w-3 rounded-full bg-emerald-500"></span>
              </div>
              <span class="text-xs text-slate-500">role based routing</span>
            </div>
            <div class="grid gap-4 p-5 sm:grid-cols-2">
              <div class="rounded-xl border border-orange-300/20 bg-orange-300/10 p-4">
                <p class="text-sm font-semibold text-orange-100">管理员</p>
                <p class="mt-2 text-sm leading-6 text-slate-400">登录成功后进入 /admin/dashboard，继续使用原生 Sub2API 管理后台。</p>
              </div>
              <div class="rounded-xl border border-emerald-300/20 bg-emerald-300/10 p-4">
                <p class="text-sm font-semibold text-emerald-100">普通用户</p>
                <p class="mt-2 text-sm leading-6 text-slate-400">登录成功后进入 /dashboard，也就是新版用户控制台入口。</p>
              </div>
            </div>
          </div>
        </section>

        <section class="rounded-3xl border border-orange-100 bg-white p-6 shadow-2xl shadow-orange-950/[0.08] sm:p-8">
          <div>
            <p class="text-sm font-semibold text-[#d87757]">登录</p>
            <h2 class="mt-2 text-3xl font-bold tracking-normal text-slate-900">
              欢迎回来
            </h2>
            <p class="mt-2 text-sm leading-6 text-slate-500">
              系统会根据账号权限自动进入对应后台。
            </p>
          </div>

          <form @submit.prevent="handleLogin" class="mt-8 space-y-5">
            <div>
              <label for="email" class="text-sm font-semibold text-slate-700">
                {{ t('auth.emailLabel') }}
              </label>
              <div class="relative mt-2">
                <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3.5">
                  <Icon name="mail" size="md" class="text-slate-400" />
                </div>
                <input
                  id="email"
                  v-model="formData.email"
                  type="email"
                  required
                  autofocus
                  autocomplete="email"
                  :disabled="authActionDisabled"
                  class="h-12 w-full rounded-xl border border-orange-100 bg-[#fffaf5] pl-11 pr-4 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-[#d87757]/50 focus:bg-white focus:ring-4 focus:ring-[#d87757]/10 disabled:cursor-not-allowed disabled:opacity-60"
                  :class="{ 'border-rose-300 ring-4 ring-rose-100': errors.email }"
                  :placeholder="t('auth.emailPlaceholder')"
                />
              </div>
            </div>

            <div>
              <label for="password" class="text-sm font-semibold text-slate-700">
                {{ t('auth.passwordLabel') }}
              </label>
              <div class="relative mt-2">
                <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3.5">
                  <Icon name="lock" size="md" class="text-slate-400" />
                </div>
                <input
                  id="password"
                  v-model="formData.password"
                  :type="showPassword ? 'text' : 'password'"
                  required
                  autocomplete="current-password"
                  :disabled="authActionDisabled"
                  class="h-12 w-full rounded-xl border border-orange-100 bg-[#fffaf5] pl-11 pr-11 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-[#d87757]/50 focus:bg-white focus:ring-4 focus:ring-[#d87757]/10 disabled:cursor-not-allowed disabled:opacity-60"
                  :class="{ 'border-rose-300 ring-4 ring-rose-100': errors.password }"
                  :placeholder="t('auth.passwordPlaceholder')"
                />
                <button
                  type="button"
                  @click="showPassword = !showPassword"
                  :disabled="authActionDisabled"
                  class="absolute inset-y-0 right-0 flex items-center pr-3.5 text-slate-400 transition hover:text-[#d87757]"
                  aria-label="切换密码可见性"
                >
                  <Icon v-if="showPassword" name="eyeOff" size="md" />
                  <Icon v-else name="eye" size="md" />
                </button>
              </div>
              <div class="mt-2 flex items-center justify-between">
                <span class="text-xs text-slate-400">登录后自动分流到对应后台</span>
                <router-link
                  v-if="passwordResetEnabled && !backendModeEnabled"
                  to="/forgot-password"
                  class="text-sm font-semibold text-[#d87757] hover:text-[#c55d3d]"
                >
                  {{ t('auth.forgotPassword') }}
                </router-link>
              </div>
            </div>

            <div v-if="turnstileEnabled && turnstileSiteKey">
              <TurnstileWidget
                ref="turnstileRef"
                :site-key="turnstileSiteKey"
                @verify="onTurnstileVerify"
                @expire="onTurnstileExpire"
                @error="onTurnstileError"
              />
            </div>

            <button
              type="submit"
              :disabled="authActionDisabled || (turnstileEnabled && !turnstileToken)"
              class="inline-flex h-12 w-full items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-[#d87757] to-[#c55d3d] px-5 text-sm font-semibold text-white shadow-lg shadow-orange-950/15 transition hover:brightness-105 disabled:cursor-not-allowed disabled:opacity-60"
            >
              <svg
                v-if="isLoading"
                class="h-4 w-4 animate-spin text-white"
                fill="none"
                viewBox="0 0 24 24"
              >
                <circle
                  class="opacity-25"
                  cx="12"
                  cy="12"
                  r="10"
                  stroke="currentColor"
                  stroke-width="4"
                ></circle>
                <path
                  class="opacity-75"
                  fill="currentColor"
                  d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                ></path>
              </svg>
              <Icon v-else name="login" size="md" />
              {{ isLoading ? t('auth.signingIn') : t('auth.signIn') }}
            </button>

            <LoginAgreementPrompt
              v-if="loginAgreementEnabled"
              :accepted="agreementAccepted"
              :documents="loginAgreementDocuments"
              :mode="loginAgreementMode"
              :updated-at="loginAgreementUpdatedAt"
              :visible="showAgreementModal"
              @accept="acceptLoginAgreement"
              @reject="rejectLoginAgreement"
              @open="showAgreementModal = true"
            />

            <div v-if="showOAuthLogin" class="space-y-3 pt-1">
              <div class="flex items-center gap-3">
                <div class="h-px flex-1 bg-orange-100"></div>
                <span class="text-xs text-slate-500">
                  {{ t('auth.oauthOrContinue') }}
                </span>
                <div class="h-px flex-1 bg-orange-100"></div>
              </div>

              <EmailOAuthButtons
                :disabled="authActionDisabled"
                :github-enabled="githubOAuthEnabled"
                :google-enabled="googleOAuthEnabled"
                :show-divider="false"
              />

              <LinuxDoOAuthSection
                v-if="linuxdoOAuthEnabled"
                :disabled="authActionDisabled"
                :show-divider="false"
              />
              <WechatOAuthSection
                v-if="wechatOAuthEnabled"
                :disabled="authActionDisabled"
                :show-divider="false"
              />
              <OidcOAuthSection
                v-if="oidcOAuthEnabled"
                :disabled="authActionDisabled"
                :provider-name="oidcOAuthProviderName"
                :show-divider="false"
              />
            </div>
          </form>

          <p v-if="!backendModeEnabled" class="mt-6 text-center text-sm text-slate-500">
            {{ t('auth.dontHaveAccount') }}
            <router-link
              to="/register"
              class="font-semibold text-[#d87757] hover:text-[#c55d3d]"
            >
              {{ t('auth.signUp') }}
            </router-link>
          </p>
        </section>
      </div>
    </main>
  </div>

  <!-- 2FA Modal -->
  <TotpLoginModal
    v-if="show2FAModal"
    ref="totpModalRef"
    :temp-token="totpTempToken"
    :user-email-masked="totpUserEmailMasked"
    @verify="handle2FAVerify"
    @cancel="handle2FACancel"
  />
</template>

<script setup lang="ts">
import { computed, ref, reactive, onMounted, watch } from 'vue'
import { useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import LinuxDoOAuthSection from '@/components/auth/LinuxDoOAuthSection.vue'
import OidcOAuthSection from '@/components/auth/OidcOAuthSection.vue'
import WechatOAuthSection from '@/components/auth/WechatOAuthSection.vue'
import EmailOAuthButtons from '@/components/auth/EmailOAuthButtons.vue'
import LoginAgreementPrompt from '@/components/auth/LoginAgreementPrompt.vue'
import TotpLoginModal from '@/components/auth/TotpLoginModal.vue'
import Icon from '@/components/icons/Icon.vue'
import TurnstileWidget from '@/components/TurnstileWidget.vue'
import { useAuthStore, useAppStore } from '@/stores'
import { getPublicSettings, isTotp2FARequired, isWeChatWebOAuthEnabled } from '@/api/auth'
import type { LoginAgreementDocument, TotpLoginResponse } from '@/types'
import { extractI18nErrorMessage } from '@/utils/apiError'
import { clearAllAffiliateReferralCodes } from '@/utils/oauthAffiliate'
import { sanitizeUrl } from '@/utils/url'

const { t } = useI18n()
const LOGIN_AGREEMENT_STORAGE_KEY = 'sub2api_login_agreement_consent'

// ==================== Router & Stores ====================

const router = useRouter()
const authStore = useAuthStore()
const appStore = useAppStore()

// ==================== State ====================

const isLoading = ref<boolean>(false)
const errorMessage = ref<string>('')
const showPassword = ref<boolean>(false)
const publicSettingsLoaded = ref<boolean>(false)

// Public settings
const turnstileEnabled = ref<boolean>(false)
const turnstileSiteKey = ref<string>('')
const linuxdoOAuthEnabled = ref<boolean>(false)
const wechatOAuthEnabled = ref<boolean>(false)
const backendModeEnabled = ref<boolean>(false)
const oidcOAuthEnabled = ref<boolean>(false)
const oidcOAuthProviderName = ref<string>('OIDC')
const githubOAuthEnabled = ref<boolean>(false)
const googleOAuthEnabled = ref<boolean>(false)
const passwordResetEnabled = ref<boolean>(false)
const loginAgreementEnabled = ref<boolean>(false)
const loginAgreementMode = ref<'modal' | 'checkbox' | string>('modal')
const loginAgreementUpdatedAt = ref<string>('')
const loginAgreementRevision = ref<string>('')
const loginAgreementDocuments = ref<LoginAgreementDocument[]>([])
const agreementAccepted = ref<boolean>(false)
const showAgreementModal = ref<boolean>(false)

// Turnstile
const turnstileRef = ref<InstanceType<typeof TurnstileWidget> | null>(null)
const turnstileToken = ref<string>('')

// 2FA state
const show2FAModal = ref<boolean>(false)
const totpTempToken = ref<string>('')
const totpUserEmailMasked = ref<string>('')
const totpModalRef = ref<InstanceType<typeof TotpLoginModal> | null>(null)

const formData = reactive({
  email: '',
  password: ''
})

const errors = reactive({
  email: '',
  password: '',
  turnstile: ''
})

const validationToastMessage = computed(
  () => errors.email || errors.password || errors.turnstile || ''
)

const agreementGateActive = computed(
  () => loginAgreementEnabled.value && !agreementAccepted.value
)

const authActionDisabled = computed(
  () => isLoading.value || !publicSettingsLoaded.value || agreementGateActive.value
)

const siteName = computed(() => appStore.siteName || appStore.cachedPublicSettings?.site_name || 'Sub2API')
const siteLogo = computed(() => sanitizeUrl(appStore.siteLogo || appStore.cachedPublicSettings?.site_logo || '', { allowRelative: true, allowDataUrl: true }))
const defaultDashboardPath = computed(() => authStore.isAdmin ? '/admin/dashboard' : '/dashboard')

const loginHighlights: Array<{ title: string; description: string; icon: InstanceType<typeof Icon>['$props']['name'] }> = [
  { title: '自动分流', description: '按账号角色进入管理员后台或用户控制台。', icon: 'swap' },
  { title: 'Key 管理', description: '普通用户登录后即可管理项目 Key。', icon: 'key' },
  { title: '用量可查', description: '余额、套餐、调用日志一处核验。', icon: 'chart' },
]

const showOAuthLogin = computed(
  () =>
    !backendModeEnabled.value &&
    (linuxdoOAuthEnabled.value ||
      wechatOAuthEnabled.value ||
      oidcOAuthEnabled.value ||
      githubOAuthEnabled.value ||
      googleOAuthEnabled.value)
)

watch(validationToastMessage, (value, previousValue) => {
  if (value && value !== previousValue) {
    appStore.showError(value)
  }
})

// ==================== Lifecycle ====================

onMounted(async () => {
  const expiredFlag = sessionStorage.getItem('auth_expired')
  if (expiredFlag) {
    sessionStorage.removeItem('auth_expired')
    const message = t('auth.reloginRequired')
    errorMessage.value = message
    appStore.showWarning(message)
  }

  try {
    const settings = await getPublicSettings()
    turnstileEnabled.value = settings.turnstile_enabled
    turnstileSiteKey.value = settings.turnstile_site_key || ''
    linuxdoOAuthEnabled.value = settings.linuxdo_oauth_enabled
    wechatOAuthEnabled.value = isWeChatWebOAuthEnabled(settings)
    backendModeEnabled.value = settings.backend_mode_enabled
    oidcOAuthEnabled.value = settings.oidc_oauth_enabled
    oidcOAuthProviderName.value = settings.oidc_oauth_provider_name || 'OIDC'
    githubOAuthEnabled.value = settings.github_oauth_enabled
    googleOAuthEnabled.value = settings.google_oauth_enabled
    backendModeEnabled.value = settings.backend_mode_enabled
    passwordResetEnabled.value = settings.password_reset_enabled
    applyLoginAgreementSettings(settings)
  } catch (error) {
    console.error('Failed to load public settings:', error)
    loginAgreementEnabled.value = false
    agreementAccepted.value = true
  } finally {
    publicSettingsLoaded.value = true
  }
})

// ==================== Login Agreement ====================

function applyLoginAgreementSettings(settings: {
  login_agreement_enabled?: boolean
  login_agreement_mode?: string
  login_agreement_updated_at?: string
  login_agreement_revision?: string
  login_agreement_documents?: LoginAgreementDocument[]
}): void {
  const documents = Array.isArray(settings.login_agreement_documents)
    ? settings.login_agreement_documents.filter((doc) => doc.title?.trim())
    : []
  loginAgreementDocuments.value = documents
  loginAgreementEnabled.value = settings.login_agreement_enabled === true && documents.length > 0
  loginAgreementMode.value = settings.login_agreement_mode === 'checkbox' ? 'checkbox' : 'modal'
  loginAgreementUpdatedAt.value = settings.login_agreement_updated_at || ''
  loginAgreementRevision.value =
    settings.login_agreement_revision ||
    `${loginAgreementUpdatedAt.value}:${documents.map((doc) => `${doc.id}:${doc.title}`).join('|')}`

  agreementAccepted.value = !loginAgreementEnabled.value || hasAcceptedLoginAgreement(loginAgreementRevision.value)
  showAgreementModal.value =
    loginAgreementEnabled.value && !agreementAccepted.value && loginAgreementMode.value !== 'checkbox'
}

function hasAcceptedLoginAgreement(revision: string): boolean {
  if (!revision) {
    return false
  }
  try {
    const raw = localStorage.getItem(LOGIN_AGREEMENT_STORAGE_KEY)
    if (!raw) {
      return false
    }
    const parsed = JSON.parse(raw) as { revision?: string }
    return parsed.revision === revision
  } catch {
    return false
  }
}

function acceptLoginAgreement(): void {
  if (loginAgreementRevision.value) {
    localStorage.setItem(
      LOGIN_AGREEMENT_STORAGE_KEY,
      JSON.stringify({
        revision: loginAgreementRevision.value,
        accepted_at: new Date().toISOString()
      })
    )
  }
  agreementAccepted.value = true
  showAgreementModal.value = false
}

function rejectLoginAgreement(): void {
  localStorage.removeItem(LOGIN_AGREEMENT_STORAGE_KEY)
  agreementAccepted.value = false
  showAgreementModal.value = false
  appStore.showWarning('未同意最新条款前，无法输入账号密码或使用快捷登录。')
}

// ==================== Turnstile Handlers ====================

function onTurnstileVerify(token: string): void {
  turnstileToken.value = token
  errors.turnstile = ''
}

function onTurnstileExpire(): void {
  turnstileToken.value = ''
  errors.turnstile = t('auth.turnstileExpired')
}

function onTurnstileError(): void {
  turnstileToken.value = ''
  errors.turnstile = t('auth.turnstileFailed')
}

// ==================== Validation ====================

function validateForm(): boolean {
  // Reset errors
  errors.email = ''
  errors.password = ''
  errors.turnstile = ''

  let isValid = true

  if (agreementGateActive.value) {
    appStore.showWarning('请先阅读并同意最新条款后再登录。')
    if (loginAgreementMode.value !== 'checkbox') {
      showAgreementModal.value = true
    }
    return false
  }

  // Email validation
  if (!formData.email.trim()) {
    errors.email = t('auth.emailRequired')
    isValid = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
    errors.email = t('auth.invalidEmail')
    isValid = false
  }

  // Password validation
  if (!formData.password) {
    errors.password = t('auth.passwordRequired')
    isValid = false
  } else if (formData.password.length < 6) {
    errors.password = t('auth.passwordMinLength')
    isValid = false
  }

  // Turnstile validation
  if (turnstileEnabled.value && !turnstileToken.value) {
    errors.turnstile = t('auth.completeVerification')
    isValid = false
  }

  return isValid
}

// ==================== Form Handlers ====================

async function handleLogin(): Promise<void> {
  // Clear previous error
  errorMessage.value = ''

  // Validate form
  if (!validateForm()) {
    return
  }

  isLoading.value = true

  try {
    // Call auth store login
    const response = await authStore.login({
      email: formData.email,
      password: formData.password,
      turnstile_token: turnstileEnabled.value ? turnstileToken.value : undefined
    })

    // Check if 2FA is required
    if (isTotp2FARequired(response)) {
      const totpResponse = response as TotpLoginResponse
      totpTempToken.value = totpResponse.temp_token || ''
      totpUserEmailMasked.value = totpResponse.user_email_masked || ''
      show2FAModal.value = true
      isLoading.value = false
      return
    }

    // Show success toast
    clearAllAffiliateReferralCodes()
    appStore.showSuccess(t('auth.loginSuccess'))

    // Redirect to intended route, or role-based default console.
    const redirectTo = (router.currentRoute.value.query.redirect as string) || defaultDashboardPath.value
    await router.push(redirectTo)
  } catch (error: unknown) {
    // Reset Turnstile on error
    if (turnstileRef.value) {
      turnstileRef.value.reset()
      turnstileToken.value = ''
    }

    errorMessage.value = extractI18nErrorMessage(error, t, 'auth.errors', t('auth.loginFailed'))

    // Also show error toast
    appStore.showError(errorMessage.value)
  } finally {
    isLoading.value = false
  }
}

// ==================== 2FA Handlers ====================

async function handle2FAVerify(code: string): Promise<void> {
  if (totpModalRef.value) {
    totpModalRef.value.setVerifying(true)
  }

  try {
    await authStore.login2FA(totpTempToken.value, code)

    // Close modal and show success
    show2FAModal.value = false
    clearAllAffiliateReferralCodes()
    appStore.showSuccess(t('auth.loginSuccess'))

    // Redirect to intended route, or role-based default console.
    const redirectTo = (router.currentRoute.value.query.redirect as string) || defaultDashboardPath.value
    await router.push(redirectTo)
  } catch (error: unknown) {
    const err = error as { message?: string; response?: { data?: { message?: string } } }
    const message = err.response?.data?.message || err.message || t('profile.totp.loginFailed')

    if (totpModalRef.value) {
      totpModalRef.value.setError(message)
      totpModalRef.value.setVerifying(false)
    }
  }
}

function handle2FACancel(): void {
  show2FAModal.value = false
  totpTempToken.value = ''
  totpUserEmailMasked.value = ''
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: all 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
