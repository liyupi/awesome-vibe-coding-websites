> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 移动应用竖屏推广工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个极其精致、以转化为核心的移动应用竖屏宣传工作室，预置虚构的旗舰应用 '[APP_NAME]'（'[APP_TAGLINE]'、'[FORMAT_SPEC]'）。风格仿照清爽的斯堪的纳维亚创意制作工具（`#0F1117` 利落的深色工作室外壳，搭配温暖的磨砂玻璃检查器面板，中央展示发光的鲜艳竖屏与宽屏宣传画布）：(1) **5 套完整的程序化移动应用展示套件（零外部图片！）** — `Solis Pay`（现代多币种财富与卡片应用，带动画余额环、实时消费迷你折线图、金属虚拟卡、即时转账胶囊按钮）、`Tempo Flow`（动态 AI 训练与恢复环形教练，带心率曲线与训练卡片）、`Atlas Trip`（极简登机牌、登机口时间线与实时地图定位卡片）、`Echo Note`（语音转摘要工作区，带动画音频条与结构化行动清单）、以及 `Botanica Home`（智能环境恒温器旋钮与灯光场景磁贴）— 每个屏幕都以 2x DPI 清晰实时渲染，直接置于逼真的斜边钛金属手机边框内，带灵动岛胶囊、柔和逼真的工作室投影，以及细微的动态屏幕反光；(2) **6 个动态编排的广告场景（00:00 → 00:15）** — `Scene 1: Hero 3D Tilt Reveal`、`Scene 2: Three-Phone Fan-Out Stack`、`Scene 3: Floating Live Notification Burst`（玻璃通知横幅以弹簧回弹效果平滑地从边框弹出！）、`Scene 4: 1.8x Feature Spotlight Zoom`（放大交互式仪表盘卡片）、`Scene 5: Diagonal Light-to-Dark Theme Sweep`、以及 `Scene 6: Brand Mark & Download CTA Closer`；(3) **实时品牌、硬件与场景编辑器** — 编辑 App Name、Scene Headlines、Subtitles、Primary Accent Hue、Hardware Finish（`Natural Titanium`、`Obsidian Matte`、`Alpine Copper`、`Ceramic Silver`）、Studio Backdrop（`Soft Daylight Gradient`、`Obsidian Mesh`、`Warm Editorial Sand`、`Cobalt Glow`），并重新排序/开关场景；(4) **即时 `9:16 Vertical Reels` ↔ `16:9 Widescreen Showcase` 重排** — 为竖屏移动广告与横屏发布页干净地重新编排手机缩放、多手机铺展与动态字体；(5) **触感 Web Audio 宣传音效设计** — 利落的嗖嗖转场、玻璃通知弹出提示音、细微的超低频节奏脉冲，以及明亮的收尾和弦（带 Mute 开关）；以及 (6) **真实离线导出** — 真正的 `MediaRecorder` `.webm` 宣传预告片（带同步音频！）、2x 高 DPI App Store 特色图 `.png`，以及 JSON 项目导出。

- 受众：独立移动应用创始人、产品营销人员、UI/UX 设计师与创意机构。
- 目标：让访客立即看到，他们能多么轻松地把一个移动应用概念变成工作室级的 9:16 或 16:9 发布广告，并导出真实的 WebM 文件。
- 基调：高转化的旗舰产品营销：闪亮的硬件工艺、清晰的动画 UI 屏幕、动感的现代能量。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置（Setup）：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans（500、600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/promo/ 下架构 14+ 个模块化 TypeScript 文件（phoneDevice.ts 逼真的 Canvas2D 钛金属智能手机机身，带动态边框反光、反射与阴影；appScreens.ts 5 个不同的高 DPI 实时动画程序化移动 UI 屏幕渲染器；scenes.ts 6 个编排好的相机/多手机/通知/暗色扫过场景引擎；promoDirector.ts 60fps 时间轴与 9:16/16:9 自适应合成器）、src/audio/（promoAudio.ts Web Audio 嗖声、玻璃爆裂声与 sub-groove 合成器，带 MediaStreamDestination）、src/presets/（appKits.ts 5 套完整原创应用套件）、src/exporters/（webmExporter.ts）以及 src/components/（TopBar.tsx、PromoStage.tsx、SceneList.tsx、AppInspector.tsx、PromoTimeline.tsx、ExportModal.tsx）。
  - 打开时预置到 Scene 3 / Scene 2 高亮帧（例如在时尚的 16:9 展示中 t=4.8s，或在中心锐利取景的 9:16 竖屏中），显示戏剧性倾斜的钛金属手机 + 扇形展开的次级卡片 + 悬浮的半透明通知胶囊 + 锐利动感的标题，让主视觉截图看起来像真正的商业广告！
  - 在 Playwright 中验证所有 5 套应用套件、所有 6 个场景、所有 4 种硬件饰面、9:16 ↔ 16:9 切换、内联标题编辑、播放/拖动传输以及导出模态框，覆盖 1440x900、1920x1080 和 390x844 移动端。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认："ReelMock"）。虚构的移动推广工作室名称
- [APP_NAME] — 默认展示应用（默认："Solis Pay"）。虚构的移动应用名称
- [APP_TAGLINE] — 默认应用标语（默认："Effortless Multi-Currency Treasury"）。简短的应用价值主张
- [FORMAT_SPEC] — 支持的视频格式（默认："9:16 Reels · 16:9 Trailer"）。宽高比规格标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/mobile-app-vertical-promo-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mobile-app-vertical-promo-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
