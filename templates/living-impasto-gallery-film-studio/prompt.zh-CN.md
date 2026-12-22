> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 流动厚涂画廊电影工作室

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一座令人难忘、美术馆级水准的 Three.js + WebGL2 流动厚涂画廊电影工作室，呈现「[EXHIBITION_TITLE]」（「[DURATION_LABEL]」，「[CURATOR_TAG]」）。搭建一座幽暗静谧的建筑感美术馆展厅（`#090A0E` 深邃暗房氛围、温暖美术馆轨道射灯光晕 `#F7D794`、细腻木模清水混凝土展墙与微反光打蜡混凝土地面、极简画廊长凳、黄铜地面护栏立柱，以及一位静静凝望画作的优雅观展者剪影）：（1）**定制 GLSL 流动厚涂着色器画布**——一幅宏伟的青铜木雕画框巨幅油画（`4.8m × 3.2m`），运行实时程序化多层厚涂片元着色器，绘制富有方向感的浓稠油画笔触、盘旋的暗夜漩涡、温暖发光的新月光球、起伏颜料山脊与微脊高光反射，以 60fps 持续轻柔涡旋与呼吸；（2）**发光星尘粒子溢出物理系统**——数百颗发光的金色、钴蓝与珠光星尘微粒从画布明亮的厚涂颜料峰顶自然剥离，越过画框斜角向 3D 展厅空间卷曲溢出，在轻柔气流中缓缓飘落，并在深色画廊地面轻盈聚拢成宛如镜面般倒映的光池；（3）**5 幅原创流动油画作品**（`夜曲漩涡`、`绯红港湾暮色`、`鎏金高山风暴`、`翡翠睡莲泻湖`、`琥珀麦田地平线`），各具独特的 GLSL 涡流拓扑结构、油彩调色板与溢出粒子色调；（4）**自动化 18 秒美术馆轨道运镜编排**——可交互拖拽时间轴（`00:00 → 00:18`），流畅衔接 4 个导演机位镜头（`00:00 广角展厅缓推`、`00:05 厚涂肌理微距横移`、`00:10 星尘溢出侧面跟拍`、`00:14 宏大沉思拉远`），暂停时支持 OrbitControls 自由环绕鉴赏；（5）**程序化古典钢琴琶音合成器**——基于 Web Audio 实时合成温暖毛毡击弦原声钢琴和弦与轻柔星芒混响，贴合每幅画作的独特情绪，并配备静音与音量控制；（6）**真实离线视频与静帧导出**——通过 `canvas.captureStream(60)` 结合 Web Audio `MediaRecorder` 导出 `.webm` 展览短片（带录制进度环），同时支持 2 倍高清画廊静帧 `.png` 与 JSON 场景状态导出。

- 目标受众：艺术总监、美术馆策展团队、沉浸式体验设计师、创意程序员以及音乐视觉创作者。
- 目标：打造一座情感直击人心的美术馆暗房 3D 动态画作电影工作室，加载即呈现屡获殊荣的当代艺廊装置气场，并能一键导出真实 WebM 电影短片。
- 调性：庄重虔诚、光影流转的纯艺电影感：深邃建筑静谧之中，流淌着厚涂颜料的温润光华与飘散星尘。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 架构 14 个以上模块化 TypeScript 文件，分布于 src/scene/（impastoShader.ts 丰富的程序化 GLSL 旋度场厚涂颜料着色器，含浮雕光照与 5 套画作色板；galleryRoom.ts 建筑感混凝土墙面/地面程序化法线+粗糙度贴图、轨道射灯、展厅长凳、黄铜画框与观展剪影；spillParticles.ts 从画布剥离飘入展厅空气并落于地面光池的 3D GPU 粒子系统；cameraDirector.ts 18 秒平滑样条推轨关键帧与 OrbitControls 无缝交接；galleryEngine.ts Three.js 生命周期与 preserveDrawingBuffer 管理）、src/audio/（pianoSynth.ts 基于 Web Audio 与 MediaStreamDestination 的温暖毛毡钢琴琶音合成器）、src/exporters/（webmExporter.ts）、src/presets/（paintings.ts）以及 src/components/（TopBar.tsx、GalleryViewport.tsx、TimelineDeck.tsx、CuratorDrawer.tsx、ExportModal.tsx）。
  - 首屏打开即预设构图于令人屏息的经典展厅机位（t=3.2s），受光充沛的「夜曲漩涡」厚涂巨画在建筑清水混凝土墙面上熠熠生辉，金色星尘粒子已如瀑倾泻至展厅地面，并伴随轻柔实时流动动画。
  - 在 Playwright 中针对 1440x900、1920x1080 及 390x844 移动端视口，验证 WebGL 渲染、优雅降级兜底、零控制台报错、全部 5 座画作世界、时间轴拖拽及导出弹窗。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认：「旷野画框」）。虚构艺术电影工作室名
- [EXHIBITION_TITLE] — 默认展览标题（默认：「夜曲漩涡 · 第四展厅」）。初始画作展览标识
- [DURATION_LABEL] — 样片时长规格徽章（默认：「18 秒展厅推轨 · 60fps」）。影像序列规格
- [CURATOR_TAG] — 策展副标题（默认：「流动厚涂影像」）。精炼描述标签
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/living-impasto-gallery-film-studio（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写每一处标题、段落、标签与画面内容——保持相同的篇幅、语气与结构。布局、色彩、字体与动效则保持与说明一致。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/living-impasto-gallery-film-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
