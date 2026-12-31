> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 大教堂管风琴声学实验室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程细节保持不变。

## 简介
为 `[BRAND]` 打造一座博物馆级全视口 Three.js 3D 宏伟建筑管风琴立面与多音栓实时 Web Audio 音乐厅声学实验室，核心乐器为气势恢宏的 `[ORGAN_OPUS]`。通过 Three.js 程序化雕刻 64 根以上渐变拉丝锡合金、抛光黄铜与鎏金橡木音管阵列，搭配拱顶大教堂剧场光影、带可点击 2 个八度演奏键盘的柔和照明木质演奏台、5 枚带实体推拉动画的机械音栓拉杆（Principal 8'、Flute 4'、Bourdon 16'、Trumpet 8'、Mixture IV）、随风压实时呼吸的楔形风箱、纯正多复音 Web Audio 加法音管合成器与程序化立体声大教堂卷积混响、沿每根发声 3D 音管内部升腾的发光气柱可视化、实时谐波频谱与 RT60 混响衰减曲线、内置自动演奏古典前奏曲，以及离线声学配音档案 PNG 海报导出与打印 PDF 功能。

- 受众：声学工程师、音乐学院演奏家、交互音频设计师、创意技术开发者，以及打造标志性交互式 3D 声场体验的高端文化场馆。
- 目标：交付一座令人叹为观止、响应流畅且零外部素材依赖的 3D 乐器与声学实验室，让访客瞬间感受到大教堂管风琴的建筑庄严感，亲手抽拉机械音栓、弹奏真实复音和弦或启动自动独奏，直观观赏 3D 音管随发光气柱层层点亮，探索不同声场混响与古典律制，并在浏览器离线导出专属声学配音档案。
- 语气：宏伟庄重、音乐厅级典藏奢华与严谨声学精密感并重——温润鎏金工艺与清晰实验室遥测平衡融合，拒绝廉价浮夸或拥挤堆砌。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，合理规划生产打包分块，确保 `dist/` 体积远低于 20 MB 且在任意静态子路径下稳定加载。
  - 将全部音乐厅名称、作品号、所在城市、基准音高、音栓定义（音高尺数、谐波比例、辉光配色、音管材质）、配音组合预设、内置独奏曲目音符序列、声学厅堂 RT60 预设、古典律制音分偏移表、相机预设与 3D 热点标注统一集中维护在单一文件 `src/content.ts` 中。
  - 所有字体仅通过 `src/main.tsx` 导入自托管包 `@fontsource/cinzel`（字重 500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600）——严禁任何远程 Google Fonts 外链。
  - 初始化 Three.js `WebGLRenderer` 时开启 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }`，像素比上限 `Math.min(window.devicePixelRatio, 2)`，启用 `THREE.ACESFilmicToneMapping`（`toneMappingExposure = 1.22`）、`THREE.SRGBColorSpace` 与 `PCFSoftShadowMap`。
  - 严禁使用依赖 `HalfFloatType` / `FloatType` 渲染目标的 `PMREMGenerator`、外部 `.hdr`/`.exr` 文件或易在无头 Chromium / SwiftShader 下产生黑屏的脆弱后处理泛光管线。使用安全的 8 位 `UnsignedByte` 程序化 `CanvasTexture` 反射贴图（`THREE.EquirectangularReflectionMapping`），结合校准的暖琥珀大教堂上射光、清冷高窗轮廓定向光（确保深色橡木琴壳与锡管在暗夜中殿背景前层次分明）、柔和顶部玫瑰窗补光及温暖演奏台谱架射灯，呈现剔透的拉丝锡管高光与鎏金木雕质感。
  - 全部表面微纹理均在离屏 HTML Canvas 上程序化绘制为 `THREE.CanvasTexture`：纵向拉丝斑锡音管纹理、径切深橡木木纹、鎏金浮雕饰条、镌刻象牙色音栓铭牌、演奏台羊皮纸乐谱以及教堂石灰岩地砖——零外部图片下载。
  - 在 `src/audio/organSynth.ts` 中使用纯原生 `AudioContext` 构建模块化复音管风琴引擎：按 5 个音栓（Principal 8'、Flute 4'、Bourdon 16'、Trumpet 8'、Mixture IV）映射的单声部加法谐波振荡器、细腻的起音气流嘶声（chiff）带通噪声瞬态、Swell 表情踏板低通百叶滤波器、可切换古典律制（Equal 12-TET、Werckmeister III、Quarter-Comma Meantone）、支持 4 档衰减时长（1.4s 至 7.5s RT60）的程序化立体声大教堂 `ConvolverNode` 脉冲响应生成器，以及驱动频谱显示的实时 `AnalyserNode`。音频在用户首次交互时干净解锁，静音或挂起状态下零报错。
  - 同时提供本地高分辨率 HTML Canvas 声学档案 PNG 导出器（将 `renderer.domElement` 实景画面与激活音栓拉杆徽章、谐波频谱图、RT60 读数及建筑规格合成为 1600×1000 画廊级海报）以及洁净白纸 `@media print` 音乐学院规格书打印样式。

## 变量
- `[BRAND]` — 音乐厅名称（默认：「管韵圣堂」）。展示于顶栏、演奏台徽章与导出档案中的虚构声学音乐厅或管风琴工坊名称。
- `[ORGAN_OPUS]` — 管风琴作品编号（默认：「OPUS IV — 交响大管风琴」）。主展管风琴的纪念铭文编号。
- `[TAGLINE]` — 音乐厅副标题（默认：「建筑级管风琴音色合成与大教堂实时声场实验室。」）。展示于厅堂铭牌与导出海报中的单行简介。
- `[HALL_CITY]` — 音乐学院所在地（默认：「巴塞尔声学音乐学院」）。醒目展示于音乐厅名称下方及打印声学档案中的虚构场馆地点。
- `[PITCH_STANDARD]` — 音乐会基准音高（默认：「A4 = 440 Hz」）。展示于演奏台遥测与声学规格表中的调音基准标识。
- `[CREDIT]` — 在页脚保留一行小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-cathedral-pipe-organ-acoustics-lab（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。当你更换变量值时，请同步改写所有标题、段落、标签与细节以匹配新设定——保持相同的篇幅、语气与结构；布局、色彩、字体与动效规范保持不变。
请将全部文案、路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-pipe-organ-cathedral-acoustics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
