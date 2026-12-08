> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 机械摩尔斯电报实验室（Mechanical Morse Telegraph Lab）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一件可触控的黄铜与胶木（Bakelite）机械摩尔斯电报仪器（[BRAND]，信标预设 '[CALLSIGN]'，侧音 '[DEFAULT_FREQ]'，速度 '[DEFAULT_WPM]'）。将物理弹簧加载的黄铜直键与双桨键（iambic paddle）同实时 Web Audio CW 合成、移动墨水纸带条、实时摩尔斯解码器以及交互式文本发报器相结合。

- 受众：交互设计师、音频工程师、业余无线电学习者、教育工作者和硬件爱好者。
- 目标：交付一件令人难忘的可触控网页乐器，其手感如同在温暖的胡桃木与石板工作台上敲击实心机加工黄铜。
- 基调：钟表式硬件工作室——哑光胶木炭黑外壳、缎面拉丝黄铜高光、氧化铜接线柱，以及温暖的档案奶油色纸带。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/playfair-display（500、600、700）、@fontsource/ibm-plex-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500、600）。
  - 完全通过 Web Audio API 实现所有 CW 侧音音频和柔和的黄铜继电器咔嗒瞬态（零 .mp3/.wav 文件）：仅在首次用户手势时初始化 AudioContext，用 5ms 的起音/释音斜坡塑造振荡器增益，并在顶部工作栏中暴露一个持久的静音/取消静音切换和音量旋钮。
  - 构建一个流畅的 60fps HTML5 Canvas 移动奶油色纸带条，记录实时墨点/划，以及一个交互式 SVG 黄铜直键 + 双杆 iambic 桨，具有物理枢轴倾斜和触点火花指示器。

## 变量
- [BRAND] — Telegraph 工作台名称（默认：“BrassKey”）。刻在黄铜序列号铭牌上
- [CALLSIGN] — 默认信标练习消息（默认：“CQ DE BK4V AR K”）。载入文本发射器输入框
- [DEFAULT_FREQ] — 默认侧音音高标签（默认：“650 Hz”）。初始 CW 振荡器频率显示
- [DEFAULT_WPM] — 默认键控速度标签（默认：“16 WPM”）。初始每分钟单词数设置
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/mechanical-morse-telegraph-lab（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
