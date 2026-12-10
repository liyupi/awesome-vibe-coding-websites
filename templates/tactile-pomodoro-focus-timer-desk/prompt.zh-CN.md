> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感番茄钟专注计时桌面

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款触感十足、精密打造的浏览器桌面仪器，名为 [BRAND]（[SERIAL_CODE]），融合了可拖拽的旋转式倒计时表盘（默认专注时长为 [DEFAULT_FOCUS_MIN] 分钟）、纯 Web Audio API 机械反馈与程序化环境噪声混音器，以及一个集成的深度工作任务队列与 [DAILY_GOAL_MIN] 分钟每日专注环，并在本地持久化。

- 受众：欣赏实体工业设计人体工学、偏爱安静、无需账户的专注工具的开发者、写作者、设计师和学生。
- 目标：让开启一次深度工作冲刺在体感上充满回报——转动磨砂铝质表盘、听到清脆的机械咔哒声、混入柔和的棕噪声，并逐一勾选完成的冲刺。
- 基调：平静、从容、触感鲜明、Braun（博朗）式清晰——每个开关都有明确的实体操作暗示，零数字杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600、700）
  - 将纯 Web Audio API 合成（机械棘轮咔哒声、锁扣按钮闷响、谐波马林巴完成提示音，以及用于 Brown Noise、Soft Rain 和 Warm Room Hum 的程序化滤波噪声发生器）隔离在 src/audioEngine.ts 内——仅在首次用户手势后初始化，零外部 .mp3/.wav 资源
  - 将起始任务、计时器预设和标签保留在 src/content.ts 中，以 [BRAND]、[SERIAL_CODE]、[DEFAULT_FOCUS_MIN]、[DAILY_GOAL_MIN] 和 [STARTER_TASK] 为键，并在 src/storage.ts 中实现 localStorage 持久化

## 变量
- [BRAND] — 仪器名称（默认："ChronoMatte"）。虚构的硬件风格专注品牌
- [SERIAL_CODE] — 机壳雕刻标签（默认："MODEL CM-25 · PRECISION DESK"）。面板上的微雕文字
- [DEFAULT_FOCUS_MIN] — 默认专注冲刺分钟数（默认："25"）。数字型默认间隔（5-60）
- [DAILY_GOAL_MIN] — 每日专注目标分钟数（默认："120"）。每日进度环的目标值
- [STARTER_TASK] — 首个预置的进行中任务（默认："Refactor telemetry parser & unit tests"）。首次加载时的进行中任务
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/tactile-pomodoro-focus-timer-desk（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-pomodoro-focus-timer-desk?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
