> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 资深编译器工程师 ATS 简历

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份双模式交互式员工编译器工程师档案，以及一份可直接打印的单栏 ATS 简历（[CANDIDATE_NAME]、'[ROLE_TITLE]'、'[LOCATION]'，专长 '[SPECIALTY]'）。包含一个交互式 SSA IR 优化 pass 流水线比较器、一个可筛选的编译器子系统台账，以及一份无瑕的 `@media print` ATS 文档，并附纯文本副本。

- 受众：AI 芯片编译器负责人、编程语言运行时团队、系统工程技术副总裁，以及技术招聘人员。
- 目标：在引人入胜的交互式页面和万无一失的 ATS PDF 中，同时展示罕见的编译器中端、寄存器分配和内核代码生成影响力。
- 基调：瑞士技术规格表——日光蓝图象牙色、锐利碳墨、表格化加速指标（`+1.42× geomean`），以及无瑕的墨水友好打印样式。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个清晰的顶部模式切换，在 `Interactive Dossier`（交互式 SSA IR 优化 Pass 流水线检查器，展示逐步 IR 片段差异与周期缩减 + 可筛选的已交付子系统台账）和 `ATS Print View`（单栏语义化简历布局）之间切换，并搭配无瑕的 `@media print` CSS 隐藏交互式 UI 栏。
  - 包含一个真正的 `Copy Plain-Text ATS` 工具，组装干净、招聘者可用的结构化文本，直接复制到剪贴板，并带有视觉确认 toast。

## 变量
- [CANDIDATE_NAME] — 虚构的编译器工程师全名（默认：“Tomasz Kowalski”）。虚构的资深编译器工程师人设
- [ROLE_TITLE] — 醒目的编译器工程职位标题（默认：“Staff Compiler & Optimizing Runtime Engineer”）。显示在候选人姓名下方
- [LOCATION] — 城市与工作灵活性（默认：“Zurich / Munich · Hybrid / Remote”）。地理位置头部注释
- [EMAIL] — 虚构的联系邮箱（默认：“tomasz.kowalski@compilercv.example”）。用于一键复制邮箱
- [SPECIALTY] — 核心编译器专长（默认：“SSA Middle-End Optimizations, Graph-Coloring RegAlloc & Tiered JITs”）。在摘要中突出显示
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/staff-compiler-engineer-ats-resume（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/staff-compiler-engineer-ats-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
