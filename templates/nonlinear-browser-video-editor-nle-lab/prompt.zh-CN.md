> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 非线性浏览器视频编辑器 NLE 实验室

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为 [STUDIO_NAME] 构建一款令人惊叹、具备真正桌面级水准的非线性浏览器视频编辑器 NLE 实验室，预加载完整的多轨剪辑序列「[SEQUENCE_NAME]」（「[TRACK_SPEC]」、「[SCOPE_TAG]」）。整体视觉遵循精密调色间规范（`#0C0D11` 哑光中性暗调环境色以确保色彩判断不偏色、`#15171F` 媒体箱与检查器面板、清脆青色 `#38BDF8` 视频片段、紫罗兰 `#A855F7` 动态字幕片段、翡翠绿 `#10B981` 音频波形片段、朱红 `#FF3B1F` 播放头）：（1）**包含 6 段精美 60fps 程序化实时动画源素材 + 本地媒体导入的媒体箱**——`Clip 01：日光建筑中庭`（洞石拱门间移动的光束）、`Clip 02：轨道霓虹都市高速`（动感光轨透视流线）、`Clip 03：海岸日落地平线`（泛着金靛微光的海浪与漂浮云层）、`Clip 04：微距动感产品光环`（几何拉丝金属扫光）、`Clip 05：色散液态丝绸`（流动的虹彩等离子渐变）、`Clip 06：瑞士编辑排版网格`（动态粗野主义数字计数器）——并支持真正拖拽**导入本地图片/视频（`.png/.jpg/.webm/.mp4`）**到媒体箱！点击任意素材可预览或直接添加至时间线；（2）**真正的 4 轨交互式 NLE 时间线（`T1 字幕`、`V2 叠加/画中画`、`V1 主视频`、`A1 音频分轨`）**——预加载一段干练的 20 秒 5 片段多轨剪辑序列，包含转场、动态字幕与同步音频分轨！支持真正的**选择/移动（`V`）**、**剃刀分割（`S`）**在播放头或点击处干净切分任意片段、**左右修剪手柄**、**磁吸对齐切点**、**轨道静音/隐藏/锁定**、**时间线缩放（`25%–400%`）**、**片段删除/波纹删除**以及**50 步撤销/重做**；（3）**实时 60fps 节目监视器合成引擎与 6 种跨片段转场**——实时合成 V1 + V2（支持缩放、位置、不透明度与混合模式 `Normal / Screen / Multiply / Overlay`），渲染 **6 种真实光学转场**（`叠化`、`黑场过渡`、`甩镜平移`、`光圈圆形`、`故障裂变`、`推进缩放`），并在高 DPI 的 Canvas2D 节目监视器上直接合成流畅的动态文字字幕（`粗体下三分之一字幕`、`居中冲击标题`、`极简说明文字`、`时间码印章`），支持 `16:9 / 9:16 / 1:1` 序列画幅切换！；（4）**专业调色引擎 + 实时像素采样 RGB 分量示波器与亮度波形图**——内置 6 款精选胶片 LUT（`中性 Rec.709`、`青橙电影感`、`暖调 35mm 胶片`、`高对比黑色电影`、`赛博霓虹`、`褪色哑光`）及真实单片段/全局调色滑块（`曝光`、`对比度`、`饱和度`、`色温`、`色调`、`高光`、`阴影`、`暗角`、`胶片颗粒`），直接驱动从节目监视器像素缓冲区实时计算的 **Canvas2D 广播级视频示波器组件**（`RGB 分量示波器`、`亮度波形图`、`直方图`）！；（5）**多轨程序化 Web Audio 混音器与峰值 VU 电平表**——3 条程序化音频分轨（`电影感合成器铺底`、`极简打击乐律动`、`转场呼啸音效`）以可视化波形块呈现在 A1 轨道上，配备实时立体声 L/R dB 电平表及单片段增益/淡入淡出控制；以及（6）**真正的离线母带渲染导出**——基于 `MediaRecorder` 的 `.webm` 最终母带视频渲染（包含多轨视觉合成 + 调色 + 转场 + 字幕 + 混音后的 Web Audio 音轨！），附带实时渲染进度弹窗，并支持 2x 静帧抓取 `.png` 与时间线 EDL/JSON 导出。

