> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI Agent 创业公司落地页

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
为 [BRAND]（[PRODUCT]）打造一个暗黑、动效驱动的单页落地页。首屏内置实时运转的 SVG 节点图，展示任务卡片在六个智能体节点之间流转；随后是滚动吸顶的「规划、执行、审核」三步流程区，随滚动将同一张节点图动态重排为各步骤专属布局；接着依次呈现用量数据指标、功能特性网格、集成连接器墙、带按月/按年切换的定价方案、常见问题、收尾 CTA 面板与页脚。

- 受众：访客为 [AUDIENCE]，正在评估是否将重复的多步骤事务交由 AI 智能体协作处理。他们具备足够的技术理解力，希望看清智能体如何分工协同、人类在哪些节点把关控制，并会在开启试用前对比各档定价方案。
- 目标：无需视频即可在十秒内让访客看懂智能体协作流程，通过清晰可见的人工审批检查点与审计日志建立信任，并推动访客开启 14 天免费试用（主 CTA「免费开始」）或在定价区对比方案。
- 语调：冷静、精准、具工程感。短促的陈述句、确切的数字与任务名称，无夸大口号，无感叹号。整体界面如同一座仪表精良的控制室：近黑底色、纤细线条、等宽标签与一抹电光青强调色。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、gsap 3（含 ScrollTrigger 插件）(GSAP Standard License (free, including commercial use))、lenis (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。单页结构：项目根目录放 `index.html`，入口为 `src/main.tsx`。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4（`tailwindcss` + `postcss` + `autoprefixer`），`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的所有颜色以 kebab-case 键名添加到 `theme.extend.colors`（`void`、`panel`、`raised`、`line`、`line-strong`、`text`、`muted`、`faint`、`signal`、`signal-deep`、`done`、`done-deep`、`amber`），配置 `fontFamily`：`display: ['Space Grotesk Variable', 'system-ui', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono Variable', 'ui-monospace', 'monospace']`。添加 `maxWidth: { container: '1200px' }` 及 `borderRadius: { card: '14px', btn: '10px' }`。
  - `src/fonts.ts` 导入 `'@fontsource-variable/space-grotesk'`、`'@fontsource-variable/inter'` 和 `'@fontsource-variable/jetbrains-mono'`；`src/main.tsx` 导入 `src/fonts.ts` 与 `src/index.css`。`index.css` 包含 Tailwind 基础层、点阵背景、`.glass` 玻璃质感样式、`'sweep'` 与 `'pulse'` 关键帧动画，以及禁用 CSS 动画的 `@media (prefers-reduced-motion: reduce)` 代码块。
  - 文件结构：`src/content.ts`（全部带类型的文案与数据）、`src/lib/brand.ts`（`brandSlug`、`taskPrefix`、`emailDomain`）、`src/lib/useReducedMotion.ts`（`matchMedia` hook）、`src/lib/motion.ts`（注册一次 `ScrollTrigger`，在非减弱动效下创建 Lenis，绑定 `lenis.on('scroll', ScrollTrigger.update)`、`gsap.ticker.add(t => lenis.raf(t * 1000))`、`gsap.ticker.lagSmoothing(0)`，导出 `scrollToId` 与共享 `fadeUp` 工具函数）、`src/graph/geometry.ts`（节点与连线定义、`edgePath`、首屏布局及三个步骤布局）、`src/graph/Graph.tsx`（含发光滤镜的 SVG `defs`、连线、节点；接收 `positions`、`litEdges` 与 `highlighted` 属性）、`src/graph/TaskCards.tsx` 与 `src/graph/useTaskLoop.ts`（首屏循环动画）、`src/components/`（`Header.tsx`、`MobileMenu.tsx`、`Hero.tsx`、`HowItWorks.tsx`、`Metrics.tsx`、`Sparkline.tsx`、`Features.tsx`、`Integrations.tsx`、`Pricing.tsx`、`BillingToggle.tsx`、`Faq.tsx`、`FinalCta.tsx`、`Footer.tsx`、`SectionHeader.tsx`、`Button.tsx`）、`src/App.tsx` 按页面顺序组合。
  - 所有 GSAP 与 ScrollTrigger 实例均在 `useLayoutEffect` 中配合 `gsap.context()` 创建，并在卸载时 revert；字体加载完成后（`document.fonts.ready`）调用 `ScrollTrigger.refresh()`。使用 `gsap.matchMedia()` 确保仅在 `(min-width: 768px)` 且 `(prefers-reduced-motion: no-preference)` 时启用滚动吸顶。
  - `index.html`：设置 `lang` 属性、`<meta name='theme-color' content='#07090D'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — 面向[AUDIENCE]的智能体协作团队</title>`。`public/favicon.svg` 为 `#07090D` 圆角正方形上的品牌图形标识。
  - 按「素材」章节要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件及 `favicon.svg`；总大小应控制在 2 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认：「星轨协作」）。虚构产品名称。用于文字标识、页面标题、首屏副标题、常见问题、页脚、任务 ID 前缀（前两个字母）以及邮箱域名。绝不使用真实 AI 公司或智能体平台名称。
- [PRODUCT] — 产品定位（默认：「一款将客服与运营工单自动转化为已交付成果的多智能体工作台」）。一句简明短语，用于补全「[BRAND] 是……」。决定首屏文案、步骤描述、任务卡标题、功能特性、方案描述与常见问题回答。
- [AUDIENCE] — 目标受众（默认：「SaaS 企业的客服与运营团队」）。名词短语。用于页面标题、页脚标语和定价描述；整体语调亦随之适配。
- [AGENT_ROLES] — 六个智能体角色（默认：「分诊, 规划, 调研, 构建, 审核, 分发」）。严格为六个以逗号分隔的简短角色名，按工作流顺序排列：第一个负责接入，第五个负责审核，第六个负责交付。它们依次标注每张节点图的 N1 至 N6 节点；为每个角色匹配对应的 Lucide 图标。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/ai-agent-startup-landing-page（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按新值重写所有标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键组织，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-agent-startup-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
