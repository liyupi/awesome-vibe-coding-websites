> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Podcast Audiogram Caption Studio

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个工作室级、深度可用的播客音频图字幕工作室，预载 '[EPISODE_LABEL]'，嘉宾为 '[SPEAKER_NAME]'（'[WAVE_MODES]'）。风格仿照触感现代广播台（`#111216` 哑光控制台炭黑、`#1B1D24` 模块化面板、温暖琥珀-赤陶色 `#F97316` 声学仪表点缀、清晰象牙白排版）：(1) **双音频源引擎（零外部依赖！）** — 预载 4 段丰富、富有表现力的 16 秒程序化 Web Audio 工作室片段（温暖共振的人声节奏共振峰脉冲，叠加在微妙的录音室爵士/lo-fi Rhodes 铺底之上，使实时 `AnalyserNode` FFT 频谱像真实人类播客声音一样有机脉动！）外加一个真正的拖放式 **导入本地音频（`.mp3 / .wav / .ogg`）** 按钮，通过 `AudioContext.decodeAudioData` 解码，并带有可视化的片段裁剪起点/终点手柄；(2) **6 个实时 FFT 响应式 Canvas2D 波形可视化器**（`Studio Mirrored Bars`、`Orbital Radial Halo`、`Liquid Ribbon Wave`、`Analog VU Spectrum`、`Minimalist Dot Matrix`、`Dual Oscilloscope`），在播放期间由实时频率 bin 驱动（在拖动/暂停时提供逼真的谐波包络预览，使舞台永不扁平！）；(3) **逐词同步卡拉 OK 动态字幕** — 渲染有力的多词字幕行，与 16 秒片段精确同步，支持 4 种样式的活动词高亮（`Spring Scale Pop`、`Marker Highlighter Sweep`、`Luminous Glow Focus`、`Editorial Bold Underline`），可自定义字体、大小、颜色和垂直位置；(4) **可编辑的定时转录文本与节目元数据** — 编辑节目标题、期号、嘉宾姓名、程序化几何播客封面图案（`Vinyl Concentric`、`Swiss Soundwave`、`Bauhaus Arch`、`Gradient Prism`），并实时编辑/添加/重新定时每一条字幕短语；(5) **5 种广播美学与 3 种社交宽高比** — 主题（`Obsidian Broadcast`、`Warm Archival Paper`、`Cobalt Midnight`、`Matcha Editorial`、`Crimson Studio`）在 `9:16 Reels/TikTok`、`1:1 Square Feed` 和 `16:9 YouTube` 之间无缝重排；以及 (6) **真正的离线 WebM 视频（带音频！）+ 2x 封面 PNG 导出** — `canvas.captureStream(60)` 与 Web Audio `MediaStreamDestination` 混合进入 `MediaRecorder` `.webm`，带实时进度，外加 2x 单集卡片 `.png` 和 `.srt` 字幕导出！

- 受众：播客主、独立创始人、通讯作者、社交媒体经理和音频制作人。
- 目标：提供一个即时、广播级打磨的音频图视频制作器，让创作者在加载时预览响应式波形和卡拉 OK 字幕，粘贴自己的脚本或拖入音频片段，一键导出真实的 WebM 社交短片。
- 基调：温暖的广播工作室工艺：触感声学精度、编辑级排版、清晰社交就绪构图。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/instrument-serif (400)、@fontsource/plus-jakarta-sans (400, 500, 600, 700, 800) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/audio/ 中构建 14+ 个模块化 TypeScript 文件（demoVoiceAudio.ts 离线 AudioBuffer 程序化人声共振峰 + 温暖 lo-fi 背景合成器，使播放和拖动波形峰值都与上传的 MP3 完全一致！、audioEngine.ts Web Audio AudioBufferSourceNode + AnalyserNode FFT + MediaStreamDestination + 本地文件 decodeAudioData）、src/canvas/（waveVisualizers.ts 全部 6 个 FFT 响应式可视化器、captionEngine.ts 逐词卡拉 OK 计时与 4 种动态动画、coverArt.ts 程序化清晰播客专辑封面徽标、audiogramRenderer.ts 60fps 高 DPI 多宽高比画布合成器）、src/presets/（episodes.ts 4 个完整的 16s 播客片段，带逼真的定时单词转录）、src/exporters/（webmExporter.ts + srtExporter.ts）和 src/components/（TopBar.tsx、AudiogramStage.tsx、TranscriptPanel.tsx、StyleDrawer.tsx、WaveTimeline.tsx、ExportModal.tsx）。
  - 打开时预拖动到 t=5.6s，正好位于一个高冲击力的高亮卡拉 OK 短语上，画布上绽放着丰富、明亮的镜像 FFT 波形，并配有清晰的节目封面图，使第一张截图看起来立即达到播出就绪状态！
  - 在 Playwright 中验证全部 6 个可视化器、全部 4 种字幕动画、全部 5 个主题、9:16/1:1/16:9 重排、转录编辑、播放/拖动传输、.srt 导出和 Export WebM 模态框，覆盖 1440x900、1920x1080 和 390x844 移动端。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认："WaveCast"）。虚构的音频图工具名称
- [EPISODE_LABEL] — 默认单集标题（默认："Signal & Craft · Ep. 42"）。节目和单集编号（不含日期）
- [SPEAKER_NAME] — 默认嘉宾演讲者（默认："Elena Rostova · Sound Designer"）。演讲者署名行
- [WAVE_MODES] — 可视化能力（默认："6 FFT Visualizers · Word Sync"）。功能徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/podcast-audiogram-caption-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/podcast-audiogram-caption-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
