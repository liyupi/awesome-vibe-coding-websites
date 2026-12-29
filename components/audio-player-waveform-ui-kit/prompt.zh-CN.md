> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 音频播放器与波形 UI 组件套件

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为「[STUDIO_NAME]」构建一座令人爱不释手的 **8 组件交互式音频播放器与波形 UI 组件库**，内置由「[HOST_NAME]」创作的「[EPISODE_TITLE]」实时可播放 Web Audio 音轨。顶部工作室控制栏提供主题切换器（`暖调极简浅色` / `录音室暗黑 OLED`）、LED 指示灯强调色选择（`琥珀橙 / 翡翠绿 / 电青色 / 朱砂红`）、主音量滑块以及全局播放/停止按钮。全部 **8 款音频 UI 组件**均接入同一套共享的程序化 Web Audio 氛围/律动/播客合成器（100% 本地自洽、零 MP3 下载、播放与暂停时平滑淡入淡出！），并渲染清脆的 60fps HTML5 Canvas 可视化画面：(1) **可拖拽多条柱波形播放器**（在 96 根动态振幅条上任意点击或拖拽跳转进度，带时间戳悬浮提示）；(2) **悬浮坞站迷你播控胶囊**（旋转专辑唱片盘、播放/暂停形态过渡、紧凑环形进度条）；(3) **播客章节与倍速播放器**（`0.75x / 1x / 1.25x / 1.5x / 2x` 倍速胶囊 + 时间轴可点击章节标记点）；(4) **5 通道氛围专注混音台**（雨声、暖磁带底噪、黑胶爆豆、柔和合成垫音、低频脉冲，5 根独立竖向推子接入真实程序化噪声与振荡器）；(5) **实时 64 频段 FFT 频谱分析仪**（真实 `AnalyserNode` 动态频谱柱 + 峰值保持顶帽）；(6) **语音备忘录波形采集组件**（模拟实时麦克风声波生成器 + 回放拖拽）；(7) **触感磁带变速与音高微调旋钮**（旋转拨盘实时调制节奏速度与音高）；(8) **同步歌词/逐字稿音频卡片**（点击任意句子即可跳转播放头并逐词高亮当前语句）。每个组件均配备「检视与复制 TSX」（`Inspect & Copy TSX`）入口，提供干净的 React/Tailwind 源码与 AI 提示词。

- 目标受众：播客创作者、音乐科技初创团队、AI 音频应用团队与创意前端开发者。
- 核心目标：交付 8 款录音室级交互式音频播放器组件，自带实时合成 Web Audio 发声与可直接复制的 React/Canvas 源码。
- 视觉基调：精密录音室音频硬件与利落现代 Web UI 的交汇：迪特·拉姆斯（Dieter Rams）式克制美学、清晰 LED 状态指示灯与丝滑波形拖拽体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入并本地自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，合理划分至 `src/audio/`（`synthEngine.ts` 程序化 Web Audio 和弦/琶音引擎 + 5 通道氛围噪声/垫音混音器 + `AnalyserNode` 频率缓冲）、`src/components/players/`（8 个独立交互式音频组件，支持响应式 Canvas DPI 缩放）、`src/data/`（`playerSnippets.ts` TSX 代码与提示词导出数据）以及 `src/components/`（`AudioStudioHeader.tsx`、`CodeModal.tsx`）。
  - 页面加载后立即渲染具有雕塑感、确定性的静态波形预览，使尚未按下播放键前的首屏同样饱满生动，点击播放后丝滑衔接入实时动画。
  - 在所有可复制的代码片段展示界面中，始终呈现干净的 npm/ESM 导入语法（例如 `import ... from 'react'`），严禁在源码任何位置出现外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实商业商标名，且不得出现 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式对齐。

## 变量
- [STUDIO_NAME] — 音频组件库品牌（默认值："声浪工坊"）。虚构音频 UI 组件库名称
- [EPISODE_TITLE] — 演示音频标题（默认值："触感声景的工业美学"）。显示于播客与波形播放器内的音频标题
- [HOST_NAME] — 演示创作者姓名（默认值："陈清弦"）。音乐人或播客主播姓名
- [CREDIT] — 在页脚保留一枚小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/audio-player-waveform-ui-kit（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。若替换为其他值，请同步改写每一处标题、段落、标签与视觉文案——保持相近长度、语气与结构。布局、配色、字体排版与动效规格保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/audio-player-waveform-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
