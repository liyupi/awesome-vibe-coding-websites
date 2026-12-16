> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 活体厚涂画廊电影工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个令人难忘、博物馆级的 Three.js + WebGL2 活态厚涂画廊电影工作室，呈现 '[EXHIBITION_TITLE]'（'[DURATION_LABEL]'，'[CURATOR_TAG]'）。布置一间灯光昏暗的建筑式博物馆展厅（`#090A0E` 深暗房氛围、温暖的博物馆轨道聚光灯池 `#F7D794`、带纹理的板模混凝土画廊墙面与微微反光的打蜡混凝土地面、极简画廊长凳、黄铜地面隔离柱，以及一位优雅的剪影观者正在欣赏画作）：(1) **自定义 GLSL 活态厚涂着色器画布** —— 一幅巨大的华丽青铜木框画布（`4.8m × 3.2m`），运行实时程序化多层厚涂片元着色器，渲染出有方向性的厚重油画笔触、卷曲的夜之漩涡、温暖发光的月牙光球、起伏的脊线，以及细微脊线高光，以 60fps 持续轻柔旋转与呼吸；(2) **发光粒子溢散物理** —— 数百个发光的金色、钴蓝色与珠光色星光微粒从画作平面上明亮的厚涂脊峰有机脱离，在 3D 空间中向前卷曲越过画框斜面，随柔和气流向下飘移，并带着镜面般的倒影轻柔汇聚在昏暗的画廊地面上；(3) **5 幅原创活态画作**（`Nocturne Swirl`、`Crimson Harbor Dusk`、`Gilded Alpine Storm`、`Emerald Lily Lagoon`、`Amber Wheat Horizon`），各具不同的 GLSL 漩涡拓扑、色彩调色板与粒子色调；(4) **自动化 18s 博物馆镜头编排** —— 可交互拖动的时间轴（`00:00 → 00:18`）平滑过渡经过 4 个导演镜头（`00:00 Wide Gallery Approach`、`00:05 Impasto Relief Macro Pan`、`00:10 Starlight Spill Side-Tracking`、`00:14 Grand Contemplative Pullback`），暂停时还可通过 OrbitControls 自由检视；(5) **程序化古典钢琴琶音合成器** —— 温暖的 Web Audio 毛毡琴槌原声钢琴和弦与轻柔闪烁混响，针对每幅画作的情绪量身定制，带静音/音量控制；以及 (6) **真正的离线视频与帧导出** —— `canvas.captureStream(60)` + Web Audio `MediaRecorder` `.webm` 展览影片导出器，带进度环，外加 2x 画廊静帧 `.png` 与 JSON 场景状态导出。

- 受众：艺术总监、博物馆展览团队、体验设计师、创意编程者，以及音乐视觉创作者。
- 目标：打造一个情感上极具冲击力的博物馆暗房 3D 绘画电影工作室，加载瞬间即如获奖画廊装置，并能导出真正的 WebM 影院片段。
- 基调：虔诚、发光的纯艺术电影感：深邃的建筑式静谧，被发光的厚涂温暖与飘移的星光所刺破。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/scene/ 下构建 14+ 个模块化 TypeScript 文件（impastoShader.ts：丰富的程序化 GLSL 卷曲流动厚涂颜料着色器，带浮雕光照和 5 种画作调色板；galleryRoom.ts：建筑混凝土墙面/地面的程序化法线+粗糙度纹理、轨道灯、博物馆长椅、黄铜画框和观者剪影；spillParticles.ts：3D GPU 粒子系统，粒子从画作脱离进入房间空气和地面水池；cameraDirector.ts：18s 平滑样条推轨关键帧 + OrbitControls 交接；galleryEngine.ts：Three.js 生命周期和 preserveDrawingBuffer）、src/audio/（pianoSynth.ts：程序化温暖毡音钢琴 Web Audio 琶音器，带 MediaStreamDestination）、src/exporters/（webmExporter.ts）、src/presets/（paintings.ts）以及 src/components/（TopBar.tsx、GalleryViewport.tsx、TimelineDeck.tsx、CuratorDrawer.tsx、ExportModal.tsx）。
  - 在 t=3.2s 时以令人难忘的主视觉博物馆构图预先合成打开，被照亮的 Nocturne Swirl 厚涂画布在建筑混凝土和已经倾泻到地面的金色粒子映衬下醒目发光，并运行轻柔的实时动画。
  - 在 Playwright 中验证 WebGL 渲染、优雅降级、在 1440x900、1920x1080、390x844 移动端、全部 5 个画作世界、时间轴拖动和导出模态框下零控制台错误。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：“PleinFrame”）。虚构的艺术电影工作室名称
- [EXHIBITION_TITLE] — 默认展览标题（默认：“Nocturne Swirl · Gallery Room IV”）。初始艺术作品的展览标签
- [DURATION_LABEL] — 影片时长徽章（默认：“18s Gallery Dolly · 60fps”）。影片序列规格
- [CURATOR_TAG] — 策展人副标题（默认：“Living Impasto Cinema”）。简短描述标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/living-impasto-gallery-film-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/living-impasto-gallery-film-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