- 目标受众：视频剪辑师、视频创作者、动态设计师、独立 SaaS 营销人员及前端工程爱好者。
- 目标：打造一款真正可用、深度惊艳的浏览器 NLE 视频编辑器，让访客能够使用剃刀工具切分片段、实时观察 RGB 分量示波器随调色滑块跳动，并离线渲染出真正的多轨 WebM 母带文件。
- 语气风格：权威的后制剪辑室质感——中性校色暗房、利落精准的时间线人体工学与实时广播级示波器。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36+ 个清晰拆分的 TypeScript 模块，覆盖 src/nle/（types.ts 完整多轨工程/片段/转场/调色/关键帧类型定义、defaultProject.ts 预加载的 20 秒 5 片段多轨序列含字幕与音频分轨、store.ts 支持移动/修剪/剃刀分割/删除/转场/调色/轨道静音的 50 步不可变撤销重做引擎、sourceClips.ts 6 段精美 60fps 实时程序化电影渲染器与本地上传媒体缓存、transitions.ts 全部 6 种真实 Canvas2D 光学跨片段转场、colorGrader.ts 真实 LUT 矩阵与曝光/对比度/饱和度/色温/暗角/颗粒像素与滤镜管线、titleRenderer.ts 4 种动态文字标题样式、compositor.ts 60fps 多轨节目监视器渲染引擎）、src/scopes/（videoScopes.ts 真实像素采样 RGB 分量示波器、亮度波形图与直方图 Canvas2D 分析仪）、src/audio/（stemMixer.ts 程序化多轨 Web Audio 合成器/打击乐/呼啸音效时间线引擎 + 立体声 VU 峰值读数 + MediaStreamDestination）、src/exporters/（masterRender.ts 真实 MediaRecorder .webm 全序列导出器 + edlJson.ts）以及 src/components/（TopBar.tsx, MediaBin.tsx, ProgramMonitor.tsx, ScopesPanel.tsx, InspectorDeck.tsx, MultiTrackTimeline.tsx, RenderModal.tsx）。
  - 初始打开即预定位在序列中段活跃剪辑帧（t=6.40s），节目监视器显示精致调色的电影画面与动态标题叠加，右侧实时 RGB 分量示波器清晰发光，底部 4 轨时间线（`T1`、`V2`、`V1`、`A1`）铺满色彩分明的片段、转场菱形标记与音频波形，使首屏即呈现出不容置疑的专业桌面级 NLE 气场！
  - 在 1440x900、1920x1080 与 390x844 移动端运行全面的 Playwright 验证，测试播放/暂停/拖动、剃刀分割（`S`）将片段一分为二、选中片段并调节色彩 LUT/曝光（验证示波器实时联动！）、编辑字幕文字、切换轨道静音/隐藏、撤销/重做、切换 16:9/9:16 画幅及打开母带渲染弹窗，全程保持零控制台报错。

## 变量
- [STUDIO_NAME] — NLE 软件品牌名（默认值：「剪铸 NLE」）。虚构视频剪辑软件名称
- [SEQUENCE_NAME] — 默认时间线工程名（默认值：「极光样片 · 1080p 60fps 母带」）。初始加载的剪辑序列
- [TRACK_SPEC] — 轨道架构徽标（默认值：「V2 · V1 · T1 字幕 · A1 音轨」）。多轨能力标识
- [SCOPE_TAG] — 调色示波器徽标（默认值：「RGB 分量 · 亮度波形 · 胶片 LUT」）。广播级示波器标签
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/nonlinear-browser-video-editor-nle-lab 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/nonlinear-browser-video-editor-nle-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
