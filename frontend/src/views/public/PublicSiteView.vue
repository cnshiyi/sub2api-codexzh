<template>
  <div v-if="shouldRenderCustomHome" class="min-h-screen">
    <iframe
      v-if="isHomeContentUrl"
      :src="homeContent.trim()"
      class="h-screen w-full border-0"
      allowfullscreen
    ></iframe>
    <div v-else v-html="homeContent"></div>
  </div>

  <div v-else class="min-h-screen bg-[#fffaf5] text-slate-900">
    <div
      v-if="pageKind === 'home' && snowEnabled"
      class="pointer-events-none fixed inset-0 z-30 overflow-hidden"
      aria-hidden="true"
    >
      <span
        v-for="snow in snowflakes"
        :key="snow.id"
        class="public-snowflake absolute text-[#d87757]/35"
        :style="snow.style"
      >
        *
      </span>
    </div>

    <header class="sticky top-0 z-40 border-b border-orange-100/80 bg-white/90 shadow-sm shadow-orange-950/[0.03] backdrop-blur-xl">
      <nav class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <router-link to="/" class="flex min-w-0 items-center gap-3" @click="isMenuOpen = false">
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
          <span class="truncate text-lg font-bold tracking-normal text-slate-900">{{ siteName }}</span>
        </router-link>

        <div class="hidden items-center gap-8 text-sm font-medium text-slate-700 lg:flex">
          <router-link to="/" :class="navLinkClass('/')">首页</router-link>
          <router-link to="/features" :class="navLinkClass('/features')">功能</router-link>
          <router-link to="/docs" :class="navLinkClass('/docs')">教程</router-link>
          <router-link to="/pricing" :class="navLinkClass('/pricing')">定价</router-link>
          <router-link to="/console" :class="navLinkClass('/console')">控制台</router-link>
          <router-link to="/models" :class="navLinkClass('/models')">模型</router-link>
          <router-link to="/faq" :class="navLinkClass('/faq')">常见问题</router-link>
          <div class="group relative">
            <button
              type="button"
              class="inline-flex items-center gap-1 transition hover:text-[#d87757]"
              title="更多中转"
            >
              更多中转
              <Icon name="chevronDown" size="xs" class="text-slate-500" />
            </button>
            <div class="invisible absolute right-0 top-full z-50 mt-3 w-64 translate-y-1 rounded-2xl border border-orange-100 bg-white p-2 opacity-0 shadow-xl shadow-orange-950/[0.08] transition group-hover:visible group-hover:translate-y-0 group-hover:opacity-100">
              <a
                v-for="item in moreRelayLinks"
                :key="item.href"
                :href="item.href"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-start gap-3 rounded-xl px-3 py-3 hover:bg-orange-50"
              >
                <Icon :name="item.icon" size="sm" class="mt-0.5 text-[#d87757]" />
                <span>
                  <span class="block text-sm font-semibold text-slate-900">{{ item.label }}</span>
                  <span class="mt-0.5 block text-xs leading-5 text-slate-500">{{ item.description }}</span>
                </span>
              </a>
            </div>
          </div>
        </div>

        <div class="hidden items-center gap-2 lg:flex">
          <div class="rounded-xl border border-orange-100 bg-white">
            <LocaleSwitcher />
          </div>
          <button
            type="button"
            class="inline-flex h-10 w-10 items-center justify-center rounded-xl border border-orange-100 bg-white text-slate-600 transition hover:bg-orange-50 hover:text-[#d87757]"
            :title="isDark ? '切换浅色模式' : '切换深色模式'"
            @click="toggleTheme"
          >
            <Icon v-if="isDark" name="sun" size="sm" />
            <Icon v-else name="moon" size="sm" />
          </button>
          <router-link
            :to="isAuthenticated ? dashboardPath : '/login'"
            class="inline-flex h-10 items-center gap-2 rounded-xl bg-gradient-to-r from-[#d87757] to-[#c55d3d] px-5 text-sm font-semibold text-white shadow-lg shadow-orange-950/15 transition hover:brightness-105"
          >
            <Icon :name="isAuthenticated ? 'grid' : 'login'" size="sm" />
            {{ isAuthenticated ? '控制台' : '登录' }}
          </router-link>
        </div>

        <button
          type="button"
          class="inline-flex h-10 w-10 items-center justify-center rounded-xl border border-orange-100 bg-white text-slate-700 lg:hidden"
          aria-label="打开菜单"
          @click="isMenuOpen = !isMenuOpen"
        >
          <Icon :name="isMenuOpen ? 'x' : 'menu'" size="md" />
        </button>
      </nav>

      <div
        v-if="isMenuOpen"
        class="fixed inset-x-0 top-16 z-50 border-t border-orange-100 bg-white px-4 py-4 shadow-2xl shadow-orange-950/[0.08] lg:hidden"
      >
        <div class="mx-auto flex max-h-[calc(100vh-4rem)] max-w-7xl flex-col gap-1 overflow-y-auto pb-4">
          <router-link to="/" :class="mobileNavLinkClass('/')" @click="isMenuOpen = false">首页</router-link>
          <router-link to="/features" :class="mobileNavLinkClass('/features')" @click="isMenuOpen = false">功能</router-link>
          <router-link to="/docs" :class="mobileNavLinkClass('/docs')" @click="isMenuOpen = false">教程</router-link>
          <router-link to="/pricing" :class="mobileNavLinkClass('/pricing')" @click="isMenuOpen = false">定价</router-link>
          <router-link to="/console" :class="mobileNavLinkClass('/console')" @click="isMenuOpen = false">控制台</router-link>
          <router-link to="/models" :class="mobileNavLinkClass('/models')" @click="isMenuOpen = false">模型</router-link>
          <router-link to="/faq" :class="mobileNavLinkClass('/faq')" @click="isMenuOpen = false">常见问题</router-link>
          <a
            v-for="item in moreRelayLinks"
            :key="item.href"
            :href="item.href"
            target="_blank"
            rel="noopener noreferrer"
            class="rounded-lg px-3 py-2 text-sm font-medium text-slate-700"
            @click="isMenuOpen = false"
          >
            {{ item.label }}
          </a>
          <div class="mt-3 flex items-center gap-2">
            <div class="rounded-lg border border-orange-100 bg-white">
              <LocaleSwitcher />
            </div>
            <button
              type="button"
              class="inline-flex h-10 w-10 items-center justify-center rounded-lg border border-orange-100 bg-white text-slate-600"
              @click="toggleTheme"
            >
              <Icon v-if="isDark" name="sun" size="sm" />
              <Icon v-else name="moon" size="sm" />
            </button>
            <router-link
              :to="isAuthenticated ? dashboardPath : '/login'"
              class="inline-flex h-10 flex-1 items-center justify-center gap-2 rounded-lg bg-gradient-to-r from-[#d87757] to-[#c55d3d] px-4 text-sm font-semibold text-white"
              @click="isMenuOpen = false"
            >
              <Icon :name="isAuthenticated ? 'grid' : 'login'" size="sm" />
              {{ isAuthenticated ? '控制台' : '登录' }}
            </router-link>
          </div>
        </div>
      </div>
    </header>

    <main>
      <template v-if="pageKind === 'home'">
        <section class="relative isolate flex min-h-[calc(100vh-4rem)] items-center overflow-hidden bg-gradient-to-br from-orange-50 via-white to-rose-50 px-4 py-20 sm:px-6 lg:px-8">
          <div class="absolute inset-0 -z-10 bg-[linear-gradient(rgba(216,119,87,0.08)_1px,transparent_1px),linear-gradient(90deg,rgba(216,119,87,0.08)_1px,transparent_1px)] bg-[size:96px_96px]"></div>
          <div class="absolute left-1/2 top-20 -z-10 h-96 w-96 -translate-x-1/2 rounded-full bg-[#d87757]/10 blur-3xl"></div>
          <div class="mx-auto max-w-5xl text-center">
            <div class="inline-flex items-center gap-2 rounded-full border border-[#d87757]/20 bg-white px-4 py-2 text-sm font-medium text-[#d87757] shadow-lg shadow-orange-950/10">
              <Icon name="sparkles" size="sm" />
              为高效开发量身打造
            </div>

            <h1 class="mt-8 text-5xl font-bold leading-tight tracking-normal sm:text-7xl lg:text-8xl">
              <span class="block text-[#d87757]">
                {{ siteName }}
              </span>
              <span class="mt-2 block text-slate-900">AI 驱动的编程中转站</span>
            </h1>

            <p class="mx-auto mt-8 max-w-3xl text-lg leading-8 text-slate-600 sm:text-xl">
              {{ siteSubtitle || '面向 Codex、Claude Code、Gemini CLI 等开发者工作流，提供稳定中转、额度管理、调用明细和团队控制台。' }}
            </p>

            <div class="mt-10 flex flex-wrap justify-center gap-3 text-sm text-slate-700">
              <span
                v-for="chip in heroChips"
                :key="chip"
                class="inline-flex items-center gap-2 rounded-full border border-orange-100 bg-white px-4 py-3 shadow-lg shadow-orange-950/5"
              >
                <Icon name="checkCircle" size="sm" class="text-emerald-500" />
                {{ chip }}
              </span>
            </div>

            <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row">
              <router-link
                :to="isAuthenticated ? dashboardPath : '/login'"
                class="inline-flex h-14 min-w-44 items-center justify-center gap-2 rounded-2xl bg-gradient-to-r from-[#d87757] to-[#c55d3d] px-6 text-base font-semibold text-white shadow-xl shadow-orange-950/20 transition hover:brightness-105"
              >
                立即使用
                <Icon name="arrowRight" size="sm" />
              </router-link>
              <button
                type="button"
                class="inline-flex h-14 min-w-44 items-center justify-center gap-2 rounded-2xl border border-orange-100 bg-white px-6 text-base font-semibold text-slate-700 shadow-lg shadow-orange-950/5 transition hover:border-[#d87757]/30"
                @click="scrollToId('demo')"
              >
                <Icon name="play" size="md" />
                观看演示
              </button>
            </div>
          </div>

          <button
            type="button"
            class="absolute bottom-8 left-1/2 z-10 inline-flex -translate-x-1/2 items-center gap-2 rounded-full border border-orange-100 bg-white/80 px-4 py-2 text-sm font-medium text-slate-600 backdrop-blur transition hover:bg-white"
            @click="snowEnabled = !snowEnabled"
          >
            <span class="text-[#d87757]">*</span>
            {{ snowEnabled ? '雪花' : '开启雪花' }}
          </button>
        </section>

        <section id="features" class="border-t border-orange-100 bg-white px-4 py-20 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-7xl">
            <SectionHeading
              eyebrow="核心能力"
              title="强大功能，助力开发"
              description="从稳定接入到成本核算，把开发者最关心的模型、额度、速度和记录做成可运营的产品能力。"
            />
            <div class="mt-10 grid gap-4 md:grid-cols-2 lg:grid-cols-4">
              <article
                v-for="feature in featureCards"
                :key="feature.title"
                class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04] transition hover:-translate-y-1 hover:shadow-xl hover:shadow-orange-950/[0.08]"
              >
                <div class="flex h-12 w-12 items-center justify-center rounded-2xl bg-orange-50 text-[#d87757]">
                  <Icon :name="feature.icon" size="lg" />
                </div>
                <h3 class="mt-5 text-lg font-semibold text-slate-900">{{ feature.title }}</h3>
                <p class="mt-3 text-sm leading-6 text-slate-500">{{ feature.description }}</p>
              </article>
            </div>
          </div>
        </section>

        <section id="demo" class="relative border-t border-orange-100 bg-[#fffaf5] px-4 py-24 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-6xl text-center">
            <div class="inline-flex items-center gap-2 rounded-full border border-[#d87757]/20 bg-white px-4 py-2 text-sm font-medium text-[#d87757] shadow-sm">
              <Icon name="play" size="sm" />
              功能演示 · 控制台
            </div>
            <h2 class="mt-6 text-4xl font-bold tracking-normal text-slate-900 sm:text-5xl">
              <span class="text-[#d87757]">{{ siteName }}</span>
              控制台演示
            </h2>
            <p class="mx-auto mt-5 max-w-3xl text-base leading-7 text-slate-600">
              从充值、生成 API Key、选择模型到查看每一次调用，把中转站最关键的运营动作集中在一个控制台里。
            </p>

            <div class="mt-8 flex flex-wrap justify-center gap-3 text-sm text-slate-600">
              <span v-for="item in demoTags" :key="item" class="rounded-full border border-orange-100 bg-white px-4 py-2 shadow-sm shadow-orange-950/[0.03]">
                {{ item }}
              </span>
            </div>

            <div class="mx-auto mt-12 max-w-6xl overflow-hidden rounded-2xl border border-slate-200 bg-[#0b1020] text-left shadow-2xl shadow-orange-950/20">
              <div class="flex flex-col gap-3 border-b border-white/[0.06] px-4 py-3 sm:flex-row sm:items-center sm:justify-between">
                <div class="flex items-center gap-3">
                  <div class="flex items-center gap-2">
                    <span class="h-3 w-3 rounded-full bg-rose-500"></span>
                    <span class="h-3 w-3 rounded-full bg-amber-400"></span>
                    <span class="h-3 w-3 rounded-full bg-emerald-500"></span>
                  </div>
                  <span class="text-xs font-medium text-slate-500">console.{{ siteName.toLowerCase() }}.local</span>
                </div>
                <div class="flex flex-wrap gap-2 text-xs text-slate-400">
                  <span class="rounded-full border border-emerald-300/20 bg-emerald-300/10 px-2.5 py-1 text-emerald-200">OpenAI 兼容</span>
                  <span class="rounded-full border border-orange-300/20 bg-orange-300/10 px-2.5 py-1 text-orange-200">自动计费</span>
                  <span class="rounded-full border border-sky-300/20 bg-sky-300/10 px-2.5 py-1 text-sky-200">多通道调度</span>
                </div>
              </div>

              <div class="grid min-h-[560px] lg:grid-cols-[220px_1fr]">
                <aside class="border-b border-white/[0.06] bg-white/[0.02] p-4 lg:border-b-0 lg:border-r">
                  <div class="flex items-center gap-3 rounded-lg bg-white/[0.04] p-3">
                    <span class="flex h-9 w-9 items-center justify-center rounded-lg bg-orange-300 text-sm font-bold text-slate-950">CZ</span>
                    <div class="min-w-0">
                      <p class="truncate text-sm font-semibold text-white">开发者控制台</p>
                      <p class="text-xs text-slate-500">团队版 · Pro</p>
                    </div>
                  </div>
                  <div class="mt-4 space-y-1">
                    <button
                      v-for="item in consoleNavItems"
                      :key="item.label"
                      type="button"
                      class="flex w-full items-center gap-2 rounded-lg px-3 py-2 text-sm"
                      :class="item.active ? 'bg-orange-300/10 text-orange-100' : 'text-slate-400'"
                    >
                      <Icon :name="item.icon" size="sm" />
                      {{ item.label }}
                    </button>
                  </div>
                </aside>

                <div class="p-4 sm:p-5">
                  <div class="flex flex-col gap-4 lg:flex-row lg:items-start lg:justify-between">
                    <div>
                      <p class="text-sm font-medium text-orange-200">总览</p>
                      <h3 class="mt-1 text-2xl font-semibold tracking-normal text-white">API 中转站运营面板</h3>
                    </div>
                    <div class="flex flex-wrap gap-2">
                      <button class="inline-flex h-9 items-center gap-2 rounded-lg border border-white/10 bg-white/[0.04] px-3 text-sm text-slate-200">
                        <Icon name="key" size="sm" />
                        新建 Key
                      </button>
                      <button class="inline-flex h-9 items-center gap-2 rounded-lg bg-orange-300 px-3 text-sm font-semibold text-slate-950">
                        <Icon name="creditCard" size="sm" />
                        充值
                      </button>
                    </div>
                  </div>

                  <div class="mt-5 grid gap-3 md:grid-cols-2 xl:grid-cols-4">
                    <MetricTile v-for="metric in consoleMetrics" :key="metric.label" :label="metric.label" :value="metric.value" :tone="metric.tone" />
                  </div>

                  <div class="mt-4 grid gap-4 xl:grid-cols-[1.05fr_0.95fr]">
                    <section class="rounded-lg border border-white/[0.06] bg-white/[0.03] p-4">
                      <div class="flex items-center justify-between">
                        <div>
                          <p class="text-sm font-semibold text-white">模型通道健康</p>
                          <p class="mt-1 text-xs text-slate-500">自动避开限流账号，优先选择可用通道</p>
                        </div>
                        <Icon name="refresh" size="sm" class="text-slate-500" />
                      </div>
                      <div class="mt-4 space-y-3">
                        <div v-for="channel in channelHealth" :key="channel.name">
                          <div class="mb-1 flex items-center justify-between text-xs">
                            <span class="font-medium text-slate-200">{{ channel.name }}</span>
                            <span class="text-slate-500">{{ channel.latency }} · {{ channel.status }}</span>
                          </div>
                          <div class="h-2 overflow-hidden rounded-full bg-white/[0.06]">
                            <div class="h-full rounded-full" :class="channel.barClass" :style="{ width: channel.health }"></div>
                          </div>
                        </div>
                      </div>
                    </section>

                    <section class="rounded-lg border border-white/[0.06] bg-white/[0.03] p-4">
                      <div class="flex items-center justify-between">
                        <div>
                          <p class="text-sm font-semibold text-white">当前 API Key</p>
                          <p class="mt-1 text-xs text-slate-500">按用户、分组、模型分别限额</p>
                        </div>
                        <span class="rounded-full bg-emerald-300/10 px-2 py-1 text-xs text-emerald-300">active</span>
                      </div>
                      <div class="mt-4 rounded-lg border border-white/[0.06] bg-black/20 p-3 font-mono text-xs text-slate-300">
                        sk-live-9f7a•••••••••••••••••••pQ2m
                      </div>
                      <div class="mt-3 grid grid-cols-3 gap-2 text-xs">
                        <div v-for="limit in keyLimits" :key="limit.label" class="rounded-lg bg-white/[0.04] p-3">
                          <p class="text-slate-500">{{ limit.label }}</p>
                          <p class="mt-1 font-semibold text-white">{{ limit.value }}</p>
                        </div>
                      </div>
                    </section>
                  </div>

                  <div class="mt-4 overflow-hidden rounded-lg border border-white/[0.06]">
                    <div class="grid grid-cols-[1fr_0.9fr_0.8fr_0.7fr_0.7fr] bg-white/[0.03] px-4 py-3 text-xs font-semibold text-slate-500">
                      <span>模型</span><span>用户 / Key</span><span>Tokens</span><span>状态</span><span class="text-right">费用</span>
                    </div>
                    <div
                      v-for="row in logRows"
                      :key="row.time"
                      class="grid grid-cols-[1fr_0.9fr_0.8fr_0.7fr_0.7fr] border-t border-white/[0.06] px-4 py-3 text-sm text-slate-300"
                    >
                      <span class="font-medium text-white">{{ row.model }}</span>
                      <span class="truncate">{{ row.user }}</span>
                      <span>{{ row.tokens }}</span>
                      <span class="text-emerald-300">{{ row.type }}</span>
                      <span class="text-right">{{ row.cost }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section class="border-t border-orange-100 bg-white px-4 py-20 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-7xl">
            <SectionHeading
              eyebrow="模型"
              title="覆盖主流编程模型"
              description="以 OpenAI 兼容协议为入口，面向 Codex、Claude Code、Gemini CLI 等工具提供稳定接入。"
            />
            <div class="mt-10 grid gap-4 md:grid-cols-2 xl:grid-cols-4">
              <article v-for="model in models" :key="model.name" class="rounded-2xl border border-orange-100 bg-gradient-to-br from-white to-orange-50/60 p-5 shadow-lg shadow-orange-950/[0.04]">
                <div class="flex items-start justify-between gap-3">
                  <div>
                    <h3 class="font-semibold text-slate-900">{{ model.name }}</h3>
                    <p class="mt-2 text-sm text-slate-500">{{ model.scene }}</p>
                  </div>
                  <span class="rounded-full bg-emerald-50 px-2.5 py-1 text-xs font-semibold text-emerald-700">{{ model.status }}</span>
                </div>
                <p class="mt-5 rounded-xl bg-white px-3 py-2 text-sm text-[#d87757] ring-1 ring-orange-100">{{ model.capability }}</p>
              </article>
            </div>
          </div>
        </section>

        <section class="border-t border-orange-100 bg-[#fffaf5] px-4 py-20 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-7xl">
            <SectionHeading
              eyebrow="FAQ"
              title="常见问题先讲清楚"
              description="参考真实中转站用户会问的问题，把额度、配置、速度、报错和售后规则前置展示。"
            />
            <div class="mt-10 grid gap-4 md:grid-cols-2 xl:grid-cols-3">
              <article v-for="item in faqs.slice(0, 6)" :key="item.q" class="rounded-2xl border border-orange-100 bg-white p-5 shadow-lg shadow-orange-950/[0.04]">
                <h3 class="text-base font-semibold text-[#d87757]">{{ item.q }}</h3>
                <p class="mt-3 text-sm leading-6 text-slate-600">{{ item.a }}</p>
              </article>
            </div>
            <div class="mt-8 text-center">
              <router-link to="/faq" class="inline-flex h-11 items-center gap-2 rounded-xl bg-gradient-to-r from-[#d87757] to-[#c55d3d] px-5 text-sm font-semibold text-white shadow-lg shadow-orange-950/15">
                查看全部问题
                <Icon name="arrowRight" size="sm" />
              </router-link>
            </div>
          </div>
        </section>
      </template>

      <section v-else-if="pageKind === 'console'" class="bg-[#fffaf5] px-4 py-16 sm:px-6 lg:px-8">
        <div class="mx-auto max-w-7xl">
          <SectionHeading
            eyebrow="控制台"
            title="把中转站运营放进一个后台"
            description="用户看余额、生成 Key、查调用记录；管理员看账号池、通道健康、订单、风控和团队成员。"
          />

          <div class="mt-10 grid gap-6 lg:grid-cols-[0.8fr_1.2fr]">
            <aside class="rounded-2xl border border-orange-100 bg-white p-5 shadow-xl shadow-orange-950/[0.05]">
              <h2 class="text-lg font-semibold text-slate-900">控制台模块</h2>
              <div class="mt-5 space-y-2">
                <button
                  v-for="item in consolePageSections"
                  :key="item.title"
                  type="button"
                  class="flex w-full items-center gap-3 rounded-xl border border-orange-100 bg-orange-50/60 px-4 py-3 text-left"
                >
                  <span class="flex h-9 w-9 items-center justify-center rounded-lg bg-white text-[#d87757] shadow-sm">
                    <Icon :name="item.icon" size="sm" />
                  </span>
                  <span>
                    <span class="block text-sm font-semibold text-slate-900">{{ item.title }}</span>
                    <span class="mt-0.5 block text-xs text-slate-500">{{ item.summary }}</span>
                  </span>
                </button>
              </div>
            </aside>

            <div class="overflow-hidden rounded-2xl border border-slate-200 bg-[#0b1020] shadow-2xl shadow-orange-950/20">
              <div class="flex items-center justify-between border-b border-white/[0.06] px-4 py-3">
                <div class="flex items-center gap-2">
                  <span class="h-3 w-3 rounded-full bg-rose-500"></span>
                  <span class="h-3 w-3 rounded-full bg-amber-400"></span>
                  <span class="h-3 w-3 rounded-full bg-emerald-500"></span>
                </div>
                <span class="text-xs font-medium text-slate-500">admin.console.preview</span>
              </div>
              <div class="grid lg:grid-cols-[220px_1fr]">
                <aside class="border-b border-white/[0.06] bg-white/[0.02] p-4 lg:border-b-0 lg:border-r">
                  <div class="flex items-center gap-3 rounded-lg bg-white/[0.04] p-3">
                    <span class="flex h-9 w-9 items-center justify-center rounded-lg bg-orange-300 text-sm font-bold text-slate-950">CZ</span>
                    <div>
                      <p class="text-sm font-semibold text-white">管理员后台</p>
                      <p class="text-xs text-slate-500">运营中</p>
                    </div>
                  </div>
                  <div class="mt-4 space-y-1">
                    <div v-for="item in consoleNavItems" :key="item.label" class="flex items-center gap-2 rounded-lg px-3 py-2 text-sm" :class="item.active ? 'bg-orange-300/10 text-orange-100' : 'text-slate-400'">
                      <Icon :name="item.icon" size="sm" />
                      {{ item.label }}
                    </div>
                  </div>
                </aside>
                <div class="p-5">
                  <div class="grid gap-3 md:grid-cols-2 xl:grid-cols-4">
                    <MetricTile v-for="metric in consoleMetrics" :key="metric.label" :label="metric.label" :value="metric.value" :tone="metric.tone" />
                  </div>
                  <div class="mt-4 grid gap-4 xl:grid-cols-2">
                    <section class="rounded-lg border border-white/[0.06] bg-white/[0.03] p-4">
                      <p class="text-sm font-semibold text-white">通道健康</p>
                      <div class="mt-4 space-y-3">
                        <div v-for="channel in channelHealth" :key="channel.name">
                          <div class="mb-1 flex items-center justify-between text-xs">
                            <span class="font-medium text-slate-200">{{ channel.name }}</span>
                            <span class="text-slate-500">{{ channel.latency }} · {{ channel.status }}</span>
                          </div>
                          <div class="h-2 overflow-hidden rounded-full bg-white/[0.06]">
                            <div class="h-full rounded-full" :class="channel.barClass" :style="{ width: channel.health }"></div>
                          </div>
                        </div>
                      </div>
                    </section>
                    <section class="rounded-lg border border-white/[0.06] bg-white/[0.03] p-4">
                      <p class="text-sm font-semibold text-white">订单与额度</p>
                      <div class="mt-4 space-y-3">
                        <div v-for="order in consoleOrders" :key="order.id" class="flex items-center justify-between rounded-lg bg-white/[0.04] px-3 py-2 text-sm">
                          <span class="text-slate-300">{{ order.id }}</span>
                          <span class="font-semibold text-white">{{ order.amount }}</span>
                          <span class="text-emerald-300">{{ order.status }}</span>
                        </div>
                      </div>
                    </section>
                  </div>
                  <div class="mt-4 overflow-x-auto rounded-lg border border-white/[0.06]">
                    <div class="min-w-[680px]">
                      <div class="grid grid-cols-[1fr_0.9fr_0.8fr_0.7fr_0.7fr] bg-white/[0.03] px-4 py-3 text-xs font-semibold text-slate-500">
                        <span>模型</span><span>用户 / Key</span><span>Tokens</span><span>状态</span><span class="text-right">费用</span>
                      </div>
                      <div v-for="row in logRows" :key="row.time" class="grid grid-cols-[1fr_0.9fr_0.8fr_0.7fr_0.7fr] border-t border-white/[0.06] px-4 py-3 text-sm text-slate-300">
                        <span class="font-medium text-white">{{ row.model }}</span>
                        <span class="truncate">{{ row.user }}</span>
                        <span>{{ row.tokens }}</span>
                        <span class="text-emerald-300">{{ row.type }}</span>
                        <span class="text-right">{{ row.cost }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="mt-10 grid gap-4 md:grid-cols-2 xl:grid-cols-3">
            <article v-for="item in consolePageSections" :key="item.title" class="rounded-2xl border border-orange-100 bg-white p-5 shadow-lg shadow-orange-950/[0.04]">
              <Icon :name="item.icon" size="lg" class="text-[#d87757]" />
              <h3 class="mt-4 text-lg font-semibold text-slate-900">{{ item.title }}</h3>
              <p class="mt-2 text-sm leading-6 text-slate-600">{{ item.description }}</p>
            </article>
          </div>

          <div class="mt-10 grid gap-6 lg:grid-cols-2">
            <section class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
              <div class="flex items-center gap-3">
                <Icon name="user" size="lg" class="text-[#d87757]" />
                <h2 class="text-xl font-semibold text-slate-900">用户控制台视角</h2>
              </div>
              <div class="mt-5 space-y-3">
                <div v-for="item in userConsoleFlows" :key="item.title" class="rounded-xl bg-[#fffaf5] p-4">
                  <p class="text-sm font-semibold text-slate-900">{{ item.title }}</p>
                  <p class="mt-1 text-sm leading-6 text-slate-600">{{ item.description }}</p>
                </div>
              </div>
            </section>

            <section class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
              <div class="flex items-center gap-3">
                <Icon name="shield" size="lg" class="text-[#d87757]" />
                <h2 class="text-xl font-semibold text-slate-900">管理员运营视角</h2>
              </div>
              <div class="mt-5 space-y-3">
                <div v-for="item in adminConsoleFlows" :key="item.title" class="rounded-xl bg-[#fffaf5] p-4">
                  <p class="text-sm font-semibold text-slate-900">{{ item.title }}</p>
                  <p class="mt-1 text-sm leading-6 text-slate-600">{{ item.description }}</p>
                </div>
              </div>
            </section>
          </div>

          <section class="mt-10 rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
            <div class="flex flex-col gap-2 sm:flex-row sm:items-end sm:justify-between">
              <div>
                <p class="text-sm font-semibold text-[#d87757]">业务闭环</p>
                <h2 class="mt-1 text-2xl font-semibold text-slate-900">从下单到调用的完整链路</h2>
              </div>
              <router-link to="/docs" class="text-sm font-semibold text-[#d87757]">查看配置教程</router-link>
            </div>
            <div class="mt-6 grid gap-4 md:grid-cols-2 xl:grid-cols-4">
              <div v-for="step in consoleLifecycle" :key="step.title" class="rounded-2xl bg-[#fffaf5] p-5 ring-1 ring-orange-100">
                <span class="text-xs font-semibold text-[#d87757]">{{ step.badge }}</span>
                <h3 class="mt-2 text-base font-semibold text-slate-900">{{ step.title }}</h3>
                <p class="mt-2 text-sm leading-6 text-slate-600">{{ step.description }}</p>
              </div>
            </div>
          </section>

          <div class="mt-10 grid gap-6 xl:grid-cols-[1.05fr_0.95fr]">
            <section class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
              <div class="flex items-center gap-3">
                <Icon name="clipboard" size="lg" class="text-[#d87757]" />
                <h2 class="text-xl font-semibold text-slate-900">后台配置清单</h2>
              </div>
              <div class="mt-5 overflow-x-auto rounded-xl border border-orange-100">
                <div class="min-w-[720px]">
                  <div class="grid grid-cols-[0.8fr_1.1fr_1.4fr_0.8fr] bg-orange-50 px-4 py-3 text-xs font-semibold text-slate-500">
                    <span>模块</span><span>关键配置</span><span>说明</span><span>状态</span>
                  </div>
                  <div v-for="item in consoleConfigChecklist" :key="item.module" class="grid grid-cols-[0.8fr_1.1fr_1.4fr_0.8fr] border-t border-orange-100 px-4 py-3 text-sm text-slate-600">
                    <span class="font-semibold text-slate-900">{{ item.module }}</span>
                    <span>{{ item.config }}</span>
                    <span>{{ item.description }}</span>
                    <span class="font-semibold text-[#d87757]">{{ item.status }}</span>
                  </div>
                </div>
              </div>
            </section>

            <section class="rounded-2xl border border-orange-100 bg-[#fffaf5] p-6 shadow-lg shadow-orange-950/[0.04]">
              <div class="flex items-center gap-3">
                <Icon name="lock" size="lg" class="text-[#d87757]" />
                <h2 class="text-xl font-semibold text-slate-900">权限、风控与审计</h2>
              </div>
              <div class="mt-5 space-y-3">
                <div v-for="item in consoleRiskControls" :key="item.title" class="rounded-xl bg-white p-4 ring-1 ring-orange-100">
                  <div class="flex items-start gap-3">
                    <span class="mt-0.5 flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-orange-50 text-[#d87757]">
                      <Icon :name="item.icon" size="sm" />
                    </span>
                    <div>
                      <p class="text-sm font-semibold text-slate-900">{{ item.title }}</p>
                      <p class="mt-1 text-sm leading-6 text-slate-600">{{ item.description }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </section>
          </div>
        </div>
      </section>

      <section v-else-if="pageKind === 'features'" class="mx-auto max-w-7xl px-4 py-20 sm:px-6 lg:px-8">
        <SectionHeading
          eyebrow="功能"
          title="强大功能，助力开发"
          description="把 CodexZH 公开站的功能入口补成真实页面：用户能从这里继续跳到控制台、教程、模型和定价。"
        />

        <div class="mt-10 grid gap-4 md:grid-cols-2 lg:grid-cols-4">
          <article v-for="feature in featureCards" :key="feature.title" class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
            <div class="flex h-12 w-12 items-center justify-center rounded-2xl bg-orange-50 text-[#d87757]">
              <Icon :name="feature.icon" size="lg" />
            </div>
            <h2 class="mt-5 text-lg font-semibold text-slate-900">{{ feature.title }}</h2>
            <p class="mt-3 text-sm leading-6 text-slate-600">{{ feature.description }}</p>
          </article>
        </div>

        <div class="mt-10 grid gap-6 lg:grid-cols-3">
          <section v-for="block in featureFlowBlocks" :key="block.title" class="rounded-2xl border border-orange-100 bg-[#fffaf5] p-6">
            <Icon :name="block.icon" size="lg" class="text-[#d87757]" />
            <h2 class="mt-4 text-xl font-semibold text-slate-900">{{ block.title }}</h2>
            <p class="mt-3 text-sm leading-6 text-slate-600">{{ block.description }}</p>
            <router-link :to="block.to" class="mt-5 inline-flex items-center gap-2 text-sm font-semibold text-[#d87757]">
              {{ block.action }}
              <Icon name="arrowRight" size="sm" />
            </router-link>
          </section>
        </div>
      </section>

      <section v-else-if="pageKind === 'docs'" class="bg-white px-4 py-16 sm:px-6 lg:px-8">
        <div class="mx-auto max-w-7xl">
          <SectionHeading
            eyebrow="教程"
            :title="docsPage.title"
            :description="docsPage.description"
          />

          <div v-if="docsPage.backToDocs" class="mt-6">
            <router-link to="/docs/getting-started" class="inline-flex items-center gap-2 rounded-xl border border-orange-100 bg-[#fffaf5] px-4 py-2 text-sm font-semibold text-[#d87757]">
              <Icon name="arrowLeft" size="sm" />
              返回文档中心
            </router-link>
          </div>

          <div v-if="docsPage.quickCards" class="mt-10 grid gap-4 md:grid-cols-3">
            <article v-for="quick in docsQuickCards" :key="quick.title" class="rounded-2xl border border-orange-100 bg-[#fffaf5] p-5 shadow-lg shadow-orange-950/[0.04]">
              <Icon :name="quick.icon" size="lg" class="text-[#d87757]" />
              <h2 class="mt-4 text-base font-semibold text-slate-900">{{ quick.title }}</h2>
              <p class="mt-2 text-sm leading-6 text-slate-600">{{ quick.description }}</p>
            </article>
          </div>

          <div class="mt-10 grid gap-6 lg:grid-cols-[280px_1fr]">
            <aside class="h-max rounded-2xl border border-orange-100 bg-[#fffaf5] p-5">
              <h2 class="text-sm font-semibold text-slate-900">文档目录</h2>
              <div class="mt-4 space-y-2">
                <router-link v-for="section in docsSections" :key="section.id" :to="section.route" class="flex items-center gap-2 rounded-xl bg-white px-3 py-2 text-sm text-slate-700 ring-1 ring-orange-100 hover:text-[#d87757]">
                  <Icon :name="section.icon" size="sm" />
                  {{ section.title }}
                </router-link>
              </div>
            </aside>

            <div class="space-y-6">
              <section v-for="section in visibleDocsSections" :id="section.id" :key="section.id" class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
                <div class="flex items-center gap-3">
                  <span class="flex h-11 w-11 items-center justify-center rounded-xl bg-orange-50 text-[#d87757]">
                    <Icon :name="section.icon" size="md" />
                  </span>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wide text-[#d87757]">{{ section.badge }}</p>
                    <h2 class="text-xl font-semibold text-slate-900">{{ section.title }}</h2>
                  </div>
                </div>
                <p class="mt-4 text-sm leading-7 text-slate-600">{{ section.description }}</p>
                <ol class="mt-5 space-y-3">
                  <li v-for="step in section.steps" :key="step" class="flex gap-3 rounded-xl bg-[#fffaf5] p-3 text-sm leading-6 text-slate-700">
                    <Icon name="checkCircle" size="sm" class="mt-1 shrink-0 text-emerald-500" />
                    <span>{{ step }}</span>
                  </li>
                </ol>
                <pre v-if="section.code" class="mt-5 overflow-x-auto rounded-xl bg-[#0b1020] p-4 text-sm leading-7 text-slate-200"><code>{{ section.code }}</code></pre>
                <div v-if="section.notes?.length" class="mt-5 rounded-xl border border-orange-100 bg-orange-50/50 p-4">
                  <p class="text-sm font-semibold text-slate-900">注意事项</p>
                  <ul class="mt-3 space-y-2 text-sm leading-6 text-slate-600">
                    <li v-for="note in section.notes" :key="note" class="flex gap-2">
                      <Icon name="infoCircle" size="sm" class="mt-1 shrink-0 text-[#d87757]" />
                      <span>{{ note }}</span>
                    </li>
                  </ul>
                </div>
              </section>
            </div>
          </div>

          <section v-if="docsPage.showConfigRows" class="mt-10 rounded-2xl border border-orange-100 bg-[#fffaf5] p-6">
            <div class="flex items-center gap-3">
              <Icon name="cog" size="lg" class="text-[#d87757]" />
              <h2 class="text-xl font-semibold text-slate-900">配置字段说明</h2>
            </div>
            <div class="mt-5 overflow-x-auto rounded-xl border border-orange-100 bg-white">
              <div class="min-w-[760px]">
                <div class="grid grid-cols-[0.75fr_1fr_1.4fr] bg-orange-50 px-4 py-3 text-xs font-semibold text-slate-500">
                  <span>字段</span><span>示例</span><span>说明</span>
                </div>
                <div v-for="row in docsConfigRows" :key="row.key" class="grid grid-cols-[0.75fr_1fr_1.4fr] border-t border-orange-100 px-4 py-3 text-sm text-slate-600">
                  <span class="font-mono text-[#d87757]">{{ row.key }}</span>
                  <span class="truncate font-mono">{{ row.example }}</span>
                  <span>{{ row.description }}</span>
                </div>
              </div>
            </div>
          </section>

          <section v-if="docsPage.showClientMatrix" class="mt-10 rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
            <div class="flex items-center gap-3">
              <Icon name="terminal" size="lg" class="text-[#d87757]" />
              <h2 class="text-xl font-semibold text-slate-900">客户端接入矩阵</h2>
            </div>
            <div class="mt-5 grid gap-4 lg:grid-cols-2">
              <article v-for="client in docsClientMatrix" :key="client.name" class="rounded-2xl border border-orange-100 bg-[#fffaf5] p-5">
                <div class="flex items-start justify-between gap-3">
                  <div>
                    <h3 class="text-base font-semibold text-slate-900">{{ client.name }}</h3>
                    <p class="mt-1 text-sm text-slate-500">{{ client.scene }}</p>
                  </div>
                  <span class="rounded-full bg-white px-2.5 py-1 text-xs font-semibold text-[#d87757] ring-1 ring-orange-100">{{ client.level }}</span>
                </div>
                <ul class="mt-4 space-y-2 text-sm leading-6 text-slate-600">
                  <li v-for="point in client.points" :key="point" class="flex gap-2">
                    <Icon name="checkCircle" size="sm" class="mt-1 shrink-0 text-emerald-500" />
                    <span>{{ point }}</span>
                  </li>
                </ul>
              </article>
            </div>
          </section>

          <div v-if="docsPage.showTroubleshootingGrid" class="mt-10 grid gap-6 lg:grid-cols-2">
            <section class="rounded-2xl border border-orange-100 bg-[#fffaf5] p-6">
              <div class="flex items-center gap-3">
                <Icon name="questionCircle" size="lg" class="text-[#d87757]" />
                <h2 class="text-xl font-semibold text-slate-900">状态码排错</h2>
              </div>
              <div class="mt-5 space-y-3">
                <div v-for="item in docsErrorCodes" :key="item.code" class="rounded-xl bg-white p-4 ring-1 ring-orange-100">
                  <div class="flex items-start gap-3">
                    <span class="rounded-lg bg-orange-50 px-2.5 py-1 font-mono text-sm font-semibold text-[#d87757]">{{ item.code }}</span>
                    <div>
                      <p class="text-sm font-semibold text-slate-900">{{ item.title }}</p>
                      <p class="mt-1 text-sm leading-6 text-slate-600">{{ item.fix }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </section>

            <section class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
              <div class="flex items-center gap-3">
                <Icon name="badge" size="lg" class="text-[#d87757]" />
                <h2 class="text-xl font-semibold text-slate-900">上线前检查</h2>
              </div>
              <div class="mt-5 space-y-3">
                <label v-for="item in docsLaunchChecklist" :key="item" class="flex gap-3 rounded-xl bg-[#fffaf5] p-4 text-sm leading-6 text-slate-700">
                  <span class="mt-0.5 flex h-5 w-5 shrink-0 items-center justify-center rounded border border-[#d87757]/40 bg-white">
                    <Icon name="check" size="xs" class="text-[#d87757]" />
                  </span>
                  <span>{{ item }}</span>
                </label>
              </div>
            </section>
          </div>
        </div>
      </section>

      <section v-else-if="pageKind === 'pricing'" class="mx-auto max-w-7xl px-4 py-20 sm:px-6 lg:px-8">
          <SectionHeading
            eyebrow="定价"
            title="按使用额度灵活充值"
            description="先以余额和兑换码为核心，不单独暴露订阅页；后续可接入 sub2api 的支付和订单配置。"
          />
        <div class="mt-10 grid gap-4 lg:grid-cols-3">
          <article
            v-for="plan in plans"
            :key="plan.name"
            class="rounded-2xl border bg-white p-6 shadow-xl shadow-orange-950/[0.05]"
            :class="plan.featured ? 'border-[#d87757]/40 ring-2 ring-[#d87757]/10' : 'border-orange-100'"
          >
            <div class="flex items-center justify-between">
              <h2 class="text-xl font-semibold text-slate-900">{{ plan.name }}</h2>
              <span v-if="plan.featured" class="rounded-full bg-[#d87757] px-2 py-1 text-xs font-semibold text-white">推荐</span>
            </div>
            <p class="mt-3 text-sm leading-6 text-slate-500">{{ plan.description }}</p>
            <p class="mt-6 text-3xl font-semibold text-slate-900">{{ plan.price }}</p>
            <ul class="mt-6 space-y-3 text-sm text-slate-600">
              <li v-for="item in plan.items" :key="item" class="flex items-start gap-2">
                <Icon name="check" size="sm" class="mt-0.5 shrink-0 text-emerald-400" />
                <span>{{ item }}</span>
              </li>
            </ul>
            <router-link
              :to="isAuthenticated ? '/redeem' : '/login'"
              class="mt-8 inline-flex w-full items-center justify-center rounded-xl bg-gradient-to-r from-[#d87757] to-[#c55d3d] px-4 py-2.5 text-sm font-semibold text-white transition hover:brightness-105"
            >
              立即开始
            </router-link>
          </article>
        </div>
      </section>

      <section v-else-if="pageKind === 'models'" class="mx-auto max-w-7xl px-4 py-20 sm:px-6 lg:px-8">
        <SectionHeading
          eyebrow="模型"
          title="统一查看可用模型与能力"
          description="模型列表展示层可继续接入后台渠道配置，让公开页和实际可用通道保持一致。"
        />
        <div class="mt-10 rounded-2xl border border-[#d87757]/20 bg-[#fff7ef] p-4 shadow-lg shadow-orange-950/[0.04]">
          <div class="grid gap-3 sm:grid-cols-3">
            <div v-for="stat in modelStats" :key="stat.label" class="rounded-xl bg-white p-5 text-center ring-1 ring-orange-100">
              <Icon :name="stat.icon" size="lg" class="mx-auto text-[#d87757]" />
              <p class="mt-3 text-xl font-bold text-[#d87757]">{{ stat.value }}</p>
              <p class="mt-1 text-sm text-slate-500">{{ stat.label }}</p>
            </div>
          </div>
        </div>
        <div class="mt-8 grid gap-4 md:grid-cols-2 xl:grid-cols-4">
          <article v-for="model in models" :key="model.name" class="rounded-2xl border border-orange-100 bg-white p-5 shadow-lg shadow-orange-950/[0.04]">
            <div class="flex items-start justify-between gap-3">
              <h2 class="font-semibold text-slate-900">{{ model.name }}</h2>
              <span class="rounded-full bg-emerald-50 px-2 py-1 text-xs font-semibold text-emerald-700">{{ model.status }}</span>
            </div>
            <p class="mt-3 text-sm leading-6 text-slate-500">{{ model.scene }}</p>
            <p class="mt-4 rounded-xl bg-orange-50 px-3 py-2 text-sm font-medium text-[#d87757]">{{ model.capability }}</p>
            <router-link :to="model.docPath" class="mt-4 inline-flex text-sm font-semibold text-[#d87757]">
              查看配置方式
            </router-link>
          </article>
        </div>
        <div class="mt-8 flex flex-wrap justify-center gap-3">
          <a :href="externalLinks.openaiPricing" target="_blank" rel="noopener noreferrer" class="inline-flex h-11 items-center gap-2 rounded-xl border border-orange-100 bg-white px-5 text-sm font-semibold text-slate-700 hover:text-[#d87757]">
            官方模型定价
            <Icon name="externalLink" size="sm" />
          </a>
          <router-link :to="isAuthenticated ? '/keys' : '/login'" class="inline-flex h-11 items-center gap-2 rounded-xl bg-[#0b1020] px-5 text-sm font-semibold text-white">
            创建 API Key
            <Icon name="arrowRight" size="sm" />
          </router-link>
        </div>
      </section>

      <section v-else-if="pageKind === 'faq'" class="mx-auto max-w-[1400px] px-4 py-10 sm:px-6 lg:px-8">
        <SectionHeading
          eyebrow="FAQ"
          title="常见问题"
          description="把用户最关心的接入、计费、日志和安全问题提前讲清楚。"
        />
        <div class="mt-8 flex flex-wrap justify-center gap-3">
          <span v-for="stat in faqStats" :key="stat.label" class="rounded-full bg-gradient-to-r from-[#d87757] to-[#c55d3d] px-4 py-2 text-sm font-semibold text-white">
            {{ stat.label }}：{{ stat.value }}
          </span>
        </div>
        <div class="mt-10 grid gap-4 lg:grid-cols-2 xl:grid-cols-3">
          <article v-for="item in faqs" :key="item.q" class="rounded-2xl border border-orange-100 bg-white p-5 shadow-lg shadow-orange-950/[0.04]">
            <h2 class="text-base font-semibold leading-6 text-[#d87757]">{{ item.q }}</h2>
            <p class="mt-3 text-sm leading-6 text-slate-600">{{ item.a }}</p>
          </article>
        </div>
      </section>

      <section v-else-if="pageKind === 'status'" class="mx-auto max-w-7xl px-4 py-20 sm:px-6 lg:px-8">
        <SectionHeading
          eyebrow="Status"
          title="服务状态"
          description="公开状态页用于承接导航、页脚和用户反馈入口；实际可用性以后会接入后台渠道监控数据。"
        />
        <div class="mt-10 grid gap-4 md:grid-cols-3">
          <article v-for="item in statusCards" :key="item.title" class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
            <div class="flex items-center justify-between gap-3">
              <h2 class="text-lg font-semibold text-slate-900">{{ item.title }}</h2>
              <span :class="['rounded-full px-2.5 py-1 text-xs font-semibold', item.tone]">{{ item.state }}</span>
            </div>
            <p class="mt-3 text-sm leading-6 text-slate-600">{{ item.description }}</p>
          </article>
        </div>
        <section class="mt-8 rounded-2xl border border-orange-100 bg-[#fffaf5] p-6">
          <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
            <div>
              <p class="text-sm font-semibold text-[#d87757]">需要排查？</p>
              <h2 class="mt-1 text-xl font-semibold text-slate-900">先看渠道状态，再提交问题</h2>
              <p class="mt-2 text-sm leading-6 text-slate-600">登录后可以进入用户控制台查看当前可见通道；管理员可在原生后台查看账号池和上游详情。</p>
            </div>
            <router-link :to="isAuthenticated ? '/monitor' : '/login'" class="inline-flex h-11 items-center justify-center rounded-xl bg-[#0b1020] px-5 text-sm font-semibold text-white">
              查看渠道状态
            </router-link>
          </div>
        </section>
      </section>

      <section v-else-if="pageKind === 'contact'" class="mx-auto max-w-7xl px-4 py-20 sm:px-6 lg:px-8">
        <SectionHeading
          eyebrow="Contact"
          title="联系我们"
          description="把客服、文档、问题反馈和控制台入口集中在一起，用户找得到下一步。"
        />
        <div class="mt-10 grid gap-4 md:grid-cols-2 xl:grid-cols-4">
          <article v-for="item in contactCards" :key="item.title" class="rounded-2xl border border-orange-100 bg-white p-6 shadow-lg shadow-orange-950/[0.04]">
            <Icon :name="item.icon" size="lg" class="text-[#d87757]" />
            <h2 class="mt-4 text-lg font-semibold text-slate-900">{{ item.title }}</h2>
            <p class="mt-2 text-sm leading-6 text-slate-600">{{ item.description }}</p>
            <router-link v-if="item.to" :to="item.to" class="mt-5 inline-flex text-sm font-semibold text-[#d87757]">
              {{ item.action }}
            </router-link>
            <a v-else :href="item.href" target="_blank" rel="noopener noreferrer" class="mt-5 inline-flex text-sm font-semibold text-[#d87757]">
              {{ item.action }}
            </a>
          </article>
        </div>
      </section>

      <section v-else class="mx-auto max-w-3xl px-4 py-20 sm:px-6 lg:px-8">
        <p class="text-sm font-semibold text-[#d87757]">{{ policyPage.eyebrow }}</p>
        <h1 class="mt-3 text-3xl font-semibold tracking-normal text-slate-900">{{ policyPage.title }}</h1>
        <div class="mt-8 space-y-5 text-sm leading-7 text-slate-600">
          <p v-for="paragraph in policyPage.paragraphs" :key="paragraph">{{ paragraph }}</p>
        </div>
      </section>
    </main>

    <footer class="border-t border-orange-100 bg-white">
      <div class="mx-auto grid max-w-7xl gap-10 px-4 py-12 sm:px-6 md:grid-cols-[1.4fr_1fr_1fr_1fr] lg:px-8">
        <div>
          <div class="flex items-center gap-3">
            <img v-if="siteLogo" :src="siteLogo" :alt="siteName" class="h-10 w-10 rounded-xl object-contain" />
            <span v-else class="inline-flex h-10 w-10 items-center justify-center rounded-xl bg-gradient-to-br from-[#d87757] to-[#c55d3d] text-sm font-bold text-white">CZ</span>
            <span class="text-lg font-semibold text-slate-900">{{ siteName }}</span>
          </div>
          <p class="mt-4 max-w-md text-sm leading-6 text-slate-500">
            面向开发者打造的 AI API 聚合网关，让模型接入、额度管理和调用审计更简单、更稳定。
          </p>
        </div>
        <div>
          <h3 class="text-sm font-semibold text-slate-900">产品</h3>
          <ul class="mt-4 space-y-3 text-sm text-slate-500">
            <li><router-link to="/pricing" class="hover:text-[#d87757]">定价方案</router-link></li>
            <li><router-link to="/features" class="hover:text-[#d87757]">功能介绍</router-link></li>
            <li><router-link to="/models" class="hover:text-[#d87757]">模型列表</router-link></li>
            <li><router-link to="/status" class="hover:text-[#d87757]">服务状态</router-link></li>
          </ul>
        </div>
        <div>
          <h3 class="text-sm font-semibold text-slate-900">资源</h3>
          <ul class="mt-4 space-y-3 text-sm text-slate-500">
            <li><router-link to="/docs" class="hover:text-[#d87757]">使用文档</router-link></li>
            <li><a :href="externalLinks.docs" target="_blank" rel="noopener noreferrer" class="hover:text-[#d87757]">文档站</a></li>
            <li><router-link to="/console" class="hover:text-[#d87757]">控制台说明</router-link></li>
          </ul>
        </div>
        <div>
          <h3 class="text-sm font-semibold text-slate-900">支持</h3>
          <ul class="mt-4 space-y-3 text-sm text-slate-500">
            <li><router-link to="/faq" class="hover:text-[#d87757]">常见问题</router-link></li>
            <li><router-link to="/contact" class="hover:text-[#d87757]">联系我们</router-link></li>
            <li><a href="https://github.com/Wei-Shaw/sub2api" target="_blank" rel="noopener noreferrer" class="hover:text-[#d87757]">GitHub</a></li>
          </ul>
        </div>
      </div>
      <div class="mx-auto flex max-w-7xl flex-col gap-4 border-t border-orange-100 px-4 py-6 text-sm text-slate-500 sm:px-6 md:flex-row md:items-center md:justify-between lg:px-8">
        <p>© {{ currentYear }} {{ siteName }}. All rights reserved.</p>
        <div class="flex flex-wrap gap-4">
          <router-link to="/privacy" class="hover:text-[#d87757]">隐私政策</router-link>
          <router-link to="/terms" class="hover:text-[#d87757]">服务条款</router-link>
          <router-link to="/cookies" class="hover:text-[#d87757]">Cookie 政策</router-link>
          <router-link to="/status" class="inline-flex items-center gap-1 text-emerald-600 hover:text-[#d87757]"><span>●</span> 服务正常</router-link>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { computed, defineComponent, h, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRoute } from 'vue-router'
import LocaleSwitcher from '@/components/common/LocaleSwitcher.vue'
import Icon from '@/components/icons/Icon.vue'
import { useAppStore, useAuthStore } from '@/stores'

type IconName = InstanceType<typeof Icon>['$props']['name']

const route = useRoute()
const appStore = useAppStore()
const authStore = useAuthStore()

const isMenuOpen = ref(false)
const isDark = ref(document.documentElement.classList.contains('dark'))
const snowEnabled = ref(true)

const siteName = computed(() => appStore.cachedPublicSettings?.site_name || appStore.siteName || 'Sub2API')
const siteLogo = computed(() => appStore.cachedPublicSettings?.site_logo || appStore.siteLogo || '')
const siteSubtitle = computed(() => {
  const subtitle = appStore.cachedPublicSettings?.site_subtitle || ''
  if (!subtitle || subtitle === 'Subscription to API Conversion Platform') {
    return '面向 Codex、Claude Code 与 Gemini CLI 的稳定 AI 编程中转服务'
  }
  return subtitle
})
const homeContent = computed(() => appStore.cachedPublicSettings?.home_content || '')
const isHomeContentUrl = computed(() => {
  const content = homeContent.value.trim()
  return content.startsWith('http://') || content.startsWith('https://')
})
const shouldRenderCustomHome = computed(() => pageKind.value === 'home' && Boolean(homeContent.value.trim()))

const isAuthenticated = computed(() => authStore.isAuthenticated)
const dashboardPath = computed(() => authStore.isAdmin ? '/admin/dashboard' : '/dashboard')
const currentYear = computed(() => new Date().getFullYear())
const normalizedPublicPath = computed(() => {
  const path = route.path
  if (['/home', '/en'].includes(path)) return '/'
  if (path === '/en/features') return '/features'
  if (['/en/pricing'].includes(path)) return '/pricing'
  if (['/en/console', '/dashboard-preview'].includes(path)) return '/console'
  if (
    [
      '/en/docs',
      '/tutorial',
      '/guide',
      '/getting-started',
      '/docs/getting-started',
      '/docs/sdk',
      '/docs/advanced',
      '/docs/best-practices',
      '/docs/team',
      '/en/docs/getting-started',
      '/en/docs/sdk',
      '/en/docs/advanced',
      '/en/docs/best-practices',
      '/en/docs/team',
    ].includes(path)
  ) return '/docs'
  if (['/en/models'].includes(path)) return '/models'
  if (['/en/faq', '/support', '/help'].includes(path)) return '/faq'
  if (path === '/en/privacy') return '/privacy'
  if (path === '/en/terms') return '/terms'
  if (path === '/en/cookies') return '/cookies'
  return path
})
const activePath = computed(() => normalizedPublicPath.value)

const pageKind = computed(() => {
  const path = normalizedPublicPath.value
  if (path === '/features') return 'features'
  if (path === '/pricing') return 'pricing'
  if (path === '/console') return 'console'
  if (path === '/docs') return 'docs'
  if (path === '/models') return 'models'
  if (path === '/faq') return 'faq'
  if (path === '/status') return 'status'
  if (path === '/contact') return 'contact'
  if (path === '/privacy') return 'privacy'
  if (path === '/terms') return 'terms'
  if (path === '/cookies') return 'cookies'
  return 'home'
})

const docsPageSlug = computed(() => {
  const path = route.path.replace(/^\/en/, '')
  if (path === '/docs/sdk') return 'sdk'
  if (path === '/docs/advanced') return 'advanced'
  if (path === '/docs/best-practices') return 'best-practices'
  if (path === '/docs/team') return 'team'
  return 'getting-started'
})

const docsPage = computed(() => {
  switch (docsPageSlug.value) {
    case 'sdk':
      return {
        title: 'SDK 与客户端配置',
        description: '集中说明 Codex CLI、VS Code 插件和 OpenAI SDK 的配置方式，用户能直接复制关键字段。',
        sectionIds: ['codex-cli', 'vscode', 'sdk-openai'],
        quickCards: false,
        backToDocs: true,
        showConfigRows: true,
        showClientMatrix: true,
        showTroubleshootingGrid: false,
      }
    case 'advanced':
      return {
        title: '高级配置',
        description: '覆盖模型选择、额度账单、缓存、限流和多通道策略，面向已经跑通基础配置的用户。',
        sectionIds: ['models', 'billing', 'advanced-routing'],
        quickCards: false,
        backToDocs: true,
        showConfigRows: false,
        showClientMatrix: false,
        showTroubleshootingGrid: false,
      }
    case 'best-practices':
      return {
        title: '最佳实践',
        description: '从 Key 隔离、预算控制、排错路径到上线检查，降低团队使用 AI 编程中转的风险。',
        sectionIds: ['troubleshooting', 'best-practice-keys', 'best-practice-launch'],
        quickCards: false,
        backToDocs: true,
        showConfigRows: false,
        showClientMatrix: false,
        showTroubleshootingGrid: true,
      }
    case 'team':
      return {
        title: '团队协作',
        description: '适合负责人统一充值、分配成员 Key、查看调用记录和控制整体预算。',
        sectionIds: ['team', 'team-budget', 'team-audit'],
        quickCards: false,
        backToDocs: true,
        showConfigRows: false,
        showClientMatrix: false,
        showTroubleshootingGrid: false,
      }
    default:
      return {
        title: '从购买到客户端配置',
        description: '把用户最容易卡住的步骤写成可复制、可排错、能直接落地的配置文档。',
        sectionIds: ['quick-start', 'auto-script', 'codex-cli', 'vscode', 'models', 'troubleshooting', 'billing', 'team'],
        quickCards: true,
        backToDocs: false,
        showConfigRows: true,
        showClientMatrix: true,
        showTroubleshootingGrid: true,
      }
  }
})

const visibleDocsSections = computed(() => {
  const sectionIds = new Set(docsPage.value.sectionIds)
  return docsSections.filter((section) => sectionIds.has(section.id))
})

const heroChips = ['强大功能，助力开发', '体验 AI 编程的革新力量', '控制台逐笔可查', '支持 Codex / Claude / Gemini']
const demoTags = ['10 分钟快速上手', '真实调用日志演示', 'Key / 余额 / 日志闭环', '无独立订阅页，账户余额为核心']

const externalLinks = {
  docs: 'https://docs.codexzh.com/',
  claudeRelay: 'https://ccode.diy/',
  openaiPricing: 'https://openai.com/api/pricing/',
  codexZh: 'https://codexzh.com/',
}

const moreRelayLinks: Array<{ label: string; description: string; href: string; icon: IconName }> = [
  { label: 'Claude Code 中转', description: '跳转到 Claude Code 兼容中转入口。', href: externalLinks.claudeRelay, icon: 'terminal' },
  { label: 'CodexZH 原站', description: '打开参考站点，便于对照文案和路由。', href: externalLinks.codexZh, icon: 'externalLink' },
  { label: '官方模型定价', description: '核对上游模型价格和计费单位。', href: externalLinks.openaiPricing, icon: 'calculator' },
]

const featureCards: Array<{ title: string; description: string; icon: IconName }> = [
  { title: 'Codex 稳定中转', description: '面向 Codex CLI 和 VS Code 插件优化，减少配置成本和连接波动。', icon: 'terminal' },
  { title: '透明额度计费', description: '按官方 Token 价格折算，缓存、输入、输出和费用都能在后台核对。', icon: 'calculator' },
  { title: '多账号调度', description: '账号池、速率限制、粘性会话和限流保护协同工作，保障高峰期可用性。', icon: 'server' },
  { title: '团队控制台', description: '统一管理成员、套餐、API Key、调用日志和充值订单，适合团队采购。', icon: 'users' },
]

const featureFlowBlocks: Array<{ title: string; description: string; action: string; to: string; icon: IconName }> = [
  { title: '公开站到控制台', description: '首页、功能、定价、模型、FAQ 都能自然引导到登录和用户后台，普通用户进入新版控制台，管理员进入原生后台。', action: '查看控制台说明', to: '/console', icon: 'grid' },
  { title: '文档到真实子页', description: 'CodexZH sitemap 中的 getting-started、sdk、advanced、best-practices、team 都会被前端路由接住。', action: '打开使用文档', to: '/docs/getting-started', icon: 'book' },
  { title: '模型到配置方式', description: '模型卡片不再只是展示内容，可以继续跳到对应配置段落，让用户知道下一步怎么接入。', action: '查看模型列表', to: '/models', icon: 'cpu' },
]

const snowflakes = Array.from({ length: 44 }, (_, index) => ({
  id: index,
  style: {
    left: `${(index * 37) % 100}%`,
    animationDuration: `${14 + (index % 8) * 2}s`,
    animationDelay: `-${(index * 5) % 18}s`,
    fontSize: `${12 + (index % 5) * 5}px`,
    opacity: `${0.34 + (index % 6) * 0.09}`,
    '--snow-drift': `${(index % 2 === 0 ? 1 : -1) * (24 + (index % 7) * 10)}px`,
  } as Record<string, string>,
}))

const consoleNavItems: Array<{ label: string; icon: IconName; active?: boolean }> = [
  { label: '总览', icon: 'grid', active: true },
  { label: 'API Keys', icon: 'key' },
  { label: '模型与倍率', icon: 'cpu' },
  { label: '余额充值', icon: 'creditCard' },
  { label: '调用日志', icon: 'chart' },
  { label: '通道账号', icon: 'server' },
]

const consoleMetrics = [
  { label: '账户余额', value: '$359.86', tone: 'green' },
  { label: '今日请求', value: '1,248', tone: 'slate' },
  { label: 'Token 用量', value: '28.6M', tone: 'slate' },
  { label: '今日消费', value: '$15.62', tone: 'orange' },
]

const channelHealth = [
  { name: 'OpenAI Codex', latency: '0.8s', status: '稳定', health: '92%', barClass: 'bg-emerald-400' },
  { name: 'Claude Code', latency: '1.1s', status: '拥挤', health: '74%', barClass: 'bg-orange-300' },
  { name: 'Gemini CLI', latency: '0.6s', status: '稳定', health: '88%', barClass: 'bg-sky-400' },
  { name: '备用官方通道', latency: '1.7s', status: '限流保护', health: '42%', barClass: 'bg-rose-400' },
]

const keyLimits = [
  { label: 'RPM', value: '120' },
  { label: 'TPM', value: '2.5M' },
  { label: '周限额', value: '$500' },
]

const consoleOrders = [
  { id: 'ORD-2048', amount: '$99.00', status: '已完成' },
  { id: 'ADD-1842', amount: '$19.00', status: '已入账' },
  { id: 'INV-0821', amount: '发票', status: '处理中' },
]

const logRows = [
  { time: '00:11:56', model: 'gpt-5.5-codex', user: 'team-main', tokens: '48.9K', type: 'stream', cost: '$0.1969' },
  { time: '00:11:53', model: 'claude-sonnet', user: 'sk-prod-api', tokens: '141K', type: 'sync', cost: '$0.0465' },
  { time: '00:10:54', model: 'gemini-pro', user: 'dev-tools', tokens: '130K', type: 'stream', cost: '$0.0636' },
  { time: '00:09:31', model: 'openai-compatible', user: 'webhook-job', tokens: '12.4K', type: 'cached', cost: '$0.0082' },
]

const consolePageSections: Array<{ title: string; summary: string; description: string; icon: IconName }> = [
  { title: '用户总览', summary: '余额、额度、请求状态', description: '用户进入后台后第一眼看到余额、今日消费、请求量和最近使用情况，减少售后反复询问。', icon: 'grid' },
  { title: 'API Key 管理', summary: '生成、复制、轮换 Key', description: '支持自定义 Key 名称、分组限额、RPM/TPM 限制和一键复制，方便多项目隔离使用。', icon: 'key' },
  { title: '模型与倍率', summary: '模型列表和价格说明', description: '把 Codex、Claude、Gemini 等模型的可用状态、适用场景和计费规则展示清楚。', icon: 'cpu' },
  { title: '余额与订单', summary: '充值、兑换、流水', description: '用户可查看充值结果、余额流水和兑换记录，管理员可在后台追踪异常订单。', icon: 'creditCard' },
  { title: '调用日志', summary: 'Tokens、缓存、费用', description: '每次请求记录模型、Key、输入输出 Tokens、缓存命中、费用和错误信息，做到逐笔可查。', icon: 'chart' },
  { title: '通道健康', summary: '账号池和限流保护', description: '管理员可查看上游账号状态、延迟、限流、失败率和调度情况，及时排查不可用通道。', icon: 'server' },
]

const userConsoleFlows = [
  { title: '余额一眼可见', description: '用户无需找客服确认剩余额度，控制台展示当前余额、今日消费、余额流水和低余额提醒。' },
  { title: 'Key 按项目隔离', description: '每个项目单独生成 Key，支持备注、轮换和停用，泄露后可以单独回收。' },
  { title: '配置文件可复制', description: '控制台直接生成 CLI、插件和 OpenAI SDK 示例，减少手写 base URL 和模型名的错误。' },
  { title: '调用记录可核验', description: '每条记录展示模型、Tokens、缓存、费用、错误状态和请求时间，用户能自己核对账单。' },
]

const adminConsoleFlows = [
  { title: '账号池调度', description: '管理员维护上游账号、模型白名单、映射规则、代理线路和健康检查。' },
  { title: '充值和兑换', description: '配置充值包、兑换码、订单状态和支付渠道，后续可接发票流程。' },
  { title: '风控和限流', description: '按用户、Key、分组和模型限制 RPM/TPM/预算，异常请求可被暂停或降级。' },
  { title: '运营看板', description: '汇总请求量、失败率、通道成本、用户消费、余额告警和近实时错误分布。' },
]

const consoleLifecycle = [
  { badge: '01', title: '充值或兑换', description: '用户完成充值或兑换激活码，订单支付成功后额度自动入账。' },
  { badge: '02', title: '生成 Key', description: '控制台创建项目 Key，并给出 CLI、插件、SDK 三种配置方式。' },
  { badge: '03', title: '请求调度', description: '网关根据模型、账号状态、限流和粘性会话选择上游通道。' },
  { badge: '04', title: '记录账单', description: '调用完成后写入 Tokens、缓存、费用和错误信息，供用户与管理员核验。' },
]

const consoleConfigChecklist = [
  { module: '站点设置', config: '站点名称、Logo、公告、客服入口', description: '公开页和控制台共用品牌信息，后续可以从后台动态读取。', status: '已规划' },
  { module: '充值配置', config: '金额、赠送、兑换码、入账规则', description: '支持体验额度、团队充值和一次性加油包，订单成功后自动写入余额。', status: '待接支付' },
  { module: '模型映射', config: '公开模型名、上游模型名、倍率', description: '让客户端只看到稳定别名，后台可以按通道健康切换真实上游。', status: '核心模块' },
  { module: '账号通道', config: '账号池、代理、限流、健康检查', description: '按模型和账号状态调度，失败时自动降级或切换备用通道。', status: '核心模块' },
  { module: '日志审计', config: 'Tokens、费用、错误、请求来源', description: '用户用于查账，管理员用于排障、风控和成本核算。', status: '必做' },
]

const consoleRiskControls: Array<{ title: string; description: string; icon: IconName }> = [
  { title: 'Key 级别限额', description: '每个 API Key 可以单独设置 RPM、TPM、日预算和模型白名单，避免单项目异常消耗全部余额。', icon: 'key' },
  { title: '异常调用拦截', description: '按失败率、超大上下文、重复请求和异常地域做告警，必要时自动暂停 Key 或切换只读状态。', icon: 'shield' },
  { title: '管理员操作审计', description: '套餐调整、余额修正、通道切换和账号禁用都记录操作者、时间和原因，方便后续追溯。', icon: 'document' },
]

const docsQuickCards: Array<{ title: string; description: string; icon: IconName }> = [
  { title: '一键配置优先', description: '能用脚本就先用脚本，减少手动配置文件路径、引号和环境变量错误。', icon: 'bolt' },
  { title: '手动配置可核对', description: '所有关键字段都会列出含义，方便用户在不同客户端里迁移配置。', icon: 'clipboard' },
  { title: '排错路径明确', description: '按 401、503、流式中断、上下文超长、编码问题分场景处理。', icon: 'questionCircle' },
]

const docsSections: Array<{ id: string; route: string; title: string; badge: string; description: string; steps: string[]; notes?: string[]; code?: string; icon: IconName }> = [
  {
    id: 'quick-start',
    route: '/docs/getting-started',
    title: '快速开始',
    badge: 'Step 01',
    description: '适合第一次使用的用户：先登录控制台，再充值或兑换额度，最后生成自己的 API Key。',
    icon: 'sparkles',
    steps: ['使用邮箱登录平台控制台。', '在兑换页使用激活码，或通过充值入口增加余额。', '进入 API Keys 页面，新建一个用于 Codex CLI 的 Key。', '复制控制台生成的一键配置命令或手动配置文件。'],
    notes: ['首次配置完成后，建议先新建一个空目录执行简单问题，确认链路正常后再进入正式项目。'],
  },
  {
    id: 'auto-script',
    route: '/docs/getting-started#auto-script',
    title: '一键脚本配置',
    badge: 'Recommended',
    description: '控制台可以按系统生成脚本，把 API Key、Base URL 和模型名写入默认配置位置。',
    icon: 'download',
    steps: ['在 API Key 详情页点击“下载配置脚本”。', '选择 macOS、Windows PowerShell 或 Linux。', '运行脚本后重新打开终端。', '执行测试命令确认返回正常。'],
    code: `# 示例：控制台生成的脚本会替换真实地址和 Key
chmod +x setup-codex.sh
./setup-codex.sh
codex "hello"`,
    notes: ['脚本内容应只写入本机配置，不应上传到项目仓库。', '如果系统拦截脚本执行，可切换到手动配置。'],
  },
  {
    id: 'codex-cli',
    route: '/docs/sdk#codex-cli',
    title: 'Codex CLI 配置',
    badge: 'Step 02',
    description: '把平台 API Key 写入 Codex CLI 配置，让 CLI 请求走中转站兼容接口。',
    icon: 'terminal',
    steps: ['安装 OpenAI Codex CLI。', '在用户目录创建或更新 Codex 配置文件。', '把 base_url 改成平台提供的 OpenAI 兼容地址。', '把 API Key 填入环境变量或配置文件。'],
    code: `# 示例：具体地址以控制台为准
export OPENAI_API_KEY="sk-live-xxxx"
export OPENAI_BASE_URL="https://api.example.com/v1"
codex "帮我检查这个项目的路由配置"`,
    notes: ['如果客户端不读取 OPENAI_BASE_URL，请改用该客户端支持的配置文件字段。', '模型名以控制台展示为准，不要凭印象手写。'],
  },
  {
    id: 'vscode',
    route: '/docs/sdk#vscode',
    title: 'VS Code 插件配置',
    badge: 'Step 03',
    description: '适合使用官方插件或兼容插件的用户，把模型、Key 和接口地址填入插件设置。',
    icon: 'document',
    steps: ['安装支持 OpenAI 兼容接口的 Codex / AI 插件。', '在插件设置中填写 API Base URL。', '选择控制台展示的模型名称。', '保存后新建会话测试是否能正常返回。'],
    code: `{
  "openai.apiBase": "https://api.example.com/v1",
  "openai.apiKey": "sk-live-xxxx",
  "openai.model": "gpt-5.5-codex"
}`,
    notes: ['不同插件字段名可能不同，核心是 base URL、API Key、model 三项。'],
  },
  {
    id: 'sdk-openai',
    route: '/docs/sdk#sdk-openai',
    title: 'OpenAI SDK 接入',
    badge: 'SDK',
    description: '自建应用可以直接使用 OpenAI 兼容 SDK，把 baseURL 指向平台接口即可。',
    icon: 'terminal',
    steps: ['在控制台创建专用 API Key。', '把 SDK 的 baseURL 设置为平台 /v1 地址。', '模型名使用控制台模型页展示的别名。', '业务日志保留 request id，方便在使用记录中反查。'],
    code: `import OpenAI from "openai"

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: "https://api.example.com/v1"
})

const result = await client.chat.completions.create({
  model: "gpt-5.5-codex",
  messages: [{ role: "user", content: "检查这个路由配置" }]
})`,
    notes: ['生产环境不要把 API Key 写死在前端代码里。', '遇到 404 model_not_found，先回到模型页复制模型名。'],
  },
  {
    id: 'models',
    route: '/docs/advanced#models',
    title: '模型选择建议',
    badge: 'Models',
    description: '不同模型适合不同任务，公开模型页和控制台模型列表应保持一致。',
    icon: 'cpu',
    steps: ['普通代码问答优先选择默认 Codex 模型。', '大型重构、疑难排障选择 high 模式。', '长文档理解可使用 Claude 兼容通道。', '多模态或通用任务可使用 Gemini 兼容通道。'],
    notes: ['不要在不同平台账号之间混用批量模型映射，避免 OpenAI / Gemini / Claude 策略互相覆盖。'],
  },
  {
    id: 'troubleshooting',
    route: '/docs/best-practices#troubleshooting',
    title: '常见报错排查',
    badge: 'Help',
    description: '把最常见的 401、503、流式中断、上下文超长等问题前置，减少用户卡在配置阶段。',
    icon: 'questionCircle',
    steps: ['401 通常是 Key 或 Base URL 填错，先重新复制控制台配置。', '503 通常和套餐状态、上游通道、模型映射或网络有关。', 'stream disconnected 可尝试新建会话，或减少上下文后重试。', 'Windows 中文乱码建议使用 WSL 或开启 UTF-8 编码。'],
    notes: ['如果控制台用量记录没有新增，说明请求没有打到平台，优先检查客户端配置。', '如果有记录但上游失败，优先看模型名、账号状态和通道健康。'],
  },
  {
    id: 'billing',
    route: '/docs/advanced#billing',
    title: '额度与账单',
    badge: 'Billing',
    description: '说明余额、兑换码、加油包和调用明细之间的关系，帮助用户自己核算费用。',
    icon: 'calculator',
    steps: ['余额和可用额度在控制台总览展示。', '每次调用都会生成用量记录。', '缓存命中、输入、输出 Tokens 可分别查看。', '额度不足时可购买加油包或兑换额度。'],
    notes: ['账单页应展示原始 Tokens 和折算费用，避免只展示扣款结果。'],
  },
  {
    id: 'advanced-routing',
    route: '/docs/advanced#advanced-routing',
    title: '多通道与限流策略',
    badge: 'Routing',
    description: '把上游账号池、模型映射、失败降级和限流规则拆开配置，避免一个通道异常影响所有用户。',
    icon: 'server',
    steps: ['按模型能力建立不同分组，例如 Codex、Claude、Gemini。', '为每个分组配置账号池、代理线路和健康检查。', '对高消耗 Key 设置 RPM、TPM、日预算或周预算。', '当某个上游失败率升高时，优先降级到备用通道。'],
    notes: ['公开模型名应保持稳定，真实上游模型可以在后台切换。', '用户侧只展示必要状态，管理员后台保留完整账号和错误详情。'],
  },
  {
    id: 'team',
    route: '/docs/team',
    title: '团队成员使用',
    badge: 'Team',
    description: '适合公司负责人统一充值、给成员分配 Key，并查看每位成员的使用情况。',
    icon: 'users',
    steps: ['负责人在团队页添加成员邮箱。', '为成员分配额度或单独创建 Key。', '成员使用自己的 Key 调用。', '负责人查看成员消费、余额变化和调用排行。'],
    notes: ['成员 Key 应单独轮换，避免多人共享同一个 Key 导致无法追踪责任。'],
  },
  {
    id: 'best-practice-keys',
    route: '/docs/best-practices#best-practice-keys',
    title: 'Key 隔离实践',
    badge: 'Practice',
    description: '每个项目、成员和环境都应该使用独立 Key，避免泄露后无法定位和回收。',
    icon: 'key',
    steps: ['生产、测试、本地开发分别创建 Key。', '给每个 Key 设置名称、备注和预算上限。', '成员离职或项目结束后立即停用对应 Key。', '不要把 Key 写入仓库、截图、日志或公开文档。'],
    notes: ['控制台应优先提供复制和轮换入口，而不是让用户手动拼接配置。'],
  },
  {
    id: 'best-practice-launch',
    route: '/docs/best-practices#best-practice-launch',
    title: '上线前检查',
    badge: 'Checklist',
    description: '上线前确认充值、模型、Key、日志和告警都能闭环，减少正式使用时的售后压力。',
    icon: 'badge',
    steps: ['创建测试 Key 并完成一次真实调用。', '确认使用记录能看到模型、Tokens、费用和错误。', '确认余额不足、限流、模型不存在等错误提示明确。', '确认管理员能看到通道健康和账号池状态。'],
    notes: ['不要只测首页，登录后的 Key、用量、渠道状态也要逐页点过。'],
  },
  {
    id: 'team-budget',
    route: '/docs/team#team-budget',
    title: '团队预算分配',
    badge: 'Budget',
    description: '负责人统一充值后，可以按项目、成员或 Key 分配预算，避免单个任务消耗全部余额。',
    icon: 'calculator',
    steps: ['先为团队建立统一余额池。', '按成员或项目创建专用 Key。', '为每个 Key 设置周限额或日限额。', '定期查看调用排行，调整额度分配。'],
    notes: ['预算策略应优先保护生产任务，实验性任务使用更低限额。'],
  },
  {
    id: 'team-audit',
    route: '/docs/team#team-audit',
    title: '团队审计与追踪',
    badge: 'Audit',
    description: '团队使用时最重要的是可追踪：知道谁在什么时间用哪个模型、花了多少额度。',
    icon: 'document',
    steps: ['要求成员使用个人或项目 Key。', '调用记录保留模型、Tokens、费用和时间。', '异常消耗先按 Key 定位，再看成员和项目。', '管理员操作余额、套餐和通道时保留审计记录。'],
    notes: ['多人共用同一个 Key 会让账单解释和风险追踪变得困难。'],
  },
]

const docsConfigRows = [
  { key: 'OPENAI_API_KEY', example: 'sk-live-xxxx', description: '平台控制台生成的 API Key，用于鉴权和计费。' },
  { key: 'OPENAI_BASE_URL', example: 'https://api.example.com/v1', description: 'OpenAI 兼容接口地址，通常必须带 /v1。' },
  { key: 'model', example: 'gpt-5.5-codex', description: '控制台模型页展示的模型名，影响调度和计费。' },
  { key: 'timeout', example: '600', description: '复杂编码任务耗时较长，客户端超时时间不要设置太短。' },
  { key: 'stream', example: 'true', description: '建议开启流式响应，便于长任务持续输出进度。' },
]

const docsClientMatrix = [
  {
    name: 'Codex CLI',
    scene: '本地终端、仓库修改、代码审查',
    level: '重点支持',
    points: ['优先使用控制台生成的一键脚本。', '确认 OPENAI_BASE_URL 带 /v1。', '复杂任务建议调高 timeout 并开启 stream。'],
  },
  {
    name: 'VS Code / Cursor 类插件',
    scene: '编辑器内补全、问答和代理任务',
    level: '兼容',
    points: ['在插件设置中填入 Base URL、Key、模型名。', '如果插件没有 baseURL 字段，切换到 OpenAI Compatible Provider。', '保存后新建会话，不要复用旧会话缓存。'],
  },
  {
    name: 'Claude Code',
    scene: '长上下文理解、代码协作',
    level: '通道映射',
    points: ['控制台选择 Claude 兼容模型别名。', '按客户端要求配置代理地址或兼容接口。', '遇到模型不存在时先核对控制台模型列表。'],
  },
  {
    name: 'OpenAI SDK',
    scene: '自建应用、自动化脚本、内部工具',
    level: '标准接口',
    points: ['把 baseURL 指向平台 /v1。', '使用平台 Key 而不是上游官方 Key。', '把请求 ID 和错误信息写入业务日志，方便对账。'],
  },
]

const docsErrorCodes = [
  { code: '401', title: '鉴权失败', fix: '重新复制控制台 API Key，确认没有多余空格，并检查客户端是否读取了正确环境变量。' },
  { code: '402', title: '额度不足', fix: '进入控制台查看余额、套餐到期时间和加油包状态，续费后重新发起请求。' },
  { code: '404', title: '模型不存在', fix: '模型名必须以控制台模型页为准，尤其注意 high、mini、sonnet 等别名不要手写错。' },
  { code: '429', title: '触发限流', fix: '降低并发或调整 Key 的 RPM/TPM，团队场景建议按项目拆分多个 Key。' },
  { code: '503', title: '上游不可用', fix: '通常是通道拥挤、账号限流或网络异常，先查看控制台通道健康和最近错误。' },
]

const docsLaunchChecklist = [
  '公开导航已包含首页、教程、定价、控制台、模型、FAQ 和登录入口。',
  '控制台提供余额、Key、模型、订单、日志、通道健康和管理员运营视角。',
  '文档覆盖一键脚本、Codex CLI、VS Code 插件、模型选择、排错和团队使用。',
  '所有客户端示例中的 API Key、Base URL、模型名都标注以控制台为准。',
  '窄屏表格可横向滚动，长模型名和地址不会挤坏布局。',
]

const plans = [
  { name: '体验额度', price: '$19 起', description: '适合个人开发、测试 Codex CLI 和验证工作流。', featured: false, items: ['Codex / Claude / Gemini 基础通道', 'API Key 管理', '用量日志查询', '兑换码或余额入账'] },
  { name: '专业加油包', price: '$99 起', description: '适合日常高频使用和小团队协作。', featured: true, items: ['更高日额度与周限额', '真实调用明细', '余额不足提醒', '模型与倍率透明展示'] },
  { name: '团队额度', price: '联系销售', description: '适合公司统一采购、代理运营或私有化场景。', featured: false, items: ['多成员统一管理', '通道健康监控', '自定义品牌与配置', '专属售后和对账'] },
]

const models = [
  { name: 'gpt-5.5-codex', scene: '复杂编码、代理任务和大型仓库修改', capability: 'Codex CLI / VS Code 插件', status: '可用', docPath: '/docs#codex-cli' },
  { name: 'gpt-5-codex-high', scene: '高强度推理、代码审查和疑难排障', capability: '高推理 / 长上下文', status: '可用', docPath: '/docs#models' },
  { name: 'claude-sonnet', scene: '代码理解、长文档和多轮协作', capability: 'Claude Code 兼容', status: '可用', docPath: '/docs#models' },
  { name: 'gemini-pro', scene: '多模态、快速响应和通用开发任务', capability: 'Gemini CLI 兼容', status: '可用', docPath: '/docs#models' },
]

const modelStats: Array<{ label: string; value: string; icon: IconName }> = [
  { label: '无隐藏倍率，按规则展示', value: '透明', icon: 'badge' },
  { label: '缓存命中后输入成本更低', value: '1/10', icon: 'bolt' },
  { label: '使用记录逐笔核验', value: '可查', icon: 'document' },
]

const statusCards = [
  { title: '公开站', state: '正常', description: '首页、教程、定价、模型、FAQ 和登录入口均可访问。', tone: 'bg-emerald-50 text-emerald-700' },
  { title: '用户控制台', state: '正常', description: '普通用户登录后进入新版控制台，可管理 Key、余额、使用记录和资料。', tone: 'bg-emerald-50 text-emerald-700' },
  { title: '模型通道', state: '监控中', description: '通道可用性以后接入后台监控；当前用户可从渠道状态页查看公开状态。', tone: 'bg-orange-50 text-[#d87757]' },
]

const contactCards: Array<{ title: string; description: string; action: string; icon: IconName; to?: string; href?: string }> = [
  { title: '使用文档', description: '先查看 Codex CLI、VS Code 插件、模型选择和排错教程。', action: '打开教程', icon: 'book', to: '/docs' },
  { title: '常见问题', description: '额度、Key、模型、速度、状态码等问题先在 FAQ 里自助排查。', action: '查看 FAQ', icon: 'questionCircle', to: '/faq' },
  { title: '服务状态', description: '查看公开站、控制台和模型通道的整体状态。', action: '查看状态', icon: 'server', to: '/status' },
  { title: 'GitHub', description: '查看 Sub2API 项目、提交 issue 或跟进上游实现。', action: '打开 GitHub', icon: 'externalLink', href: 'https://github.com/Wei-Shaw/sub2api' },
]

const faqStats = [
  { label: '问题总数', value: '18+' },
  { label: '模型支持', value: 'Codex / Claude / Gemini' },
  { label: '控制台', value: '余额和明细可查' },
]

const faqs = [
  { q: '能用 Codex high 系列吗？', a: '支持 Codex CLI 和插件常见模型别名，包括 high、medium、minimal 等模式。实际可用模型以后会和后台通道配置同步。' },
  { q: '速度怎么样？', a: '目标是接入优化线路并通过多账号调度减少排队。复杂编码任务本身会读取大量上下文，速度会随任务复杂度变化。' },
  { q: '额度和费用怎么查？', a: '控制台提供余额、Token、输入缓存、输出和费用明细，每一次请求都能在使用记录里核对。' },
  { q: '支持哪些客户端？', a: '面向 Codex CLI、VS Code 官方插件、Claude Code、Gemini CLI 和 OpenAI 兼容客户端。' },
  { q: '是 API 中转还是账号登录？', a: '这是 API 中转方案，用户使用平台生成的 API Key 调用，后台通过账号池和上游通道完成转发。' },
  { q: '支持团队统一管理吗？', a: '支持团队成员、套餐、API Key、余额和用量集中管理，适合公司统一采购和负责人统一结算。' },
  { q: '购买后什么时候到账？', a: '充值或兑换成功后额度会进入账户余额，控制台会展示当前余额、最近消费和余额流水。' },
  { q: '额度用完怎么办？', a: '可以使用兑换码或余额充值能力，额度不足时在控制台提示，避免服务突然中断。' },
  { q: '401 Unauthorized 怎么办？', a: '通常是 Key 或客户端配置错误。控制台会提供配置文件、一键脚本和复制按钮，降低手动配置出错概率。' },
  { q: '503 Service Unavailable 怎么办？', a: '通常需要检查套餐状态、网络、上游通道和模型映射。控制台会展示通道健康和最近错误。' },
  { q: '支持发票吗？', a: '可以在订单和支付模块预留发票入口，后续根据业务资质决定线上开票或人工处理。' },
  { q: '可以保留自定义首页内容吗？', a: '可以。如果后台配置了自定义 Home Content，首页仍优先展示该内容，方便快速替换成营销页或公告页。' },
]

const policies = {
  privacy: {
    eyebrow: 'Legal',
    title: '隐私政策',
    paragraphs: ['我们仅在提供账号、计费、风控和服务通知所需范围内处理用户数据。', 'API 调用日志用于统计、排障和额度核算，敏感字段应在服务端按配置脱敏或避免落库。', '你可以在控制台管理账号信息、API Key 和相关配置。'],
  },
  terms: {
    eyebrow: 'Legal',
    title: '服务条款',
    paragraphs: ['使用本服务即表示你同意遵守适用法律法规和上游模型服务条款。', '你应妥善保管 API Key，并对通过 Key 发起的请求负责。', '平台可能根据套餐、额度、风控策略或上游状态限制部分调用。'],
  },
  cookies: {
    eyebrow: 'Legal',
    title: 'Cookie 政策',
    paragraphs: ['我们使用必要 Cookie 或本地存储保存登录状态、主题偏好和基础配置。', '如果接入统计、客服或第三方支付服务，可能会产生第三方 Cookie。', '你可以通过浏览器设置管理 Cookie，但部分登录和控制台能力可能受到影响。'],
  },
}

const policyPage = computed(() => policies[pageKind.value as keyof typeof policies] || policies.terms)

function navLinkClass(path: string) {
  return [
    'transition hover:text-[#d87757]',
    activePath.value === path ? 'text-[#d87757]' : 'text-slate-700',
  ]
}

function mobileNavLinkClass(path: string) {
  return [
    'rounded-lg px-3 py-2 text-sm font-medium',
    activePath.value === path ? 'bg-orange-50 text-[#d87757]' : 'text-slate-700',
  ]
}

function toggleTheme() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}

function initTheme() {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme === 'light') {
    isDark.value = false
    document.documentElement.classList.remove('dark')
    return
  }
  isDark.value = true
  document.documentElement.classList.add('dark')
}

function scrollToId(id: string) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function closeMenuOnDesktop() {
  if (window.innerWidth >= 1024) {
    isMenuOpen.value = false
  }
}

watch(() => route.path, () => {
  isMenuOpen.value = false
})

onMounted(() => {
  initTheme()
  authStore.checkAuth()
  if (!appStore.publicSettingsLoaded) {
    appStore.fetchPublicSettings()
  }
  closeMenuOnDesktop()
  window.addEventListener('resize', closeMenuOnDesktop)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', closeMenuOnDesktop)
})

const SectionHeading = defineComponent({
  props: {
    eyebrow: { type: String, required: true },
    title: { type: String, required: true },
    description: { type: String, required: true },
  },
  setup(props) {
    return () => h('div', { class: 'mx-auto max-w-3xl text-center' }, [
      h('p', { class: 'text-sm font-semibold text-[#d87757]' }, props.eyebrow),
      h('h1', { class: 'mt-3 text-3xl font-semibold tracking-normal text-slate-900 sm:text-4xl' }, props.title),
      h('p', { class: 'mt-4 text-base leading-7 text-slate-600' }, props.description),
    ])
  },
})

const MetricTile = defineComponent({
  props: {
    label: { type: String, required: true },
    value: { type: String, required: true },
    tone: { type: String, default: 'slate' },
  },
  setup(props) {
    const toneClass = computed(() => ({
      orange: 'border-orange-300/20 bg-orange-300/10 text-orange-50',
      green: 'border-emerald-300/20 bg-emerald-300/10 text-emerald-50',
      slate: 'border-white/[0.06] bg-white/[0.04] text-white',
    }[props.tone] || 'border-white/[0.06] bg-white/[0.04] text-white'))

    return () => h('div', { class: ['rounded-lg border p-4', toneClass.value] }, [
      h('p', { class: 'text-xs font-medium text-slate-400' }, props.label),
      h('p', { class: 'mt-2 text-2xl font-semibold' }, props.value),
    ])
  },
})
</script>

<style scoped>
.public-snowflake {
  top: -10vh;
  animation-name: public-snow-fall;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
}

@keyframes public-snow-fall {
  0% {
    transform: translate3d(0, -10vh, 0) rotate(0deg);
  }
  100% {
    transform: translate3d(var(--snow-drift), 112vh, 0) rotate(360deg);
  }
}
</style>
