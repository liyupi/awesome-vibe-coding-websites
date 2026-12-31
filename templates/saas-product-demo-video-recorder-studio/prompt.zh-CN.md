> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SaaS 产品演示视频录制工作室

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互保持不变。

## 简介
为 [BRAND] 构建一座高转化、零后端的浏览器端 SaaS 产品演示影棚与丝滑自动缩放视频工作室，核心演示项目为 [DEMO_PROJECT]。应用运行真正的 60fps 确定性 HTML5 Canvas 合成器，预置 4 套清晰的高分辨率程序化 SaaS 界面演示场景（数据分析仪表盘、AI 代码工作台、订阅账单结账页、移动端 CRM）并支持拖拽上传自定义 PNG/JPG 产品截图。用户既可在多轨道时间轴上，也可直接点击舞台编排弹簧缓动的自动缩放聚光关键帧，驱动带物理平滑轨迹与点击波纹冲击波的鼠标光标，自由调节细腻的 3D 透视窗口倾角、精致桌面窗口外壳、影棚质感背景以及 16:9 / 9:16 / 1:1 画幅，试听纯代码合成的 Web Audio 界面点击拟音，并完全在浏览器本地离线导出 60fps MediaRecorder `.webm` 视频或高清 2x PNG 封面帧。

- 目标受众：SaaS 创始人、独立开发者、产品营销团队、开发者工具团队以及制作发布宣传片、更新日志短片与功能特写演示的 UI 设计师。
- 核心目标：打开页面即刻进入暗色玻璃质感影棚工作台，并自动呈现丝滑缩放的产品演示镜头，让访客在数秒内感受触手可及的动效编排，并可一键定制和本地导出。
- 语气风格：电影感、精工细作、创作者工作台级技术质感与高对比视觉——宛如专为旗舰产品发布打造的现代动态调色台。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态部署在任意子路径下正常工作且零 sourcemap 产物。
  - 在 Tailwind 主题中配置设计令牌：黑曜石影棚底色 (#07090E)、磨砂碳素玻璃 (#111520)、钛白文字 (#F1F4FA)、冷岩灰雾 (#8B95AB)、电光青聚光强调 (#22D3EE)、影院琥珀珊瑚 (#F97316) 与渲染就绪翡翠绿 (#10B981)。
  - 直接在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）——零外部字体 CDN 请求。
  - 将全部工作室文案、变量默认值、背景配方、镜头编排模板、默认关键帧序列、模拟场景数据与快捷键提示集中维护在 `src/content.ts` 中。
  - 将影棚引擎清晰拆分为模块化 TypeScript 引擎：`src/studio/spring.ts`（确定性弹簧物理缓动曲线、Catmull-Rom 光标样条轨迹、速度倾斜角计算）、`src/studio/mockScenes.ts`（4 套 2x 高 DPI 程序化离屏 Canvas SaaS 界面渲染器，呈现逼真的虚构业务指标、语法高亮代码、结账流程与移动端 CRM 卡片）、`src/studio/compositor.ts`（确定性 60fps Canvas2D 合成渲染器，含动态网格/桌面背景、带玻璃镜面高光的 3D 透视窗口倾角、精致桌面窗口外壳、丝滑缩放聚光镜头与径向暗角、物理光标与双环点击波纹以及可开关的底部字幕条）、`src/studio/audioFoley.ts`（严格在用户首次交互后初始化的 Web Audio API 程序化触感点击、缩放呼啸与导出提示音合成器）以及 `src/studio/exporter.ts`（带编码器自动降级的离线 60fps MediaRecorder WebM `captureStream` 录制器 + 2x 高 DPI PNG 静帧导出器）。
  - 确保用户上传的自定义截图（通过文件选择或直接拖拽到舞台）均经由 `FileReader`/Image Data URL 加载到同源内存，保证 Canvas2D 的 WebM 与 2x PNG 导出绝不发生跨域污染或安全报错。
  - 确保 MediaRecorder WebM 导出优雅协商 MIME 类型（`video/webm;codecs=vp9`、`video/webm;codecs=vp8`、`video/webm`），并在从 `t=0` 到总时长完成一遍确定性完整播放采集时渲染非阻塞实时进度条，结束后干净恢复原播放状态。

## 变量
- [BRAND] — 工作室品牌名（默认值：「帧滑影棚」）。显示在顶部影棚控制台、预设配方卡片与页脚的虚构浏览器演示视频工作室品牌。
- [DEMO_PROJECT] — 当前演示项目名（默认值：「隼衡指标发布预告剪辑」）。显示在顶部栏与时间轴中的当前产品演示序列名称。
- [STUDIO_TAGLINE] — 工作室定位标语（默认值：「零后端 60fps 产品演示影棚」）。展示于工作室页脚与引擎特性区的凝练定位副标题。
- [DEFAULT_SCENE_URL] — 模拟窗口地址栏（默认值：「app.kestrelmetrics.io/telemetry」）。渲染在精致桌面窗口标题栏内的虚构 SaaS 产品网址。
- [EXPORT_FILENAME_PREFIX] — 导出文件名前缀（默认值：「frameglide-launch-demo」）。本地下载 `.webm` 视频与 2x `.png` 静帧时使用的文件名前缀。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/saas-product-demo-video-studio（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签与配图；布局、配色、字体与动效保持原规范不变。
将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续无需改动组件即可整体替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/saas-product-demo-video-recorder-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
