> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# SaaS 产品演示视频制作器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超高转化率、丝滑流畅的 SaaS 产品导览与智能缩放视频工作室，预载 '[DEMO_TITLE]'，展示 '[PRODUCT_NAME]'（'[EXPORT_SPEC]'）。采用利落的深色创作者工作室石板色调（`#0F1117` 编辑台、`#171B24` 时间线/检查器），环绕一个明亮的高 DPI Canvas2D 商业舞台，复刻让 SaaS 发布视频走红的精确视觉打磨：(1) **丝滑弹簧物理光标与智能 2.2× 缩放平移相机引擎** — 模拟真实弹簧阻尼光标速度（`stiffness`、`damping`），清晰的高 DPI 箭头/指针光标带柔和投影，扩散的同心点击涟漪环，平滑的 `1.0× → 2.3×` 光学相机缩放平移，平滑跟随被点击的 UI 目标，带有微妙的景深背景模糊与微妙 3D 倾斜透视（`0°–12°`），环绕一个柔和阴影的浮动应用窗口框架；(2) **4 个实时动画 SaaS UI 演示场景 + 自定义截图上传** — 每个内置场景在 Canvas 上渲染真实清晰的多状态产品 UI，其元素在自动光标点击时 ACTUALLY 响应（`1. AI Command Bar & Instant Workflow Generation`、`2. SaaS Revenue & Retention Analytics Filter`、`3. Multi-Step Pricing & Checkout Conversion`、`4. Zero-Downtime Cloud Deploy Pipeline`），外加一个即时 **Upload Your Own Product Screenshot** 按钮，让创始人上传任意本地 PNG/JPG 并直接在画布上点击以放置自定义光标与缩放平移焦点！；(3) **精选工作室背景与窗口框架** — 8 个华丽的程序化工作室背景（Warm Paper Linen、Nordic Dawn Mesh、Obsidian Ceramic、Cobalt Horizon、Terracotta Studio、Emerald Slate、Minimal White、Soft Architectural Grid）+ 可编辑的窗口内边距、圆角半径（`0–24px`）、投影强度、浏览器外框（`Minimal Dots / Clean Frameless / Address Bar`），以及与每个章节同步的动画下三分之一功能字幕胶囊！；(4) **同步程序化 Web Audio 拟音** — 每个路径点点击时清脆的机械鼠标点击声、缩放进出过渡时轻柔的柔和空气呼啸声，以及可选的柔和极简和弦铺底（可切换静音，直接捕获到导出的 WebM 视频中！）；(5) **交互式多轨缩放与光标时间线** — 在 `00:00 → 00:16` 范围内点击/拖动缩放块（`1.0x–2.5x`）、光标点击关键帧和功能字幕片段，切换 `16:9` / `9:16` / `1:1` 宽高比，50 步撤销/重做；以及 (6) **真正的离线导出** — 真实的 `MediaRecorder` **60fps `.webm` 视频捕获**，带实时编码进度模态框，外加 2x 高 DPI 宣传静帧 `.png` 和 JSON 项目保存/加载。

- 受众：独立黑客、SaaS 创始人、产品营销人员、开发者布道师和发布机构。
- 目标：构建终极的基于浏览器的 SaaS 演示视频制作器，在第一帧即时展示丝滑的智能缩放光标编排，并让创始人导出病毒式传播的 WebM 发布片段。
- 基调：锐利现代的创作者工作室：超干净的视觉工艺、触感十足的运动打磨、零冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 13+ 个模块化 TypeScript 文件（demoTypes.ts、springCamera.ts 为光标 XY 提供真正的临界阻尼弹簧插值、相机缩放比例与平移中心、点击涟漪发射器与运动模糊拖尾、mockUiCanvas.ts 为全部 4 个动画交互式 SaaS 产品应用提供清晰的矢量 Canvas2D 渲染器，其 UI 状态在被虚拟光标点击时平滑过渡——例如命令面板打开、提示词逐字符输入、工作流卡片动画进入、收入图表柱状跳动！、backdropRenderer.ts 8 个茂盛的程序化工作室背景与逼真的多层窗口阴影、foleyAudio.ts Web Audio 清晰的点击/按键/嗖声合成器、webmRecorder.ts MediaRecorder 60fps 画布 + 音频捕获）、src/presets/（demos.ts 包含 4 个完整的 16s 发布演示）、src/store/（demoStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、DemoCinemaStage.tsx、ZoomTimeline.tsx、StyleKeyframeInspector.tsx、ExportModal.tsx）以及 src/exporters/（exportDemo.ts）。
  - 打开时预先定位到一个动态放大的瞬间（`t = 5.4s`、`1.65x` 平滑相机聚焦于悬浮阳光边框 SaaS 窗口内打开的 AI Command Bar，清晰光标正处于点击涟漪中，底部有一个时尚的字幕胶囊 'Instant command workflows in one click'），让第一帧就充满商业发布级的精致感！
  - 支持在舞台上交互式点击，直接在任何内置 mockup 或上传的截图上添加/重新定位 Cursor + Zoom Target 关键帧。
  - 在 Playwright 中以 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下，对全部 4 个 SaaS 演示、背景切换、缩放关键帧编辑、播放/拖动传输、16:9/9:16 宽高比切换以及导出模态框进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 演示工作室名称（默认："GlideCut"）。虚构的 SaaS 视频工作室名称
- [DEMO_TITLE] — 默认演示预设（默认："AI Command Flow — 16s Demo"）。初始加载的 SaaS 演示标题
- [PRODUCT_NAME] — 展示的 SaaS 应用名称（默认："PulseFlow Workspace"）。在动画 SaaS UI 内显示的应用名称
- [EXPORT_SPEC] — 视频导出规格徽章（默认："60fps · Smart Zoom WebM"）。输出格式徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/saas-product-walkthrough-video-maker（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/saas-product-walkthrough-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
