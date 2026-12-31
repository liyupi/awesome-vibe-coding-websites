> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态歌词音乐视频创作工作台

严格按以下规范构建此网站。将文中的 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
一款零后端、纯浏览器运行的 60fps 动态排版歌词音乐视频与音频响应可视化创作工作台（[BRAND]），内置 3 首由 Web Audio API 实时合成的饱满程序化原创配乐、支持本地 MP3/WAV 上传并接入实时 FFT 频谱分析、提供 5 套电影级动态歌词编排引擎、带「节拍打点同步」的交互式 LRC 时间轴歌词编辑器、16:9 / 9:16 / 1:1 画幅自由切换，以及本地 60fps MediaRecorder WebM 视频与 2x PNG 封面离线导出。

- 目标受众：独立音乐人、电子节拍制作人、动态平面设计师、声音叙事创作者，以及希望直接在浏览器中产出歌词 MV 与音频预告短片的视觉导演。
- 核心目标：一打开页面即直入极具电影生命力的实时动态歌词舞台，让访问者立即试听程序化原创曲目或上传本地音频、在 5 套戏剧化动态排版风格间切换、在交互式波形时间轴上精调歌词卡点，并在本地一键导出 60fps WebM 视频或 2x PNG 封面图。
- 整体气质：电影级深色编辑母带工作台：变形宽银幕工作室秩序感、雕塑般的动态排版、朱红与青蓝电影级光影、富有触感的硬件播控精度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保全部自托管字体与打包产物以相对路径加载且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/syne/600.css`、`700.css`、`800.css`，`@fontsource/cormorant-garamond/500.css`、`600.css`、`700.css`、`600-italic.css`，`@fontsource/space-grotesk/400.css`、`500.css`、`600.css`、`700.css`，以及 `@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display` → `'Syne'`、`serif` → `'Cormorant Garamond'`、`sans` → `'Space Grotesk'`、`mono` → `'JetBrains Mono'`。
  - 将全部界面文案、默认音乐人/曲目变量、3 首程序化 Web Audio 音轨定义（BPM、调式、和弦进行、贝斯线、琶音及每首 10 句原创虚构时间戳歌词）、5 套动态风格配置及 5 套电影级调色 LUT 预设集中维护在单一 `src/content.ts` 文件中。
  - 在 `src/audio/audioEngine.ts` 中实现多声部程序化 Web Audio 合成器与本地 MP3/WAV 解码器，让内置曲目与用户上传的音频统一经过主 `DynamicsCompressorNode`、实时 `AnalyserNode`（`fftSize` 为 512，提取归一化低频/中频/高频、RMS 与 64 段频谱）及用于同步录制 WebM 的 `MediaStreamAudioDestinationNode`。
  - 在 60fps `requestAnimationFrame` 渲染循环中实现静音预览节拍包络兜底：当音频处于暂停或等待首次用户手势激活时，首屏舞台默认直接呈现出饱满的动态歌词、低音辉光粒子与柔和律动频谱；拖动时间轴时保持 100% 确定性画面响应。
  - 在 `src/canvas/renderLyricFrame.ts` 中实现全部 5 套电影级动态排版引擎，内置面向 16:9、9:16 与 1:1 画布的自适应构图数学，绘制前等待 `document.fonts.ready`，并支持锐利 2x PNG 封面导出。
  - 在 `src/utils/recorder.ts` 中实现本地 60fps WebM 视频录制，合并 `canvas.captureStream(60)` 与 `audioEngine.getMediaStream()` 送入 `MediaRecorder`，优雅协商编码格式（`video/webm;codecs=vp9,opus` → `vp8,opus` → `video/webm`），提供实时录制计时与自动 Blob 下载。
  - 将编辑后的歌词、曲目选择、当前动态风格与视觉滑块状态持久化至 `localStorage`，并提供干净的「重置工作台」功能。

## 变量
- [BRAND] — 工作台应用名称（默认值：「帧律 60」）。展示在顶栏与页脚的虚构浏览器动态歌词音乐视频工作台名称。
- [DEFAULT_ARTIST] — 默认虚构音乐人艺名（默认值：「沈夜行」）。展示在初始曲目与画面角落角标中的虚构音乐人或制作人名。
- [DEFAULT_TRACK] — 默认主推曲目名称（默认值：「午夜高架桥」）。默认内置合成波音轨的原创虚构歌名。
- [DEFAULT_LABEL] — 默认虚构厂牌或工作室角标（默认值：「星弧信号室」）。展示在电影画面角标上的简短虚构厂牌标识。
- [TAGLINE_BADGE] — 顶栏紧凑能力徽章文案（默认值：「60FPS 歌词影棚」）。紧邻品牌徽标显示的精炼等宽能力标签。
- [CREDIT] — 在页脚保留一枚克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-lyrics-music-video-maker（默认：保留；删除此行即可移除）

下文「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请同步改写所有标题、段落、标签与画面文案，保持相近长度、语气与信息结构；版式、配色、字体与动效规范保持不变。
请将全部页面文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-kinetic-lyrics-music-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
