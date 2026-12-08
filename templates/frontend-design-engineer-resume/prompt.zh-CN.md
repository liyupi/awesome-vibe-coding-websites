> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 前端设计工程师简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [CANDIDATE_NAME] 打造的双模式交互式在线简历与严格符合 ATS 标准的可打印 CV，[CANDIDATE_NAME] 是一位虚构的 [ROLE_TITLE]，常驻 [LOCATION]（[CANDIDATE_EMAIL]）。整体基于温暖的画廊纸张色（#FAF9F6）、清爽的卡片白（#FFFFFF）、石墨墨色（#141518）、精准钴蓝（#1D4ED8）、可用性翡翠绿（#059669），以及可选的深色黑曜石阅读模式（#111215），搭配 Space Grotesk + DM Sans + JetBrains Mono 字体排印。遵循 Resume Track 工艺标准：（1）粘性极简档案页眉，包含 [CANDIDATE_NAME] 字母组合标识、区块跳转（#experience Experience、#craft-proofs Live Craft、#projects Projects、#skills Skills）、浅色/深色切换、一键“Copy Email”，以及高可见度的主按钮“Print / Save ATS PDF”；（2）首屏清爽的编辑式简历主视觉，展示 [CANDIDATE_NAME]、[ROLE_TITLE]、简洁的两句工程工艺主张、实时可用性徽章（“Open to Staff / Principal Design Engineer roles”）、联系方式链接，以及 4 项经核实的头条指标（-48% Interaction Latency、42 Accessible Primitives Shipped、60fps Zero-Layout-Shift Motion、1.4M Weekly Active Users）；（3）可展开的职业经历账本（3 家虚构产品公司，采用相对任期标签，如“Current · 3 yrs”、“2.5 yrs”、“2 yrs”——零带日期的版权页脚——允许招聘人员展开/折叠详细的架构与影响要点）；（4）标志性的仅限网页的“Live Craft Proofs”实验台（在 @media print 中自动隐藏！），包含 3 个微小但真正可工作的交互式 UI 小部件，让访客一眼见证真实前端工艺：（a）交互式弹簧缓动可视化器与球体定位器，（b）实时 WCAG AA/AAA 令牌对比度检查器，以及（c）平滑的键盘可访问命令胶囊切换器；（5）可筛选的精选项目与技术写作（按 Design Systems / Motion / Accessibility / Tooling 筛选）+ 紧凑的技术技能矩阵与教育背景；（6）严格的 ATS 友好 @media print 样式表，输出一尘不染的 1–2 页高对比度黑白 A4/US Letter 简历，隐藏导航、深色模式背景和交互式小部件，保持每个经历区块干净不被拆分（`break-inside: avoid`）。所有个人数据集中在 src/content.ts 中，便于 2 分钟编辑。

- 受众：前端工程师、设计工程师、UI 架构师，以及有产品思维的全栈开发者，申请顶级产品团队。
- 目标：为技术求职者提供一份出色的交互式网页简历，向招聘经理现场证明工艺，同时一键导出招聘人员可用、100% ATS 可解析的 PDF。
- 语气：沉稳、利落、技术化、零自我——资深设计工程工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有简历数据（姓名、职位、链接、摘要、经历、指标、项目、技能、教育）集中放在 src/content.ts 中，以便求职者能在两分钟内完成自定义。
  - 包含一个严格的、对 ATS 友好的 @media print 样式表（@page { size: A4; margin: 14mm; }），在纯白背景上呈现清晰的黑色墨水，隐藏交互式网页组件/导航栏，自动展开所有经历条目，并强制 break-inside: avoid。

## 变量
- [CANDIDATE_NAME] — 候选人全名（默认："Clara Sato"）。虚构的高级前端设计工程师姓名
- [ROLE_TITLE] — 目标职位标题（默认："Staff Frontend Design Engineer"）。显示在简历顶部的简洁职位名称
- [LOCATION] — 城市与远程偏好（默认："Seattle · Remote / Hybrid"）。候选人所在城市及工作偏好
- [HEADLINE_METRIC] — 标志性影响力数据（默认："42 Accessible Primitives · 1.4M WAU"）。简短的、经核实的专业能力与规模证明语句
- [CANDIDATE_EMAIL] — 联系邮箱（默认："clara@clarasato.example"）。虚构的简历邮箱地址
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/frontend-design-engineer-resume（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/frontend-design-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
