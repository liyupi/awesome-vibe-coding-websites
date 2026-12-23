> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器矢量画布设计 IDE

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
构建一款稳定可靠、商业级的**零后端浏览器无限画布矢量与 UI 设计 IDE**（'[APP_NAME]'），预加载当前设计文件 '[PROJECT_FILE]'，包含主画板标题 '[ARTBOARD_HERO]' 与主品牌令牌色 '[PRIMARY_TOKEN]'。配色精准复刻专业深色矢量编辑器的工程质感（`#1E1E22` 无限画布深石板底、`#26262B` 工具面板炭灰、`#34343B` 锐利 1px 边框、`#F3F4F6` 高对比界面文字、`#0D99FF` 矢量选框与激活工具蓝、`#FF4D6D` 智能间距红线辅助线）。采用 24 个以上模块化 TypeScript 文件架构：(1) **预加载多画板高完成度设计稿**——打开即进入精美可编辑的双画板设计文件（`桌面端首屏 720x460` + `移动端伴随屏 280x460` + `组件色板条`），默认选中其中一张主视觉卡片并呈现锐利的 `#0D99FF` 角点缩放手柄与尺寸徽章（`320 × 180`），确保桌面端首屏呈现 100% 商业级设计 IDE 观感；(2) **真正的无限平移/缩放 SVG 画布与完整工具集**——支持 `选择/移动 (V)`、`画框 (F)`、`矩形 (R)`、`椭圆 (O)`、`钢笔贝塞尔 (P)`、`文本 (T)`、`抓手平移 (H)`，提供滚轮缩放 / `+` `-` / `适应画布` 控制、真实拖拽移动、8 手柄角点缩放、网格吸附与智能红线对齐辅助线、`⌘Z / ⌘⇧Z` 撤销/重做栈、`Delete` 删除、`复制 (⌘D)` 以及实时画布编辑；(3) **左侧图层与实时设计令牌栏（248px）**——可在层级式 `图层` 树（支持选中、重命名、切换显隐/锁定、调整顺序）与 `令牌` 面板之间切换（编辑 `主强调色`、`表面色`、`卡片圆角`、`间距` 令牌时，画布上所有绑定该令牌的元素即时联动更新）；(4) **右侧属性与开发模式代码检视面板（272px）**——包含 `设计` 标签页（X、Y、W、H、旋转、填充色/令牌选择器、描边、圆角、不透明度、阴影、排版、自动布局方向/间距/内边距）+ `开发代码` 标签页（为选中图层或整张画板实时生成干净的 `SVG`、`Tailwind React JSX` 与 `CSS` 代码，支持一键复制与 `.svg` 文件下载）+ `原型演示` 弹窗，可预览画板间的交互转场。

- 目标受众：产品设计师、设计工程师、前端开发者，以及评估浏览器原生创意工程能力的 SaaS 团队。
- 核心目标：交付一款极具真实感、真正可编辑的浏览器矢量 IDE，首次点击即拥有原生桌面设计工具般的顺手体验。
- 视觉与语气：专业深色 CAD/UI 编辑器工艺感：像素级锐利 1px 细线、`#0D99FF` 矢量控制柄、零视觉冗余，以及丝滑的 60fps 画布操控体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 组织 24 个以上模块化文件，分布在 `src/store/`（`canvasStore.ts` 不可变状态与 40 步撤销/重做历史、`defaultProject.ts` 预加载的双画板与组件色板场景、`tokenBindings.ts` 响应式设计令牌解析器）、`src/canvas/`（`InfiniteCanvas.tsx` 平移/缩放/框选/拖拽/8 手柄缩放/钢笔贝塞尔路径渲染器、`AlignmentGuides.tsx` 红线间距辅助指示器、`ShapeRenderer.tsx` SVG 画框/矩形/椭圆/文本/路径渲染器）、`src/exporters/`（`codeEmitter.ts` 根据选中节点生成干净的 SVG、Tailwind JSX 与 CSS 代码及 SVG 下载）以及 `src/components/`（`TopToolbar.tsx`、`LeftLayersTokensPanel.tsx`、`RightInspectorPanel.tsx`、`PrototypeModal.tsx`、`CommandPaletteModal.tsx`）。
  - 打开后立即以清晰的 100% 缩放比例框定多画板工作区，默认选中主视觉画框卡片（显示 `#0D99FF` 选中手柄），并同时填充左侧图层树与右侧属性面板。
  - 零控制台报错、零公历年份、零真实设计工具注册商标，且不使用 `<a href='./'>` 链接。

## 变量
- [APP_NAME] — 设计 IDE 名称（默认值："形格工坊"）。虚构的浏览器矢量设计工具品牌
- [PROJECT_FILE] — 当前画布文件名（默认值："脉动空间 OS · 组件套件"）。顶部标题栏显示的文档名称
- [ARTBOARD_HERO] — 画板主标题（默认值："无界设计，流畅如一"）。主画板内可编辑的大标题
- [PRIMARY_TOKEN] — 绑定的品牌主色令牌（默认值："#0D99FF"）。实时绑定品牌令牌的初始 HEX 色值
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/browser-vector-canvas-design-ide（默认值：yes；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步改写所有标题、段落、标签与画面文案，保持相近篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-vector-canvas-design-ide?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
