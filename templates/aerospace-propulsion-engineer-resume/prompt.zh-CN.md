> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 航空航天推进工程师简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份双模式交互式航空航天推进工程师档案，以及一份可直接打印的单栏 ATS 简历（[CANDIDATE_NAME]、'[ROLE_TITLE]'、'[LOCATION]'，专业方向 '[SPECIALTY]'）。它将可筛选的热点火试验活动台账、交互式 SVG 燃烧室压力遥测曲线，与一份无瑕的 `@media print` ATS 文档和纯文本副本融为一体。

- 受众：运载火箭推进副总裁、首席工程师、航空航天国防研发总监，以及技术招聘人员。
- 目标：以既引人入胜的交互式页面，又万无一失的 ATS PDF，呈现经核实的热点火试验资历、涡轮泵设计权威，以及硬件在环推进验证。
- 基调：瑞士航空航天技术规格表——日间技术象牙色、锐利石墨字体排印、表格化 bar/kN/Isp 遥测，以及干净、利于墨水打印的印刷保真度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个无缝的顶部模式切换，在 `Interactive Dossier`（交互式 Hot-Fire Chamber Pressure & Thrust Profile SVG + 可筛选的 Hardware & Test Campaign Matrix）和 `ATS Print View`（单栏语义化文档布局）之间切换，并使用无瑕的 `@media print` 样式隐藏交互式界面元素。
  - 包含一个真正的 `Copy Plain-Text ATS` 实用工具，生成适合招聘人员使用的结构化 ASCII/UTF-8 纯文本，直接复制到剪贴板，并带有视觉确认提示。

## 变量
- [CANDIDATE_NAME] — 虚构的推进工程师姓名（默认："Elena Marchetti, MS"）。虚构的首席火箭推进工程师人设
- [ROLE_TITLE] — 航空航天工程主标题（默认："Principal Liquid Rocket Propulsion Engineer"）。显示在候选人姓名下方
- [LOCATION] — 城市与搬迁说明（默认："Los Angeles, CA · On-Site / Test Stand"）。地理位置头部说明
- [EMAIL] — 虚构的联系邮箱（默认："elena.marchetti@propulsioncv.example"）。用于一键复制邮箱
- [SPECIALTY] — 核心推进工程方向（默认："LOX/Methalox Staged Combustion, Additive Chambers & Cryo Valves"）。在行政摘要中突出显示
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/aerospace-propulsion-engineer-resume（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/aerospace-propulsion-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
