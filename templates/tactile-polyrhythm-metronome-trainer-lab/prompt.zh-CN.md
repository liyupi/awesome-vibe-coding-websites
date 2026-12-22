> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感复节奏节拍器训练实验室

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款纯正工业钟表美学风格的 Web Audio API 复节奏节拍器与律动训练仪，名为 [BRAND]（[CHASSIS_CODE]，默认「[DEFAULT_RATIO]」，「[TIMBRE_NOTE]」）。将零漂移 Web Audio 前瞻合成引擎与同心旋转几何多边形表盘、实体阻尼感旋转 BPM 旋钮、步进重音矩阵以及渐进提速训练完美融合。

- 受众：鼓手、多乐器演奏者、音乐制作人、节奏学习者，以及偏爱硬件质感的交互设计师。
- 目标：在浏览器中打造一台真正可演奏、时值严丝合缝的精密乐器，让发声、几何相位运动与阳极氧化实体控件的触感媲美定制录音棚桌面硬件。
- 调性：中世纪德系工业制表美学——拉丝铝合金机身、内凹机械段落感、利落清晰的仪器读数。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，使 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/ibm-plex-sans (400, 500, 600) 和 @fontsource/ibm-plex-mono (400, 500, 600)。
  - 实现真正的零漂移 Web Audio API 前瞻调度时钟（通过 25ms 定时器配合 AudioContext.currentTime 提前 100ms 排程，并结合 requestAnimationFrame 进行视觉相位插值），完全由代码实时合成 5 种辨识度鲜明的打击音色（木鱼 Woodblock、边击 Rimshot、黄铜铃 Brass Bell、马林巴 Marimba、轻脆滴答 Soft Click），零外部音频文件。

## 变量
- [BRAND] — 节拍器仪器名称（默认：「时脉 M4」）。虚构的钟表级节奏硬件名称
- [BRAND_SLUG] — 小写预设存储键名（默认：「chronopulse」）。用于 localStorage 预设持久化
- [CHASSIS_CODE] — 机身蚀刻序列铭文（默认：「CP-400 精密复节奏实验台」）。顶面板蚀刻铭牌文案
- [DEFAULT_RATIO] — 默认节奏比显示标签（默认：「3 : 2 赫米奥拉 · 112 BPM」）。初始激活律动展示
- [TIMBRE_NOTE] — 音频引擎状态徽章（默认：「Web Audio 前瞻调度 · 零漂移」）。克制的精密引擎标识
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
