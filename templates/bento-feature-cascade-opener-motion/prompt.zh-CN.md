> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Bento 特性瀑布流开场动效

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互细节保持不变。

## 简介
面向 [BRAND] 的独立原子级 60fps 发布会动效工作台，专注于呈现展示 [PRODUCT_NAME] 的错落 Bento 特性网格瀑布流开场动效。用户可实时编辑卡片标题、核心指标、图形母题、错落编排方式、弹簧物理参数与视觉主题，拖拽确定性时间轴逐帧检视，在 16:9、9:16、1:1 与透明 Alpha 模式间一键切换，离线导出真实 60fps WebM 视频或 2x 透明 PNG 关键帧，并直接复制即用型 HTML+GSAP、Remotion TSX 或 React Motion 代码。

- 目标受众：需要制作发布会特性集锦循环片头与透明叠加动效资产的产品营销人员、发布视频创作者、设计工程师与创始人。
- 核心目标：页面加载即流畅自动播放达到播映级清晰度的 60fps Bento 特性网格瀑布流，同时在零后端前提下提供顺手的实时参数调校、离线 WebM 与 2x PNG 导出以及多引擎代码片段复制。
- 气质基调：建筑感阳极氧化钛金属发布会精度、富有触感回弹的弹簧张力、通透钴蓝琥珀高光层次、凝练利落的仪器级交互体验。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, outDir: 'dist' }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，并在执行初始 Canvas 2D 文字尺寸测量前等待 document.fonts.ready。
  - 将代码库清晰组织为 18 个模块化 TypeScript 与 React 文件：src/content.ts、src/types.ts、src/engine/spring.ts、src/engine/layoutSolver.ts、src/engine/tileVisuals.ts、src/engine/bentoRenderer.ts、src/engine/presets.ts、src/engine/audioSynth.ts、src/engine/exporter.ts、src/engine/codeSnippets.ts、src/components/StudioHeader.tsx、src/components/CinemaStage.tsx、src/components/TransportBar.tsx、src/components/TileEditorAccordion.tsx、src/components/InspectorPanel.tsx、src/components/CodePanel.tsx、src/components/StatusToast.tsx 以及 src/components/StudioFooter.tsx。
  - 实现纯确定性 Canvas 2D 渲染函数 renderBentoCascadeFrame(ctx, width, height, t, state)，由归一化进度 t 属于 [0, 1] 完全决定每张卡片的弹簧变换、错落入场延迟、斜向阳极氧化镜面扫边高光、内部微图形动画以及 Alpha 模式下的纯净透明合成。
  - 将所有默认变量、卡片文案、发布会预设、主题定义与导出文件名前缀集中维护在 src/content.ts 中，使替换 [BRAND]、[PRODUCT_NAME]、[KEYNOTE_KICKER]、[PRIMARY_METRIC] 或 [ACCENT_TAG] 时实时电影画布、界面控件与复制代码面板同步更新。

## 变量
- [BRAND] — 动效工作台品牌名（默认：「律动栅格」）。展示在工作台顶部仪器栏并作为导出文件名前缀的简短虚构品牌名。
- [PRODUCT_NAME] — 重点发布产品标题（默认：「星核引擎」）。在发布会瀑布流主视觉 Bento 大卡中展示的产品大标题。
- [KEYNOTE_KICKER] — 顶部眉标徽章文案（默认：「架构发布 · 构建 04」）。渲染于 Bento 网格上方的简短等宽眉标，避免出现公历年份或日期。
- [PRIMARY_METRIC] — 核心指标滚轮数值（默认：「0.4ms」）。在主力性能 Bento 卡片中动态递增呈现的高冲击力数字指标。
- [ACCENT_TAG] — 标志性能力胶囊标签（默认：「零拷贝同步」）。在旗舰 Bento 卡片上高亮展示的精炼技术徽章。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/bento-feature-cascade-opener-motion（默认保留；删除此行即可移除）

以下「页面与区块」中的文案按默认值撰写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案，保持布局、配色、字体与动效不变。
将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而不必修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bento-feature-cascade-opener-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
