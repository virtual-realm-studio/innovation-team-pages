# innovation-team-exam-pages
创新队官网

> 仓库及 Cloudflare Worker 名称为 `innovation-team-pages`（见 `wrangler.toml`）。

## 项目简介

创新队官网，线上地址为 <https://cxdx.dpdns.org/>，纯静态展示页面。页面全部写在单文件 `index.html` 中（HTML、CSS、JavaScript 不拆分、无构建步骤），用于展示团队理念、队伍阵容等内容，支持中文 / 英文双语切换。

页面包含仅前端演示的登录 / 注册弹窗（数据只存在浏览器 localStorage），并在首屏与页面底部提供考试站点入口，点击按钮后跳转到 <https://kh.cxdx.dpdns.org/>。

## 目录结构与关键文件

```text
.
├── index.html      # 页面结构、样式、中英文案与交互脚本（唯一页面）
├── wrangler.toml   # Cloudflare Workers 静态资源配置
├── worker.js       # Worker 入口：将请求转发给 env.ASSETS.fetch(request)
├── _redirects      # Cloudflare 静态资源重定向规则
├── .assetsignore   # 部署静态资源时忽略的文件与目录
├── favicon.ico     # 站点图标
└── LICENSE         # 许可证文件
```

- **`index.html`**：整站唯一页面，包含：
  - `<style>`：全部样式与响应式布局；
  - `<body>`：导航栏、Hero、理念（Philosophy）、队伍阵容、跳转考试站点的 CTA、页脚，以及登录 / 注册弹窗；页面元素通过 `data-i18n`、`data-i18n-placeholder` 标记对应文案 key；
  - `<script>`：localStorage 读写封装、`translations` 中英文词典、`applyTranslations()` / `switchLanguage()` 语言切换、弹窗与表单校验、`handleLogin()` / `handleRegister()` / `handleLogout()`，以及 `goToExam()`（跳转到 `https://kh.cxdx.dpdns.org/`）。
- **`wrangler.toml`**：Cloudflare 部署配置：
  - `name = "innovation-team-pages"`、`compatibility_date = "2026-12-04"`、`workers_dev = false`；
  - `[assets]`：`directory = "./"`、`not_found_handling = "none"`、`html_handling = "none"`，直接把仓库根目录作为静态资源目录；
  - `[observability]`：`enabled = false`；
  - 当前配置未声明 `main`。
- **`worker.js`**：默认导出的 Worker 入口，`fetch()` 直接返回 `env.ASSETS.fetch(request)` 以透传静态资源。由于 `wrangler.toml` 当前未配置 `main`，该文件不会随现行配置挂载执行，仅保留为显式转发入口。
- **`_redirects`**：Cloudflare 静态资源重定向规则。`/`、`/index.html`、`/favicon.ico` 返回 `200` 直接放行，其余所有路径 `/*` 以 `302` 重定向到根路径 `/`。该规则仅在 Cloudflare 上生效，本地静态服务器不会执行。
- **`.assetsignore`**：上传静态资源时排除 `.git/`、`.gitignore`、`.wrangler/`。

## 本地预览

本项目没有 `package.json`，也没有构建步骤或 npm 脚本，无需安装依赖。任选一种方式即可：

1. 直接用浏览器打开 `index.html`；
2. 在仓库根目录启动任意静态文件服务器，例如：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000/
```

说明：本地预览不会执行 `_redirects` 的重定向规则；页面字体引用了 Google Fonts 外部 CDN，断网时字体可能无法加载，但不影响页面结构与交互。如本机已安装 Wrangler 并完成登录，也可以在仓库根目录运行 `wrangler dev` 预览（仍是 `wrangler.toml` 中的静态资源配置）。

## 部署（Cloudflare Workers 静态资源）

前置条件：

- 已安装 Wrangler CLI 并能在仓库根目录执行 `wrangler` 命令；
- 拥有可部署 Workers 静态资源的 Cloudflare 账号，并完成认证：
  - 本地交互式登录：`wrangler login`；
  - 或非交互环境 / CI 中提供环境变量 `CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID`。

在仓库根目录执行即可，无需构建：

```bash
wrangler deploy
```

部署行为以 `wrangler.toml` 为准：把 `./` 目录作为静态资源上传，`_redirects` 随静态资源生效（根路径与已存在的文件直接返回，其余路径 302 到 `/`）。由于 `workers_dev = false`，不会启用 workers.dev 默认域名，官网线上地址为 <https://cxdx.dpdns.org/>（域名在 Cloudflare 侧配置，本仓库未声明 routes 或自定义域名）；页面入口中的考试站点为 <https://kh.cxdx.dpdns.org/>。

## 语言与文案维护

中英文案分别位于 `index.html` 的两处：

1. **页面静态标记**：`<body>` 中各元素上的 `data-i18n="key"`（文本内容）和 `data-i18n-placeholder="key"`（输入框占位符），其中写有中文默认文案，并标出对应的词典 key。
2. **脚本词典**：`<script>` 中的 `translations` 对象，包含 `zh` 与 `en` 两套词典，两侧 key 一一对应。`applyTranslations(lang)` 会按当前语言用词典内容覆盖页面文案（普通元素通过 `innerHTML` 写入，因此词典值中可保留 `<span class="highlight">` 这类标签），同时更新 `<html lang>` 与 `document.title`。

维护方法：

- 新增或修改文案时，同时在 `zh` 和 `en` 中添加 / 更新同名 key，并在 HTML 对应元素上设置 `data-i18n`（或 `data-i18n-placeholder`）；HTML 里的默认中文文案也建议同步修改，避免脚本执行前或词典缺失时显示旧内容。
- 弹窗提示、表单校验错误、toast 文案同样走 `translations` 词典，成对维护即可。
- 当前语言通过导航栏的语言按钮（`switchLanguage('zh')` / `switchLanguage('en')`）切换，选择结果保存在 localStorage 的 `innovation_team_lang` 中，默认 `zh`。
- 队伍成员姓名、头像 emoji、注册邮箱后缀选项等直接写死在 HTML 中，不参与 `translations` 切换，需要时直接改 HTML。

## 边界与已知限制

- **纯展示页**：本仓库只是官网展示页，单文件、无构建步骤、无后端、无数据库，不提供任何真实业务接口。
- **登录 / 注册仅为前端演示**：表单校验、账号列表与登录态都只存在浏览器 localStorage（账号键 `innovation_team_users_v2`，当前用户键 `innovation_team_current_user_v2`，密码为明文保存），不接任何真实认证服务；清除浏览器数据即丢失，不能作为真实账号体系使用。
- **不包含考试逻辑**：本仓库不含试题、答题、计时、成绩或证书逻辑，考试能力由独立考试站点 <https://kh.cxdx.dpdns.org/> 提供，本页面只负责跳转。
- **路由限制**：`_redirects` 将所有非根路径 302 重定向到 `/`，不支持深层子路径或额外前端路由；只白名单放行 `/`、`/index.html`、`/favicon.ico`。
- **Worker 未启用**：`wrangler.toml` 未配置 `main`，`worker.js` 目前不会被执行；如需启用需自行添加 `main` 并确认资源绑定方式。
- **外部展示资源**：页面通过 Google Fonts 加载字体，属于展示增强，离线或 CDN 不可用时可能回退字体；语言切换与登录注册弹窗依赖浏览器启用 JavaScript。
