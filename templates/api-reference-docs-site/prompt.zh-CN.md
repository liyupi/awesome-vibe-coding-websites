> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# API 参考文档站

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
面向 [BRAND] 的单页 API 参考文档站——这是服务于 [PRODUCT] 的 JSON API，当前版本为 [VERSION]。采用经典三栏布局：左侧为带即时搜索的接口导航栏，中间阅读栏包含快速开始区块与八个完整接口区块（参数表、带复制按钮的多语言代码标签页、响应示例），右侧为本页目录导轨。全站仅含单页 `index.html`，搜索、标签切换、一键复制与折叠交互全部在浏览器本地完成。

- 目标受众：希望在五分钟内粘贴并发出第一条请求的开发者——他们需要清晰的 Base URL、API 密钥请求头、严谨如实的参数表，以及与数据结构完全匹配的即拷即用代码示例。
- 核心目标：助力开发者快速跑通首次调用。访客在十秒内即可看到 Base URL 与安装命令；两分钟内即可复制 `curl` 示例并通过搜索精准定位目标接口。
- 语气风格：技术文档式的平实准确：简短陈述句、零营销腔调，仅在错误码区块保留一句克制的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目（如最新模板指向更高主版本则锁定版本），仅保留一个真实 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不得将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 集成 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线键名注册「设计规范」下的全部色彩（`paper`、`panel`、`line`、`ink`、`softink`、`blue`、`blue-deep`、`blue-mist`、`get`、`post`、`patch`、`del`、`codebg`、`codetext`、`codestring`、`codekey`、`codecomment`），`fontFamily` 设为 `sans: ['IBM Plex Sans Variable', 'system-ui', 'sans-serif']`、`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `8px`，并添加 `maxWidth: { container: '1440px', read: '760px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/ibm-plex-sans'` 以及 `'@fontsource/ibm-plex-mono/400.css'`、`'500.css'`、`'600.css'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型的全部文案、接口、参数行、代码行、响应与错误码——接口结构：`{ id, group, method, path, title, desc, params: { name, type, required, default, desc }[], samples: { curl, js, py }, response: { status, body }[] }`）、`src/lib/brand.ts`（`brandSlug` 为将 [BRAND] 转小写并把连续非字母数字字符替换为 `'-'`，`baseUrl = 'https://api.' + 去除连字符的 brandSlug + '.dev/' + [VERSION]`，`npmPackage = '@' + 去除连字符的 brandSlug + '/client'`，`keyHeader = 'Authorization: Bearer ' + 去除连字符的大写 brandSlug + '_KEY'`）。`content.ts` 中所有 URL、包名与命令均通过这些辅助函数生成——绝不硬编码品牌名。
  - `src/lib/search.ts`（`score(query, endpoint)` 针对标题、路径、分组、参数名与说明进行匹配并返回排序后的 `id` 列表），`src/lib/clipboard.ts`（`copy(text)` 优先调用 `navigator.clipboard`，失败时回退至隐藏 `textarea`）。
  - 状态管理：`src/store/docs.ts` 为轻量外部状态库（`useSyncExternalStore`），保存 `{ query, activeEndpoint, copiedKey }`——无需持久化，每次加载重置搜索状态。
  - `src/components/` 下的组件：`Header.tsx`（内嵌 `SearchBox.tsx`）、`EndpointNav.tsx`（`NavGroup.tsx`、`NavItem.tsx`）、`OnThisPage.tsx`（`AnchorRow.tsx`）、`GettingStarted.tsx`（`InstallLine.tsx` 配 `CopyButton.tsx`）、`EndpointBlock.tsx`（`MethodChip.tsx`、`PathLine.tsx`、`ParamTable.tsx`、`CodeTabs.tsx` 配 `TabButton.tsx` 与 `CopyButton.tsx`、`ResponseBlock.tsx` 配 `StatusChip.tsx` 与 `JsonView.tsx`）、`ErrorsBlock.tsx`、`Footer.tsx`。由 `src/pages/Docs.tsx` 组合拼装。
  - `CodeTabs`：三个标签按钮（`curl` / `JavaScript` / `Python`），支持方向键漫游焦点（roving tabindex），切换面板采用 160ms 交叉淡入淡出；`CopyButton` 复制当前激活标签的原始纯文本（取自隐藏字符串而非抓取 DOM），并在 1.2s 内切换为 `Check` 图标。
  - 语法高亮完全手写实现：代码示例以纯字符串保存，交由 `src/lib/highlight.ts` 中的微型词法分析器（使用正则区分字符串、数字、键名、注释与命令行参数标志）渲染为带色 `<span>`——不引入第三方代码高亮库。
  - `JsonView`：使用同一套词法分析器渲染格式化的漂亮 JSON；响应头行包含状态标签 `StatusChip`（200 / 400）以及折叠切换按钮（旋转箭头图标），`max-height` 动画耗时 240ms。
  - 搜索交互：在 `SearchBox` 输入时实时筛选左侧导航（不匹配项淡化至 30% 不透明度并下沉），按 `Enter` 聚焦至首个匹配接口块，按 `Escape` 清空；存在搜索词时，中间阅读栏内不匹配的 `EndpointBlock` 淡化至 25% 不透明度，同时列顶出现粘性状态条「找到 N 条结果 · 清除」。全部在纯前端执行。
  - 按「素材」要求创建 `public/favicon.svg`。`index.html`：`lang="zh-CN"`，`<meta name="theme-color" content="#FAFAF8">`，`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`，`<title>[BRAND] API — [VERSION] 参考文档</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`，总体积控制在 4 MB 以内。

## 变量
- [BRAND] — API 名称（默认："Ledgerline"）。虚构 API 名称（建议使用单个英文标识以便生成域名与包名）。驱动字标、页面标题、Base URL（`api.<brand>.dev`）、npm 包名（`@<brand>/client`）、密钥请求头与所有示例命令。严禁使用真实 API 品牌。
- [PRODUCT] — 服务对象（默认："小团队费用报销数据"）。一段具体明确的功能域短语，用于重写快速开始文案、分组说明与各接口一句话描述。保持务实具体。
- [VERSION] — API 版本（默认："v1"）。路径前缀与版本标签，如 `'v1'`。保持全部示例 URL 一致；不使用日期作为版本号。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/api-reference-docs-site（默认：是；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与说明——保持同等篇幅、语气与结构。布局、色彩、字体与动效保持原规范不变。
将所有文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/api-reference-docs-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
