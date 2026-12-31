> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 黑胶声学听音室模拟器

请严格按照下方规范完整构建本网站。只需将 [VARIABLES] 替换为你自己的内容，其余视觉风格、交互结构与工程约束均保持一致。

## 简介
为 [BRAND] 打造一座极具氛围感的博物馆级 Three.js 3D 中古胡桃木发烧黑胶听音室与实时 Web Audio 房间声学模拟器，在由 [STUDIO_LOCATION] 设计的 [ROOM_DIMENSIONS] 声学圣殿中呈现 [SYSTEM_NAME] 参考系统。访客可沉浸式审视程序化构建的胡桃木格栅听音室：泛着暖光呼吸的电子管功放、抬臂落针旋转播放 [VINYL_PRESSING] 的黑胶唱机、双落地号角音箱以及可沿地面滑动的曲木真皮休闲椅。切换 3D 房间声学处理模块（二次余数木质扩散体、墙角低频陷阱、厚重丝绒声学窗帘、手工簇绒羊毛地毯）并拖动听音椅位置，会通过实时房间驻波 BiquadFilters、立体声皇帝位声像定位与 RT60 混响算法，同步在听觉与视觉上重塑 Web Audio 合成发烧测试曲，同时联动刷新暖纸双模拟 VU 表、参量房间 EQ 曲线、3D 声波射线场以及可离线导出的 PNG / PDF 房间声学报告。

- 目标受众：Hi-Fi 音响发烧友、声学建筑师、室内设计师、录音棚工程师以及探索空间声学与声场结像的创意技术开发者。
- 核心目标：让访客在触感细腻、充满电影质感的 3D 听音圣殿中同时听见并看见实时房间声学物理变化，并离线导出经过校准的声学处理档案。
- 语气风格：私密沉静的夜间中古黑胶听音圣殿，结合利落克制的暖纸声学实验室仪表——温润、具象、富有氛围且具备严谨声学说服力。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、build.sourcemap: false 与干净的生产压缩，确保站点可在任意静态子路径下稳定加载且零 source map。
  - 在 src/main.tsx 中引入自托管 Fontsource 字体：@fontsource/fraunces（字重 500、600、700）、@fontsource/plus-jakarta-sans（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 400、500）；并在 tailwind.config.ts 的 fontFamily 下注册为 display、sans 与 mono。
  - 将全部品牌变量、听音室尺寸、声学处理参数、合成曲目预设、灯光氛围与界面文案集中存放在单个 src/content.ts 模块中，修改 [BRAND]、[SYSTEM_NAME]、[STUDIO_LOCATION]、[ROOM_DIMENSIONS] 与 [VINYL_PRESSING] 即可全站一致更新。
  - 使用 { antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true } 初始化 Three.js WebGLRenderer，开启 THREE.ACESFilmicToneMapping（exposure 1.15）、THREE.SRGBColorSpace 与 THREE.PCFSoftShadowMap；devicePixelRatio 限制为 Math.min(window.devicePixelRatio, 2)。
  - 在内存中通过 1024x512 CanvasTexture 程序化生成安全的夜间影棚等距圆柱环境反射贴图（暖钨丝灯光晕、柔和胡桃木漫反射与微凉窗缘轮廓光），设置 mapping = THREE.EquirectangularReflectionMapping、colorSpace = THREE.SRGBColorSpace 并直接赋给 scene.environment——严禁使用在无头软件 WebGL 下易崩溃或黑屏的 HalfFloatType 或 PMREMGenerator 管线。
  - 在 src/three/textures.ts 中通过 HTML5 Canvas 程序化绘制全部表面贴图：油蜡胡桃木纹、人字拼橡木地板、拉扣马鞍皮纹理、编织羊毛声学地毯花纹、厚重褶皱绯红丝绒凹凸贴图、带定制唱片中心标（[VINYL_PRESSING]）的同心黑胶微纹、拉丝青铜功放面板与暖纸背光 VU 刻度表盘。
  - 在 src/audio/acousticsEngine.ts 中用纯 Web Audio API 构建完整的实时合成音频与房间声学 DSP 链路（零外部 .mp3/.wav 文件）：多轨合成音源（含音叉电钢 + 低音提琴 + 爵士刷鼓的夜曲爵士四重奏、模拟暖音和弦铺底、声学参考粉红噪声、低频至空气感谐波扫频）叠加可选轻微黑胶底噪炒豆声，依次接入实时轴向房间驻波 BiquadFilterNodes（58 Hz、116 Hz、520 Hz、2.4 kHz、6.5 kHz）、用户 3 段参量微调 EQ、立体声皇帝位 StereoPannerNode、按实时 RT60 动态缩放的程序化立体声脉冲响应 ConvolverNode 混响，以及向 60fps FFT 与双 VU 表供电的 AnalyserNode。严格在用户首次交互后解锁 AudioContext，并通过 DynamicsCompressorNode 保证总输出顺滑不削波。
  - 在 src/index.css 中编写专用 @media print 打印样式表，打印时自动隐藏交互 3D 控制条，将暖纸声学测量报告整洁排版至单页竖版 A4/Letter 纸面。

## 变量
- [BRAND] — 听音空间品牌名（默认值："声廊听音室"）。显示于顶部栏、功放铭牌与导出声学报告上的虚构听音圣殿品牌。
- [SYSTEM_NAME] — 参考音响系统名（默认值："Series IV 三极管号角系统"）。虚构的电子管功放与折叠号角音响组合名。
- [STUDIO_LOCATION] — 声学实验室城市（默认值："京都声学工坊"）。印制于测量档案上的虚构声学实验室所在地。
- [ROOM_DIMENSIONS] — 房间尺寸（默认值："5.8 × 4.4 × 2.9 m"）。用于声学驻波与空间读数的建筑听音室尺寸。
- [VINYL_PRESSING] — 当前播放黑胶唱片（默认值："Velvet Nocturne · Side A"）。印制于旋转黑胶中心标与播放控制条上的虚构黑胶唱片名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim（默认值：yes；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写全部标题、段落、标签与唱片文案，同时完整保留布局、配色、字体与动效规范。
请将全部页面文案、声学参数与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块分键管理，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-acoustic-vinyl-listening-room-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
