# CodexZH 中转站前端交接说明

更新时间：2026-05-20

## 仓库与分支

- GitHub 仓库：https://github.com/cnshiyi/sub2api-codexzh
- 当前开发分支：`codex/codexzh-console-routes`
- 上游原仓库：https://github.com/Wei-Shaw/sub2api
- 本机工作目录：`/Users/a399/Desktop/sub2api`

换电脑后建议直接拉当前分支：

```bash
git clone https://github.com/cnshiyi/sub2api-codexzh.git
cd sub2api-codexzh
git checkout codex/codexzh-console-routes
```

## 本地前端运行

```bash
cd frontend
pnpm install
pnpm dev --host 127.0.0.1 --port 3000
```

打开：

- 公开控制台说明页：http://127.0.0.1:3000/console
- 公开首页：http://127.0.0.1:3000/
- 文档页：http://127.0.0.1:3000/docs
- 普通用户后台：http://127.0.0.1:3000/dashboard
- API Key：http://127.0.0.1:3000/keys
- 渠道状态：http://127.0.0.1:3000/monitor

## 后端与开发依赖

开发 compose 已给 PostgreSQL 和 Redis 暴露本机端口，便于新电脑调试：

- PostgreSQL：`127.0.0.1:15432`
- Redis：`127.0.0.1:16379`

如需启动开发依赖：

```bash
docker compose -f deploy/docker-compose.dev.yml up -d postgres redis
```

Dockerfile 已固定 `pnpm@9.15.9`，并在前端构建阶段复制 `frontend/.npmrc`，避免不同机器上的 Corepack/latest pnpm 导致构建差异。

## 已完成内容

公开站已经按 CodexZH 风格补齐主要路由：

- `/`
- `/features`
- `/pricing`
- `/console`
- `/docs`
- `/docs/getting-started`
- `/docs/sdk`
- `/docs/advanced`
- `/docs/best-practices`
- `/docs/team`
- `/models`
- `/faq`
- `/status`
- `/contact`
- `/privacy`
- `/terms`
- `/cookies`

英文/兼容别名也已加入，例如：

- `/en`
- `/en/features`
- `/en/pricing`
- `/en/docs/...`
- `/tutorial`
- `/guide`
- `/getting-started`
- `/dashboard-preview`

登录入口已重做成偏 CodexZH 的公开站风格：

- 管理员登录后进入原生 Sub2API 后台：`/admin/dashboard`
- 普通用户登录后进入新版用户后台：`/dashboard`

普通用户后台已搭建新版浅色控制台壳：

- 顶部导航：仪表盘、API Key、使用记录、渠道状态、兑换、个人资料
- `/dashboard` 有演示兜底数据，后端接口不可用时不会白屏
- `/keys` 有演示 Key 兜底数据
- `/monitor` 有模型通道状态兜底数据
- 用户控制台进入时会压成浅色主题，避免老后台 `dark` 样式污染

已修复的前端问题：

- `router.isReady()` 增加 3 秒兜底，避免旧登录态或慢接口导致 `#app` 长时间空白
- 公开站移动菜单改成固定浮层，并在桌面宽度自动关闭，避免 `/console` 页面被菜单挤下去
- “下一步 / 创建 API Key”黑色卡片改成浅色“快捷入口 / 创建 API Key”

## 后端自动账号逻辑结论

后端有自动维护账号的逻辑，但不是自动拉新账号：

- `TokenRefreshService`：自动刷新 OAuth 账号 token
  - 默认启用
  - 默认每 5 分钟检查一次
  - 默认过期前 30 分钟刷新
  - 支持 Anthropic/Claude OAuth、OpenAI OAuth、Gemini OAuth、Antigravity OAuth
  - 只处理 `status=active` 的账号
- `AccountExpiryService`：自动暂停过期账号
  - 每 1 分钟检查一次
  - 当账号 `auto_pause_on_expired=true` 且 `expires_at<=now` 时，将 `schedulable=false`
- CRS 同步账号是管理员手动接口，不是后台定时自动同步

相关文件：

- `backend/internal/service/token_refresh_service.go`
- `backend/internal/service/token_refresher.go`
- `backend/internal/service/account_expiry_service.go`
- `backend/internal/repository/account_repo.go`
- `backend/internal/handler/admin/account_handler.go`

## 验证命令

前端路由守卫测试：

```bash
cd frontend
pnpm test:run src/router/__tests__/guards.spec.ts
```

前端构建：

```bash
cd frontend
pnpm build
```

当前已验证：

- 路由守卫测试通过：33 tests
- `pnpm build` 通过
- 构建仍有 Vite chunk/dynamic import 警告，这是项目既有警告，不影响当前前端运行

## 后续重点

目标仍然是先尽量做到和 `https://codexzh.com/` 一致，然后再精修：

- 继续对齐公开站视觉密度、文案和页面跳转
- 普通用户控制台继续向 CodexZH 靠，尤其是 dashboard、keys、monitor 的细节
- 补真实普通用户登录流的端到端视觉检查
- 后续可考虑把 `/usage`、`/redeem`、`/profile` 也进一步改成同一套浅色控制台风格

