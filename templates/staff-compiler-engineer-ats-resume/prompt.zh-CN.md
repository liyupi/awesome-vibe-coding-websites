> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 资深编译器工程师 ATS 简历

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款双模式交互式资深编译器工程师技术档案与打印就绪单栏 ATS 简历（[CANDIDATE_NAME]，「[ROLE_TITLE]」，「[LOCATION]」，专长「[SPECIALTY]」）。内置交互式 SSA IR 优化 Pass 流水线对比器、可筛选的编译器子系统台账，以及带有纯文本一键复制功能的无瑕 `@media print` ATS 文档。

- 目标受众：AI 芯片编译器负责人、编程语言运行时团队、系统工程副总裁及技术招聘官。
- 核心目标：以兼具交互感染力的技术档案与稳妥可靠的 ATS PDF 两种形式，展现稀缺的编译器中端优化、寄存器分配与内核代码生成成果。
- 整体调性：瑞士技术规格说明书——日间蓝图像牙纸底色、锐利碳黑墨色、等宽对齐的加速比指标（`+1.42× geomean`），以及省墨清晰的打印样式。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建利落的顶部模式切换器，可在「交互档案」（含交互式 SSA IR 优化 Pass 流水线检视器，逐步展示 IR 片段差异与时钟周期降幅 + 可筛选的已交付子系统台账）与「ATS 打印视图」（单栏语义化简历排版）之间切换，并配合无瑕的 `@media print` CSS 隐藏交互操作栏。
  - 内置真实的「复制纯文本 ATS」工具，将整洁、可直接供招聘方使用的结构化纯文本直接写入剪贴板，并弹出视觉确认提示。

## 变量
- [CANDIDATE_NAME] — 虚构编译器工程师姓名（默认：「周明远」）。虚构的资深编译器工程师人设
- [ROLE_TITLE] — 编译器工程核心头衔（默认：「资深编译器与优化运行时工程师」）。显示于候选人姓名下方
- [LOCATION] — 所在城市与办公方式（默认：「上海 / 深圳 · 混合办公 / 远程」）。页眉地域说明
- [EMAIL] — 虚构联系邮箱（默认：「mingyuan.zhou@compilercv.example」）。用于一键复制邮箱
- [SPECIALTY] — 核心编译器专长方向（默认：「SSA 中端优化、图着色寄存器分配与分层 JIT」）。在个人摘要中重点呈现
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/staff-compiler-engineer-ats-resume（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/staff-compiler-engineer-ats-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
