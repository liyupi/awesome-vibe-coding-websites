> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 非线性浏览器视频编辑器 NLE Lab

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个令人惊叹的、真正桌面级水准的非线性浏览器视频编辑器 NLE 实验室，预载一段完整的多轨剪辑 '[SEQUENCE_NAME]'（'[TRACK_SPEC]'、'[SCOPE_TAG]'）。以精准调色套件的专业规范进行风格设计（`#0C0D11` 哑光中性深色调色环绕，确保色彩不会扭曲感知，`#15171F` 媒体库与检查器面板，清脆青色 `#38BDF8` 视频片段，紫罗兰色 `#A855F7` 动态标题片段，翡翠绿 `#10B981` 音频波形片段，朱红色 `#FF3B1F` 播放头）：(1) **媒体库，含 6 个精美的程序化实时动画 60fps 源片段 + 本地媒体导入** — `Clip 01: Sunlit Architectural Atrium`（平移光束扫过洞石拱门）、`Clip 02: Orbital Neon City Highway`（动态光轨透视拖影）、`Clip 03: Coastal Sunset Horizon`（发光的金靛色波浪与飘移云层）、`Clip 04: Macro Kinetic Product Rings`（几何拉丝金属光扫）、`Clip 05: Chromatic Liquid Silk`（流动的虹彩等离子渐变）、`Clip 06: Swiss Editorial Typographic Grid`（动画粗野主义动态计数器）— 外加真正的拖放式**导入本地图片/视频（`.png/.jpg/.webm/.mp4`）**到媒体库！点击任意媒体库项目即可预览，或直接将其添加到时间线；(2) **真正的 4 轨交互式 NLE 时间线（`T1 Titles`、`V2 Overlay/PiP`、`V1 Main Video`、`A1 Audio Stems`）** — 预载一段清晰的 20 秒 5 片段剪辑序列，包含转场、动态标题和同步音频分轨！支持真正的**选择/移动（`V`）**、**剃刀分割（`S`）**在播放头或点击处干净地切割任意片段、**左/右修剪手柄**、**磁性吸附到剪切点**、**轨道静音/隐藏/锁定**、**时间线缩放（`25%–400%`）**、**片段删除 / 波纹删除**，以及 **50 步撤销/重做**；(3) **实时 60fps 节目监视器合成器与 6 种跨片段转场** — 合成 V1 + V2（支持缩放、位置、不透明度和混合模式 `Normal / Screen / Multiply / Overlay`），渲染 **6 种真正的光学转场**（`Cross Dissolve`、`Dip to Black`、`Whip Pan`、`Iris Circle`、`Glitch Split`、`Zoom Push`），并在高 DPI Canvas2D 节目监视器上直接合成清晰的动画动态文字标题（`Bold Lower-Third`、`Center Slam`、`Minimal Caption`、`Timecode Stamp`）（支持 `16:9 / 9:16 / 1:1` 序列格式切换！）；(4) **专业调色引擎 + 实时像素采样 RGB Parade 与亮度波形示波器** — 6 个精选电影 LUT（`Neutral Rec.709`、`Teal & Orange Cinema`、`Warm 35mm Print`、`High-Contrast Noir`、`Cyber Neon`、`Faded Matte`）+ 真正的逐片段/主控滑块（`Exposure`、`Contrast`、`Saturation`、`Temperature`、`Tint`、`Highlights`、`Shadows`、`Vignette`、`Film Grain`），驱动一个**真正的实时 Canvas2D 广播视频示波器组件**（`RGB Parade`、`Luma Waveform`、`Histogram`），直接根据节目监视器像素缓冲区计算！；(5) **多分轨程序化 Web Audio 混音器与峰值 VU 表** — 3 个程序化音频分轨（`Cinematic Synth Bed`、`Minimal Percussion Pulse`、`Transition Whoosh SFX`）在轨道 A1 上渲染为可视波形块，带实时立体声 L/R dB 表和逐片段增益/淡入/淡出；以及 (6) **真正的离线母版渲染导出** — `MediaRecorder` `.webm` 最终母版视频渲染（合成多轨画面 + 调色 + 转场 + 标题 + 混合后的 Web Audio 分轨！），带实时渲染进度模态框，外加 2x 帧抓取 `.png` 和时间线 EDL/JSON 导出。

- 受众：视频剪辑师、YouTuber、动态设计师、独立 SaaS 营销人员和前端工程爱好者。
- 目标：构建一个真正可用、令人瞠目结舌的深度浏览器 NLE 视频编辑器，让访客用剃刀工具切割片段、观看实时 RGB Parade 示波器响应调色，并离线渲染出真正的多轨 WebM 母版文件。
- 基调：权威的后期制作剪辑室：中性色彩校准暗房、锐利精准的时间线人体工学、实时广播示波器。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/nle/ 下架构 28–36+ 个清晰分离的 TypeScript 模块（types.ts 完整的多轨道项目/片段/转场/调色/关键帧 schema，defaultProject.ts 丰富的预加载 20s 5 片段多轨道序列，含标题与音频分轨，store.ts 50 步不可变撤销/重做引擎，支持移动/修剪/剃刀分割/删除/转场/调色/轨道静音，sourceClips.ts 6 个华丽的实时 60fps 程序化电影渲染器 + 上传的本地媒体缓存，transitions.ts 全部 6 个真正的 Canvas2D 光学跨片段转场，colorGrader.ts 真实 LUT 矩阵 + 曝光/对比度/饱和度/色温/暗角/颗粒像素与滤镜管线，titleRenderer.ts 4 种动画动态文字样式，compositor.ts 60fps 多轨道节目监视器渲染器），src/scopes/（videoScopes.ts 真实像素采样的 RGB Parade、亮度波形与直方图 Canvas2D 分析器），src/audio/（stemMixer.ts 程序化多分轨 Web Audio 合成器/打击乐/呼啸时间线引擎 + 立体声 VU 峰值读数 + MediaStreamDestination），src/exporters/（masterRender.ts 真实 MediaRecorder .webm 全序列导出器 + edlJson.ts），以及 src/components/（TopBar.tsx、MediaBin.tsx、ProgramMonitor.tsx、ScopesPanel.tsx、InspectorDeck.tsx、MultiTrackTimeline.tsx、RenderModal.tsx）。
  - 打开时预先定位到序列中段的活跃编辑帧（t=6.40s），节目监视器显示经过丰富调色的电影片段 + 动画标题叠加层，旁边实时 RGB Parade 示波器清晰发光，4 轨道时间线（`T1`、`V2`、`V1`、`A1`）填充着彩色片段、转场菱形和音频波形，让第一张 QA 截图看起来毫无疑问就是专业桌面 NLE！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试播放/暂停/拖动、剃刀分割（`S`）将片段切成两段、选择片段并编辑 Color LUT/曝光（验证示波器实时更新！）、编辑标题文本、切换轨道静音/隐藏、撤销/重做、切换 16:9/9:16，以及打开 Master Render 模态框，且控制台零错误。

## 变量
- [STUDIO_NAME] — NLE 软件品牌（默认：“CutForge NLE”）。虚构的视频编辑器名称
- [SEQUENCE_NAME] — 默认时间线项目（默认：“Aurora Reel · 1080p 60fps Master”）。初始加载的序列
- [TRACK_SPEC] — 轨道架构徽章（默认：“V2 · V1 · T1 Titles · A1 Stems”）。多轨道能力徽章
- [SCOPE_TAG] — 调色徽章（默认：“RGB Parade · Luma Waveform · LUTs”）。广播级示波器标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/nonlinear-browser-video-editor-nle-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/nonlinear-browser-video-editor-nle-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
