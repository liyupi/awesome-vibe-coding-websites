> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 流式字阶与光学网格实验室

请严格按照下方规范完整构建此网站。用你自己的值替换所有 [VARIABLES]；其余架构、视觉与交互细节均保持原样。

## 简介
面向 [BRAND] 打造的瑞士编辑风触觉排版工作台，可实时计算模块化流式 CSS `clamp()` 字阶，通过带磁吸刻度的游标滑块模拟任意视口宽度，在可编辑排印样张上叠加光学基线、x 字高与栏宽网格，即时评定行宽可读性与 WCAG 对比度配色，并一键导出 CSS 自定义属性、Tailwind CSS v4 `@theme`、W3C JSON 设计令牌以及可离线下载的 SVG 与打印样张。

- 目标受众：负责调校响应式排版体系与交付生产级 CSS 令牌的设计工程师、前端开发者、设计系统维护者与编辑型 UI 设计师。
- 核心目标：让访问者亲手校准整套流式字阶系统——在拖拽视口标尺时感受物理断点磁吸刻度，在真实段落上检验光学对齐、行宽与对比度，并一键复制可直接上线的 CSS 或 Tailwind v4 令牌。
- 整体气质：瑞士平面编辑式的精密克制——建筑感清晰、触觉反馈扎实、逻辑井然、从容克制且毫无营销浮夸。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中直接引入自托管的 Fontsource 字体字重（Space Grotesk 400/500/600/700、Fraunces 400/500/600/700、IBM Plex Sans 400/500/600/700、IBM Plex Mono 400/500/600）。
  - 在 `src/index.css` 中定义 Tailwind CSS v4 `@theme` 令牌、物理弹簧缓动变量（`--ease-spring: cubic-bezier(0.22, 1.28, 0.36, 1)`），以及 `@media print` 样张打印样式与 `prefers-reduced-motion` 降级规则。
  - 按 20 个以上模块化 TypeScript 文件组织工程：`src/content.ts`（集中管理全部品牌文案、比例预设、样张段落与色板）、`src/types/typography.ts`、`src/lib/clampMath.ts`（流式 `clamp()` 斜率与截距计算及模块化阶梯引擎）、`src/lib/wcag.ts`（sRGB 相对亮度与 WCAG AA/AAA 对比度计算器）、`src/lib/readability.ts`（每行字符数 `ch` 行宽估算与光学行高补偿公式）、`src/lib/exporters.ts`（CSS 自定义属性、Tailwind v4 `@theme` 代码块、W3C JSON 令牌及独立可下载 SVG 样张海报生成器）、`src/lib/audio.ts`（纯代码 Web Audio API 机械刻度滴答声、拨动开关清脆点击与复制成功和弦音效合成器，仅在首次用户手势后初始化）、`src/hooks/useLabState.ts`（`localStorage` 持久化、预设切换与重置）、`src/hooks/useKeyboardShortcuts.ts`，以及 `src/components/` 下的模块化界面组件：`TopBar.tsx`、`ViewportScrubber.tsx`、`FluidSlopeChart.tsx`、`ParameterDeck.tsx`、`OpticalSpecimenStage.tsx`、`OpticalGridOverlay.tsx`、`ScaleMatrix.tsx`、`MeasureGrader.tsx`、`ContrastMatrix.tsx`、`ExportStudio.tsx`、`TactileSwitch.tsx` 与 `Footer.tsx`。

## 变量
- [BRAND] — 工作台品牌名（默认：「字尺工坊」）。简短原创名称，显示于顶部工具栏、SVG 样张海报页眉及生成的 CSS 令牌注释头。
- [BRAND_SLUG] — CSS 令牌前缀与导出文件短标识（默认：`picaform`）。小写连字符标识，用于 `--[BRAND_SLUG]-step-*` 变量名、Tailwind v4 令牌以及下载文件名。
- [EDITORIAL_DOMAIN] — 实时样张编辑主题（默认：「瑞士建筑专著排版」）。用于驱动可编辑样张文章、引语、版心页眉元数据与图注索引内容。
- [PRIMARY_SPECIMEN_HEADLINE] — 样张主展示标题（默认：「跨越每个视口的光学字阶韵律」）。实时渲染于光学样张画布与导出 SVG 海报的大标题文案。
- [DEFAULT_RATIO_PRESET] — 默认模块化比例预设（默认：「增四度（1.414）」）。工作台首次加载时默认选中的桌面端字阶比例。
- [CREDIT] — 在页脚保留一行精致的「Template by VibeFather」署名链接并指向 https://vibefather.ai/t/fluid-typography-optical-grid-lab（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数体量、语气与信息结构全面改写所有标题、段落、标签与样张文案；布局、配色、字体与动效保持原规范不变。
请将全部文案、样张预设与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需修改任何组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fluid-typography-optical-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
