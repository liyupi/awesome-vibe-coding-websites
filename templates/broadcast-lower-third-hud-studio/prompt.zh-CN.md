> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 广播下三分之一字幕条 HUD 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个锐利精准、演播室级真实的广播下三分之一字幕 HUD 演播室，预载 '[PACKAGE_NAME]'（'[OVERLAY_COUNT]'、'[EXPORT_SPEC]'）。设计风格仿照真实的广播电视切换台与 Chyron 控制台（`#0C0E13` 控制室深石墨色、`#161922` 切换台按钮组、绯红色 `#EF4444` ON-AIR 播出指示灯、翠绿色 `#10B981` 预览总线点缀）：(1) **6 个独立动画播出叠加层（Canvas2D 60fps 状态机）**——每个都通过 `IN → HOLD → OUT` 裁剪式揭示遮罩、滑动强调条和清晰错落文字流畅触发：`[1] Speaker Lower-Third`（姓名、头衔、直播标签胶囊与垂直强调扫光）、`[2] Scrolling Ticker Ribbon`（带分类标签胶囊的平滑跑马灯突发/更新头条）、`[3] Full-Impact Chapter Slate`（居中的几何擦除章节编号与标题）、`[4] Split Metric Comparison Card`（双栏动画数据对决卡）、`[5] Corner Social Handle & Topic Pill`（紧凑的右上角动画标注角标）、以及 `[6] End-Screen Next Episode & Subscribe Card`（带边框的双窗口片尾卡）；(2) **4 套协调统一的广播图形包**（`Swiss Editorial News`、`Minimalist Documentary`、`Esports Cyber HUD`、`Financial Market Desk`），同时改变全部 6 个叠加层的字体排版、强调条、边角斜切与动画时序；(3) **4 种合成预览模式**——`Simulated Studio Feed`（微妙的柔光建筑演播室散景画布，让叠加层在加载时即刻显得真实！）、`Chroma-Key Green (#00B140)`、`Chroma-Key Blue (#0047BB)` 以及用于检查透明度的 `Alpha Checkerboard`；(4) **实时导播提示台与自动化 16s 演示序列**——点击任意切换台按键（或按 `1–6` 键）即可实时触发/收回叠加层，并伴随发光的红色 `ON AIR` 播出指示灯；或者按下 `Play Cue Show` 运行一段精致的 16 秒自动化序列，流畅演示每一个叠加层！包含微妙的程序化 Web Audio 广播转场呼啸声与指示灯提示音；(5) **实时文案与强调色自定义**——编辑演讲者姓名、头衔、跑马灯文字、章节标题、社交账号、品牌色、缩放比例以及安全区边距参考线（`Title Safe / Action Safe` 切换）；以及 (6) **真正的离线导出**——真实的 `MediaRecorder` `.webm` 录制（若已选择则自动切换为 Chroma-Key Green，可直接拖入 Premiere/Resolve/Final Cut！）、2x 透明 PNG 叠加层快照，以及一个**独立自包含 HTML 叠加层导出**（单个 `.html` 文件，可直接放入直播浏览器源！）。

- 受众：视频剪辑师、YouTube 创作者、直播主播、播客制作人和企业网络研讨会团队。
- 目标：提供一个真实、即刻可用的广播动态图形控制台，让用户一键触发丝滑的下三分之一字幕，并导出真实的色键 WebM 片段或独立 HTML 叠加层。
- 基调：权威的广播控制室：精准的指示灯、丝滑的遮罩式字体擦除、零业余杂乱感。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置（Setup）：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/broadcast/ 下架构 14+ 个模块化 TypeScript 文件（types.ts、easing.ts 广播级遮罩滑动/裁剪曲线、backdrops.ts 模拟演播室散景画面 + 色度绿/蓝（Chroma Green/Blue）+ Alpha 棋盘格（Alpha Checker）+ 安全区（Safe-Zone）参考线、packages.ts 4 套不同的视觉设计系统、overlays.ts 全部 6 个 IN/HOLD/OUT 动画叠加层渲染器，基于 60fps Canvas2D、switcherEngine.ts 实时多叠加层状态机 + 16s 自动化提示时间线）、src/audio/（stingerAudio.ts 使用 Web Audio 的清脆广播嗖声与提示音，带 MediaStreamDestination）、src/exporters/（webmExporter.ts + standaloneHtmlExporter.ts，生成一个可用的、自包含的透明 HTML 下三分之一字幕条文件！）以及 src/components/（TopBar.tsx、ProgramMonitor.tsx、SwitcherDeck.tsx、CopyInspector.tsx、ExportModal.tsx）。
  - 打开时立即显示模拟的温暖建筑演播室散景画面，并且叠加层 [1] Speaker Lower-Third + 叠加层 [2] Live Ticker + 叠加层 [5] Corner Topic Bug 已干净地处于 ON AIR 状态，使首次加载的 QA 截图看起来像高预算的广播控制监视器！
  - 在 Playwright 中验证全部 6 个叠加层、热键 1–6、全部 4 个图形包、全部 4 个色度/演播室背景、安全区（Safe-Zone）开关、自动化 16s Cue Show，以及 WebM/PNG/HTML 导出在 1440x900、1920x1080 和 390x844 移动端下的表现。

## 变量
- [STUDIO_NAME] — 广播工具名称（默认："ChyronOS"）。虚构的广播图形工具名称
- [PACKAGE_NAME] — 默认图形包（默认："Swiss Editorial · Live Overlay Deck"）。当前广播风格标签
- [OVERLAY_COUNT] — 叠加通道徽章（默认："6 On-Air Graphics · Hotkeys 1–6"）。通道数量摘要
- [EXPORT_SPEC] — 导出格式徽章（默认："Chroma WebM + Standalone HTML"）。输出格式摘要
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/broadcast-lower-third-hud-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/broadcast-lower-third-hud-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
