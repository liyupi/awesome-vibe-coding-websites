> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端迷你黑胶音乐浮条与展开唱片面板

请严格按照以下规范构建该网站组件。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与动效全部保持一致。

## 简介
一款陈列于纯黑曜石零干扰画布（#090A0E）上的移动端悬浮迷你播放器与全封面黑胶音乐面板无缝变形独立 UI 组件。面向 [BRAND] 打造的暗黑玻璃播放器内置程序化旋转 SVG 黑胶唱片与几何中心标签艺术、由纯 Web Audio API 实时合成氛围节拍循环驱动的立体声均衡器频谱柱、支持指针拖拽的播放进度滑轨，以及在紧凑迷你浮条与完整黑胶封面面板之间丝滑切换的弹簧形变动效。

- 目标用户：打磨精致音频播放器、常驻底部迷你播放条与 Web Audio 氛围声景组件的设计工程师、创意前端开发者与移动端应用团队。
- 核心目标：提供零外部音频文件与封面图的独立 React + TypeScript 变形黑胶音乐播放器原语，内置真实 Web Audio 合成播放、实时频率可视化、可拖拽进度条以及右下角 Controls 与 Code 检视面板。
- 整体调性：富有氛围感、高触感且具精密音响硬件质感的暗黑玻璃音频美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保所有资源在静态托管环境下使用相对路径且不输出 Source Map。
  - 在 src/main.tsx 中直接引入 '@fontsource-variable/plus-jakarta-sans' 与 '@fontsource-variable/jetbrains-mono'，并在 tailwind.config.ts 中映射为 sans 与 mono 字体族。
  - 在 src/lib/ambientSynth.ts 中构建零依赖的 Web Audio API 氛围循环合成器：仅在首次用户手势时惰性启动 AudioContext，为 3 首原创氛围曲目各自编排低通滤波温暖和弦铺底与柔和节奏脉冲，支持实时音量/静音控制与可选细腻黑胶暖噪质感，并暴露 AnalyserNode 驱动实时立体声频谱柱高度。
  - 在 src/components/ProceduralVinyl.tsx 中以纯 SVG 渲染程序化黑胶唱片盘面，包含同心细密纹路、固定角度镜面反光高光层、每首曲目专属的几何抽象中心盘标以及可摆动的精致唱臂指示器。
  - 将 3 首虚构曲目（歌名、艺人名、时长、主题色值与合成器和弦进行）及默认文案集中存放在 src/content.ts 中，严禁出现任何年份或公历日期。

## 变量
- [BRAND] — 虚构音乐厂牌或播放器名称（默认：「丝绒信号」）。简短原创的厂牌或音频应用名，严禁使用真实流媒体服务名称。
- [TRACK_TITLE] — 默认主打曲目名称（默认：「夜曲脉冲」）。凝练原创的氛围或电子曲目名。
- [ARTIST] — 默认虚构音乐人名称（默认：「林岚 Sora」）。原创音乐人或制作人名。
- [AUDIO_SPEC] — 音频规格技术徽章（默认：「24-BIT · 96 kHz」）。简短音质参数标签，严禁包含任何年份或日期。
- [CREDIT] — 在 Controls 抽屉底部保留一条轻量的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/mobile-compact-music-vinyl-mini-bar（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按同等字数、语气和结构改写所有标题、标签与说明，同时严格保持布局、配色、字体与动效不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块分键，方便后续在不改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-compact-music-vinyl-mini-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
