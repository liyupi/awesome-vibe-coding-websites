> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 航空航天推进工程师简历

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款双模式交互式航空航天推进工程师技术档案与可打印单栏 ATS 简历（[CANDIDATE_NAME]，头衔「[ROLE_TITLE]」，所在地「[LOCATION]」，专长「[SPECIALTY]」）。将可筛选的热试车台账、交互式 SVG 燃烧室压强遥测曲线与无瑕的 `@media print` ATS 打印文档及纯文本复制合二为一。

- 目标受众：运载火箭推进系统副总裁、总工程师、航空航天防务研发总监及技术招聘官。
- 目标：同时通过高辨识度的交互式工程档案页与稳健的 ATS 打印 PDF，呈现经热试车验证的飞行履历、涡轮泵设计权威性与硬件在环推进实绩。
- 语调：瑞士航空航天技术规格书质感——日光技术象牙纸、刀锋般锐利的石墨排版、表格式 bar/kN/Isp 遥测参数，以及清晰省墨的纸面打印保真度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现流畅的顶部双模式切换，在`交互式工程档案`（含交互式热试车室压与推力曲线 SVG + 可筛选硬件与试车台账矩阵）和`ATS 打印视图`（单栏语义化文档排版）间无缝切换，并配置洁净的 `@media print` 样式隐藏所有交互控件。
  - 内置真实的`复制纯文本 ATS`工具，生成结构清晰、招聘系统友好的 ASCII/UTF-8 纯文本一键复制到剪贴板，并弹出视觉确认提示。

## 变量
- [CANDIDATE_NAME] — 虚构推进工程师姓名（默认：「林知遥，硕士」）。虚构的首席火箭推进工程师人设
- [ROLE_TITLE] — 航空航天工程核心头衔（默认：「首席液体火箭推进工程师」）。显示在候选人姓名下方
- [LOCATION] — 城市与到岗说明（默认：「上海 · 现场研发 / 试车台」）。页眉地理信息
- [EMAIL] — 虚构联系邮箱（默认：「lin.zhiyao@propulsioncv.example」）。用于一键复制邮箱
- [SPECIALTY] — 核心推进工程研究方向（默认：「液氧/甲烷分级燃烧循环、增材制造推力室与低温阀门」）。在顶部摘要中重点突出
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/aerospace-propulsion-engineer-resume 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/aerospace-propulsion-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
