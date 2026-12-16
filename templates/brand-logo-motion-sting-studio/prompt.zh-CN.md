> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 品牌标志动态演绎工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个极致精炼的品牌标志动态演绎工作室（Brand Logo Motion Sting Studio），预置虚构的旗舰标志 '[DEMO_BRAND]'（'[DEMO_TAGLINE]'、'[STING_COUNT]'）。风格仿照瑞士暗房品牌动态套件（`#0B0C10` 深哑光黑曜石、`#15171E` 控制台面板、明亮银香槟色 `#E2C98F` 与纯白高光）：(1) **8 款标志性广播级标志揭示引擎，基于 60fps Canvas2D** — `Optical Lens Sweep`（变形宽银幕式金白色光晕扫过深色哑光金属，雕刻出徽标与加宽字距的文字标识）、`Liquid Ink Wipe`（有机高对比度流体 metaball/波浪遮罩，揭示鲜明的编辑风格字体）、`Swiss Kinetic Grid`（建筑感细线相交、吸附边界框，并将徽标 + 文字标识滑入到位）、`3D Metallic Extrude`（分层伪 3D 旋转金属徽标倒角压平，伴随清晰镜面边缘闪光）、`Airport Split-Flap`（触感机械翻页片快速循环，最终锁定品牌名称）、`Broadcast Glitch Lock`（RGB 色度通道分离、扫描切片与紧密磁吸锁定）、`Geometric Origami Fold`（多面三角多边形平面展开形成徽标）、以及 `Precision Vector Line-Draw`（动画细线描边蓝图勾勒徽标，再以发光墨水填充）；(2) **实时品牌识别定制器** — 编辑品牌文字标识（Brand Wordmark）、标语（Tagline）、字距（Letter Tracking），从 **12 款定制几何矢量徽标** 中选择（Compass Star、Mobius Ribbon、Prism Aperture、Architectural Arch、Orbital Rings、Monolith Cube、Wave Crest、Hex Core、Horizon Sun、Kinetic Slash、Diamond Grid、Acoustic Fork），或将本地 PNG/SVG 标志干净地上传至画布，另有 5 套精选品牌套件（`Kestrel Optics`、`Solis Architecture`、`Vektor Labs`、`Aurelia Atelier`、`Norden Audio`）；(3) **5 种工作室表面质感**（`Obsidian Glass`、`Swiss Alabaster`、`Deep Cobalt`、`Warm Champagne`、`Alpha Checker / Chroma Green`，用于 NLE 合成！）；(4) **程序化 Web Audio 声音标志合成器** — 5 段定制音频演绎（`Harmonic Glass Bloom`、`Cinema Sub-Impact`、`Warm Synth Triad`、`Tactile Mechanical Clicks`、`Crisp Optical Shimmer`），动态定时以在视觉锁定时刻精准达到峰值；(5) **交互式 3s–8s 动态时间轴与 16:9 / 1:1 / 9:16 宽高比重排** — 可拖动查看演绎的任意毫秒，检查 Intro / Reveal / Lock-up / Hold 阶段标记，切换循环（Loop）；以及 (6) **真正的离线导出** — 真实 `MediaRecorder` `.webm` 视频（画面 + 声音标志！）、2x 高 DPI 锁定画面 `.png`，以及 JSON 演绎预设导出。

- 受众：品牌设计师、初创公司创始人、YouTube 创作者、创意机构和视频剪辑师。
- 目标：让任何人都能在 30 秒内制作并导出一段广播级动画品牌开场，拥有令人惊叹的视觉打磨与真实的声音标志音频。
- 基调：高工艺广播级识别工作室：外科手术般的光学精度、从容的留白、无可否认的奢华质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/syne（600、700、800）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/motion/（emblems.ts 12 个清晰的程序化矢量徽标，绘制到 Canvas2D 上并支持描边进度，reveals.ts 全部 8 个多阶段广播编排渲染器，surfaces.ts 5 个工作室背景，包括微妙的颗粒和色度键/alpha 棋盘格，stingEngine.ts 60fps 高 DPI 播放和宽高比管理器）、src/audio/（sonicLogo.ts 5 个程序化 Web Audio 声音刺，带 MediaStreamDestination）、src/presets/（brandKits.ts 5 个完整的原创品牌套件）、src/exporters/（webmExporter.ts）和 src/components/（TopBar.tsx、StingStage.tsx、BrandInspector.tsx、RevealGrid.tsx、StingTimeline.tsx、ExportModal.tsx）中构建 14+ 个模块化 TypeScript 文件。
  - 打开时预先擦洗到标志性锁定高潮时刻（5.0s 中的 t=2.85s），此时徽标和 KESTREL 字标在深黑曜石玻璃上闪耀着清晰的变形镜头光晕扫过，确保一个令人难忘的主视觉 QA 帧！
  - 在 Playwright 中跨 1440x900、1920x1080 和 390x844 移动端验证全部 8 个揭示、全部 12 个徽标、自定义图像上传处理、全部 5 个表面、16:9/1:1/9:16 模式、声音音频触发和导出模态框。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认："StingLab"）。虚构的 logo 短动效工作室名称
- [DEMO_BRAND] — 默认 logo 字标（默认："KESTREL"）。画布中展示的虚构品牌名称
- [DEMO_TAGLINE] — 默认 logo 标语（默认："PRECISION OPTICAL INSTRUMENTS"）。字标下方的简短副标签
- [STING_COUNT] — 编排徽章（默认："8 Broadcast Reveals · 3–8s"）。揭示数量摘要
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/brand-logo-motion-sting-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/brand-logo-motion-sting-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
