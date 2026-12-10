> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 机械键盘轴体声音实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND]（[BOARD_MODEL]）的交互式 65% 机械键盘声音测试器与打字乐器。它完全通过 Web Audio API 合成每个轴体真实的按下与回弹机械声学（起始轴体为 [DEFAULT_SWITCH]），将真实的物理 `keydown`/`keyup` 与点击交互同精心雕琢的键帽行程动画相配对，提供 4 种视觉键帽配色（起始配色为 [DEFAULT_COLORWAY]）、一张 SVG 触发力曲线图、一条实时 WPM 打字冲刺条，以及一张逐键频率热力图。

- 受众：机械键盘爱好者、软件开发者、工业设计师，以及触感网页工艺爱好者。
- 目标：让测试轴体声学与键帽配色在第一次击键时就立刻直击感官——零音频下载、零延迟，以及真实的机械触感。
- 基调：桌面搭配工艺的极致——哑光阳极氧化金属、富有立体感的键帽几何造型、清晰利落的工程遥测数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/switchAudio.ts 中构建一个零资源的纯 Web Audio API 机械开关合成器，塑造出独特的下压触底 thock、段落感凸点 / click-jacket 瞬态、定位板共振带通滤波器、回弹触顶 tick，以及按键宽度音高缩放（Spacebar / Enter / Shift! 上更深的低音共振），覆盖 5 种开关——严格在首次用户手势时初始化，并对无头浏览器做干净的防护
  - 在 src/content.ts 中保留完整的 65% ANSI 键位矩阵、5 组开关力度曲线数据集、4 种键帽配色和打字提示，以 [BRAND]、[BOARD_MODEL]、[DEFAULT_SWITCH]、[DEFAULT_COLORWAY] 和 [STARTER_PROMPT] 为键，并将最佳 WPM 和偏好设置保存在 localStorage 中

## 变量
- [BRAND] — 键盘实验室名称（默认：“ThockLab-65”）。虚构的键盘工作室品牌
- [BOARD_MODEL] — 雕刻机箱副标题（默认：“TL-65 CNC ALUMINUM · POM PLATE”）。顶部边框上的微型标签
- [DEFAULT_SWITCH] — 初始选中的轴体配置（默认：“Thocky Tactile 55g”）。5 个轴体预设之一
- [DEFAULT_COLORWAY] — 默认键帽配色方案（默认：“Botanical Slate & Cream”）。初始视觉键帽调色板
- [STARTER_PROMPT] — 初始打字测试句子（默认：“sculpted keycaps and damped gasket mounts deliver a deep resonant tone with every steady stroke across the machined aluminum deck”）。打字试听短语
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/mechanical-keyboard-switch-sound-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mechanical-keyboard-switch-sound-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
