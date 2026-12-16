> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Kinetic Flash 宣传视频工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个极具冲击力、超精致的 Keynote 快切动态促销视频工作室，预载 '[CAMPAIGN_NAME]'（'[DEFAULT_BPM]'、'[ASPECT_LABEL]'）。风格如同锋利无比的瑞士影院剪辑台（`#0E0F12` 深色调色控制台、`#17191E` 时间线甲板、画布舞台内鲜明的 `#FFFFFF` / `#0A0A0C` / `#FF3B1F` 朱红频闪画框），它运行一个真正的 60fps HTML5 Canvas2D 动态图形渲染器，并搭配程序化 Web Audio 节拍合成器：(1) **12 场景节拍锁定快切导演** — 预载 5 个完整商业发布活动（旗舰钛金属硬件、AI Agent OS 发布、极简金融科技卡、工业设计工具、电动性能轿跑），其中每个场景（0.8s–2.2s，精确为 1/2/4 音乐拍点的整数倍！）渲染出锐利清晰的动态字体、几何图形母题（动画圆形计数器、光学网格扫掠、极简设备轮廓、扫掠光束、巨大粗体动态文字 `DON'T BLINK / PURE TITANIUM / 0.4ms LATENCY / BUILT FOR SPEED`），并带有清晰的方向性运动模糊与弹簧过冲曲线；(2) **8 种标志性高速转场**（`Whip-Pan`、`Strobe-Invert`、`Iris-Circle Wipe`、`Split-Curtain`、`Spring-Slam Zoom`、`Shutter-Slice`、`Diagonal Sweep`、`Kinetic Type Morph`）；(3) **程序化 Web Audio 节拍与冲击引擎** — 生成清脆极简的 Keynote 打击乐（紧实的闷音边击、利落的响指、强拍上的有力底鼓、滤波噪声转场呼啸、上升的紧张感低音膨胀），与 BPM（`100–156 BPM`）及视觉剪切标记采样级精确同步，并带有实时波形条与静音开关；(4) **交互式多轨场景与节拍时间线** — 在 `00:00.00 → 00:18.00` 之间无缝拖动，点击任意场景块即可编辑标题、副标签、视觉母题、主题极性（`Pure White / Pitch Black / Vermilion Accent / Cobalt Flash`）、节拍时长（`1–4 beats`）和转场样式，可重排/复制/添加/删除场景，并支持 50 步撤销/重做；(5) **即时宽高比重排**（`16:9 Keynote`、`9:16 Reels/Shorts`、`1:1 Feed`）干净地重新构图每个动态画面而不裁切；以及 (6) **真正的离线视频与素材导出** — 真实的 `canvas.captureStream(60)` + Web Audio `MediaStreamDestination` **`MediaRecorder` `.webm` 视频导出器**，带有实时编码进度模态框（将 60fps 视觉画面与同步打击乐音频一并捕获为可播放的 `.webm` 下载！），外加 2x 高 DPI 关键帧 `.png`、故事板联系表 `.png`，以及 JSON 项目保存/加载。

- 受众：初创公司创始人、产品营销人员、动态设计师、独立创作者和创意机构，用于发布病毒式产品发布视频。
- 目标：交付一个即刻令人上瘾、广播级水准的动态快切视频工作室，访客点击播放，感受锐利的节拍同步视觉冲击，编辑自己的产品名称，并在数秒内导出一支真正的 WebM 发布广告。
- 基调：标志性极简 Keynote 影院：残酷的字体纪律、炽烈的节奏、高对比度的鲜明黑/白/朱红冲击。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500)，并在 Canvas 渲染前 await document.fonts.ready。
  - 在 src/engine/ 下构建 14+ 个模块化 TypeScript 文件（flashTypes.ts、easing.ts 的 spring/quint/overshoot 曲线、sceneRenderer.ts 清晰高 DPI Canvas2D 动态排版与几何图案渲染器，包含 8 种视觉布局图案——Giant Word Slam、Split Counter Metric、Concentric Rings Pulse、Minimal Hardware Silhouette、Rapid Word Cascade、Grid Strobe Matrix、Kinetic Pill Stack、Clean Closer Mark，transitions.ts 实现全部 8 种真正的像素/裁剪/变换 GPU 平滑 Canvas2D 过渡，beatAudio.ts 程序化 Web Audio 打击乐/whoosh/riser 引擎，同时支持实时播放和 MediaStreamDestination 捕获，videoExporter.ts 真实 MediaRecorder .webm 渲染器，带实时进度和优雅降级），src/presets/（campaigns.ts 包含 5 个完整的 10–12 场景发布脚本，使用零真实品牌名称或日历日期），src/store/（studioStore.ts 带 50 步撤销/重做和 localStorage），src/components/（TopBar.tsx、CinemaStage.tsx、BeatTimeline.tsx、SceneInspector.tsx、ExportModal.tsx），以及 src/exporters/（exportAssets.ts）。
  - 打开时预擦洗到一个戏剧性、大胆的主视觉帧（例如场景 3 '0.4ms · PURE TITANIUM'，高对比度鲜明排版配几何环形运动线）并且平滑自动预览或准备播放，使首屏 QA 截图看起来像标志性的主题演讲静帧！
  - 确保 AudioContext 在用户手势前永不抛出异常；在点击播放时干净地启动音频，并在时间线上视觉脉冲节拍波形条。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨全部 5 个发布活动、16:9/9:16/1:1 宽高比切换、场景文案/过渡编辑、播放/擦洗传输和导出模态框进行彻底验证，零控制台错误。

## 变量
- [BRAND] — 视频工作室名称（默认："KinoCut"）。虚构的动态视频工具名称
- [CAMPAIGN_NAME] — 默认发布短片（默认："Aura One — 18s Keynote Flash"）。初始加载的闪切广告脚本
- [DEFAULT_BPM] — 节奏徽章标签（默认："132 BPM · Beat-Locked"）。音乐节拍速度标记
- [ASPECT_LABEL] — 画幅比例徽章（默认："16:9 · 9:16 · 1:1"）。支持的社交媒体画幅比例标签
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/kinetic-flash-promo-video-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/kinetic-flash-promo-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
