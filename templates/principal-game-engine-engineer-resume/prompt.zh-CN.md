> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 首席游戏引擎工程师简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份双模式交互式游戏引擎工程师档案，以及一份可直接打印的单栏 ATS 简历（[CANDIDATE_NAME]、'[ROLE_TITLE]'、'[LOCATION]'，专长 '[SPECIALTY]'）。它结合了交互式 16.6ms GPU 帧预算优化可视化器和可筛选的子系统台账，并配有一份无瑕的 `@media print` ATS 文档和纯文本副本。

- 受众：AAA 和独立游戏工作室的 CTO、技术总监、实时仿真团队，以及图形工程招聘人员。
- 目标：在引人入胜的交互式档案中展示罕见的底层 C++/Vulkan 性能工程影响力，同时保证 100% 干净的 ATS 解析和适合墨水打印的 PDF 输出。
- 基调：瑞士技术规格表——日光蓝图象牙色、锐利碳墨、表格化毫秒指标，以及零深色模式墨水膨胀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 提供清晰的顶部模式切换，在 `Interactive Dossier`（交互式 16.6ms Before-vs-After GPU Frame-Budget 时间线 + 可筛选的 Shipped Subsystems Ledger）和 `ATS Print View`（干净的线性单栏语义化简历）之间切换，并搭配无瑕的 `@media print` CSS，隐藏交互式 UI 栏，以输出干净的 A4/Letter PDF。
  - 实现一个真正的 `Copy Plain-Text ATS` 工具，组装干净的、适合招聘人员的纯文本，直接复制到剪贴板，并带有视觉确认 toast。

## 变量
- [CANDIDATE_NAME] — 虚构的引擎架构师全名（默认："Soren Lindqvist"）。虚构的首席图形工程师人设
- [ROLE_TITLE] — 头条工程职位名称（默认："Principal Game Engine & Rendering Architect"）。显示在候选人姓名正下方
- [LOCATION] — 城市与工作灵活性（默认："Seattle, WA · Hybrid / Remote"）。地理位置头部说明
- [EMAIL] — 虚构的联系邮箱（默认："soren.lindqvist@enginecv.example"）。用于一键复制邮箱
- [SPECIALTY] — 核心系统专长（默认："Vulkan Frame Graphs, Mesh Shaders & Fiber Job Systems"）。在高管摘要中突出显示
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/principal-game-engine-engineer-resume（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/principal-game-engine-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
