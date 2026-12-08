> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# FM 合成器利萨茹示波器实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一台触感十足的多音 Web Audio 双算子 FM 合成器与双荧光 CRT 示波器工作台（[BRAND]，默认 '[DEFAULT_PATCH]'，'[SCOPE_BADGE]'，'[PLAY_HINT]'）。让音乐人扭转载波:调制器比率（Carrier:Modulator ratios）、调制指数（Modulation Index）和双 ADSR 包络，同时演奏实时琴键或琶音器保持（Arpeggiator Hold），并观看实时波形 + X-Y 李萨如谐波几何图形以 60fps 发光。

- 受众：合成器玩家、电子音乐人、声音设计学习者、音频 DSP 程序员，以及交互式 Web Audio 爱好者。
- 目标：让 FM 合成直观可见且即刻富有音乐性——将单个比率滑块从 1:1 调到 1:3.5，既能听到电钢琴变成金属钟声，又能看到李萨如 CRT 结实时扭转。
- 基调：中世纪日本测试设备合成器——深色拉丝钢面板、温暖 CRT 荧光辉光、清脆的触感控件，零玩具杂物。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正的复音 2-Op FM 声音分配（`src/lib/fmSynthEngine.ts`），路由 Modulator Osc（`sine`/`triangle`）-> ModIndex * CarrierFreq Gain，带 Modulator ADSR -> Carrier Osc.frequency -> Carrier ADSR -> Stereo Chorus/Delay -> Master DynamicsCompressor -> AnalyserNode（外加一个专用的次级 AnalyserNode 或同步的相位耦合调制器抽头，用于真实的发光 X-Y Lissajous CRT 绘图！）。
  - 支持可点击的 2 个八度键盘（`C3–C5`）、物理 QWERTY 键盘（`A,W,S,E,D,F,T,G,Y,H,U,J,K`），以及一个自动的 **1-Click Arp Demo / Chord Hold** 按钮，让访客可以立即免提聆听并调节旋钮！

## 变量
- [BRAND] — FM 合成器工作台品牌（默认：“LissaFM”）。虚构的日本实验室 FM 合成器名称
- [BRAND_SLUG] — 小写域名标识（默认：“lissafm”）。用于导出的音色 JSON 文件名
- [DEFAULT_PATCH] — 初始加载的 FM 音色标签（默认：“01 · Glass Electric Tine (C:M 1:7)”）。默认音色读数
- [SCOPE_BADGE] — 示波器遥测徽章（默认：“2-Op Poly FM · Live Waveform & Lissajous CRT”）。顶部面板规格胶囊标签
- [PLAY_HINT] — 键盘演奏提示文本（默认：“Click Keys, Press A–K, or Enable Arp Hold”）。键盘条下方的细微提示
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/fm-synthesizer-lissajous-scope-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
