> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 播客音频图字幕工作室

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
为 [STUDIO_NAME] 打造一款广播级、深度可用的播客音频图字幕工作室，预置节目「[EPISODE_LABEL]」，主讲嘉宾为「[SPEAKER_NAME]」（特性：`[WAVE_MODES]`）。整体界面宛如富有触感的现代广电调音台（`#111216` 哑光控制台炭黑、`#1B1D24` 模块化卡座、温暖琥珀陶土 `#F97316` 声学电平表高亮与清晰象牙白排版）：(1) **双模音频源引擎（零外部依赖！）**——预置 4 段富有表现力的 16 秒程序化 Web Audio 演播室片段（温润共鸣的人声韵律共振峰脉冲叠加轻柔爵士/Lo-Fi 电钢铺底，让实时 `AnalyserNode` FFT 频谱如真实播客人声般有机律动！），外加真正的拖拽 **导入本地音频（`.mp3 / .wav / .ogg`）** 按钮，经 `AudioContext.decodeAudioData` 解码并提供可视化起止裁剪手柄；(2) **6 种实时 FFT 响应式 Canvas2D 波形可视化器**（`演播室镜像频谱条`、`轨道径向光环`、`流体丝带声波`、`模拟 VU 频谱表`、`极简点阵矩阵`、`双通道示波器`），播放时由实时频率分箱驱动（暂停或拖拽预览时呈现逼真的谐波包络波形，确保舞台绝不变成一条死寂直线！）；(3) **逐词同步卡拉 OK 动态字幕**——将精炼的多词字幕行精准对轨 16 秒音频，提供 4 种当前词高亮动效（`弹簧缩放弹出`、`荧光笔横扫`、`柔光聚焦高亮`、`编辑粗线下划线`），并支持自定义字体、字号、配色与垂直位置；(4) **可编辑时间轴文稿与节目元数据**——实时编辑节目名称、期数、嘉宾署名、程序化几何播客封面纹样（`黑胶同心圆`、`瑞士声波`、`包豪斯拱门`、`渐变棱镜`），并在线修改/新增/调整每条字幕语句的起止时间；(5) **5 款广电美学主题与 3 种社交画幅比例**——主题（`黑曜石广播台`、`温暖档案纸`、`钴蓝午夜`、`抹茶编辑室`、`绯红演播厅`）在 `9:16 竖屏短视频`、`1:1 方形信息流` 与 `16:9 横屏长视频` 间无缝重排；以及 (6) **真·离线带音轨 WebM 视频 + 2 倍封面 PNG 导出**——通过 `canvas.captureStream(60)` 混入 Web Audio `MediaStreamDestination`，经 `MediaRecorder` 输出 `.webm` 视频并展示实时导出进度，同时支持 2 倍高清单集卡片 `.png` 与 `.srt` 字幕文件导出！

- 目标受众：播客主理人、独立创始人、专栏作者、社交媒体运营以及音频制作人。
- 核心目标：提供一款开箱即用、广电级精致的音频图视频制作工具，创作者首屏即可预览律动波形与卡拉 OK 字幕，粘贴文稿或拖入音频后一键导出真实 WebM 社交短视频。
- 整体调性：温润广播工作室匠艺——富有触感的声学精度、杂志级字体排版、利落适配社交平台的构图画框。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/instrument-serif`（400）、`@fontsource/plus-jakarta-sans`（400、500、600、700、800）与 `@fontsource/jetbrains-mono`（400、500）。
  - 架构 14+ 个模块化 TypeScript 文件，分布于 `src/audio/`（`demoVoiceAudio.ts` 离线 `AudioBuffer` 程序化人声共振峰 + 暖调 Lo-Fi 铺底合成器，使播放与拖拽波形峰值均与上传 MP3 体验完全一致！`audioEngine.ts` 集成 Web Audio `AudioBufferSourceNode` + `AnalyserNode` FFT + `MediaStreamDestination` 与本地文件 `decodeAudioData`）、`src/canvas/`（`waveVisualizers.ts` 全部 6 种 FFT 响应式可视化器、`captionEngine.ts` 逐词卡拉 OK 对轨与 4 种动态字幕动效、`coverArt.ts` 程序化高清播客封面徽章、`audiogramRenderer.ts` 60fps 高 DPI 多画幅画布合成器）、`src/presets/`（`episodes.ts` 4 段完整 16 秒播客片段及真实逐词时间轴文稿）、`src/exporters/`（`webmExporter.ts` + `srtExporter.ts`）以及 `src/components/`（`TopBar.tsx`、`AudiogramStage.tsx`、`TranscriptPanel.tsx`、`StyleDrawer.tsx`、`WaveTimeline.tsx`、`ExportModal.tsx`）。
  - 首屏打开时默认预定位至 `t=5.6s`，恰逢极具感染力的高亮卡拉 OK 词句，画布上绽放饱满发光的镜像 FFT 波形并搭配精致单集封面，让第一张截图瞬间呈现广电播出级质感！
  - 在 Playwright 中验证 1440x900、1920x1080 与 390x844 移动端下的全部 6 种可视化器、4 种字幕动效、5 款主题、9:16/1:1/16:9 画幅重排、文稿编辑、播放/拖拽控制、`.srt` 导出与导出 WebM 弹窗。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认：“声波印记”）。虚构的音频图工具名称
- [EPISODE_LABEL] — 默认单集标题（默认：“声景与手作 · 第 42 期”）。节目名称与期号（不含日期）
- [SPEAKER_NAME] — 默认嘉宾署名（默认：“埃琳娜·罗斯托娃 · 声音设计师”）。演讲嘉宾署名行
- [WAVE_MODES] — 可视化能力徽章（默认：“6 种 FFT 波形 · 逐词同步”）。功能特性标签
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/podcast-audiogram-caption-studio（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/podcast-audiogram-caption-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
