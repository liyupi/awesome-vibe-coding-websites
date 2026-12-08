> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 录音棚声学房间模式模拟器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个为 [BRAND]（'[SUBTITLE]'，起始房间 [DEFAULT_L]m × [DEFAULT_W]m）打造的触感工作室声学房间模态与低频陷阱模拟器。它计算真实的 Helmholtz 模态频率，渲染带有交互式听音位/低频陷阱摆放的 2D 驻波声压热力图，并通过 Web Audio API 试听精确的共振 Hz 音调。

- 受众：音频混音/母带工程师、播客工作室搭建者、Hi-Fi 发烧友和建筑声学家。
- 目标：将复杂的房间声学数学转化为即时的视觉与听觉诊断——准确看到 68 Hz 低频在房间角落何处积聚，在扬声器上听到该精确频率，并量化角落低频陷阱如何使 RT60 变得平坦。
- 基调：北欧工作室测量硬件——利落的阳极氧化炭黑面板、温暖的桦木声学板条线索、锐利如刃的科学频率图，以及纯粹的声学物理。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现精确的矩形 Helmholtz 房间模态计算（c = 343 m/s）、轴向/切向/斜向分类、Schroeder 频率（fc = 2000 * sqrt(RT60/V)）、Sabine RT60 吸声数学计算、2D cos(p*pi*x/L)*cos(q*pi*y/W) 压力场可视化，以及一个带软斜坡的 Web Audio API 正弦音 + 低频扫频发生器（安全增益 <= 0.25，并带有干净的淡入/淡出以防止爆音）。

## 变量
- [BRAND] — 声学分析仪硬件名称（默认："ModeScope A-300"）。虚构的录音棚声学仪器名称
- [SUBTITLE] — 机箱面板规格行（默认："30–300 HZ MODAL & STANDING-WAVE LAB"）。雕刻式技术副标题
- [DEFAULT_L] — 默认房间长度，单位米（默认："4.8"）。房间长度介于 2.4 到 10.0 米之间
- [DEFAULT_W] — 默认房间宽度，单位米（默认："3.6"）。房间宽度介于 2.0 到 8.0 米之间
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/studio-acoustic-room-mode-simulator（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/studio-acoustic-room-mode-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
