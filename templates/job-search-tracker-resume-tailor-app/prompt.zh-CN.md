> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 求职追踪简历定制应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个实用、日常可用的求职 CRM 与实时 ATS 简历定制工作室，面向 [BRAND]（[CANDIDATE_NAME]）。在 1440x900 下首屏即打开一个内容丰富的、预填充的职业工作区（加载时绝不为空）：(1) 精准 56px 顶部导航栏（在 @media print 中隐藏）：公文包勾选徽标 + [BRAND]、3 个主模式标签页（'Pipeline Kanban' / 'JD Keyword Tailor' / 'Printable ATS CV'）、实时 Pipeline KPI 胶囊（'8 Active · 3 Interviews · 84% Avg Match'）、'+ Add Role' 模态按钮，以及 'Print Tailored PDF' CTA（`window.print()`）；(2) Pipeline Kanban 视图：4 列（Wishlist / Applied / Interview / Offer），预置 8 个逼真的虚构申请（例如 Senior Frontend Engineer @ NordGrid、Staff Product Engineer @ VervePay、Design Systems Lead @ Loomcraft、Platform Architect @ Kestrel Cloud——零真实雇主、零日历年份），显示薪资范围、实时 ATS Match % 徽章、下一步行动标签、一键阶段移动按钮，以及点击打开的 Role Detail Drawer（完整 JD 文本、Interview Prep 清单项、自定义备注，以及 'Tailor Resume for This Role' 快捷入口）；(3) 实时 JD 关键词匹配分析器与 Bullet Tailor 视图：分屏工作区，左侧面板显示当前角色的粘贴/可编辑职位描述（带有即时自定义粘贴文本域！），右侧面板运行真实的客户端关键词提取，将 JD 术语与 [CANDIDATE_NAME] 的主简历条目进行比对——显示动画 SVG Match Score Ring（0-100%）、绿色 Matched Keyword 标签、琥珀色 Missing Keyword 标签，以及交互式复选框，用于将角色相关经历条目切换/固定到定制简历中；(4) 可打印 ATS 简历预览视图：渲染 [CANDIDATE_NAME] 的动态定制简历，反映所有已固定条目和高亮技能，并由严格的 @media print A4/US Letter 纯白纸黑字 CSS 支持，因此点击 'Print / Save PDF' 即可输出干净的 1 页 ATS 简历。所有申请、准备清单、自定义 JD 和条目选择都干净地持久化在 localStorage 中。

- 受众：活跃求职者、软件工程师、产品经理，以及管理多个申请并按角色定制 ATS 简历的职业教练。
- 目标：交付一个不可或缺、零后端的求职工作区，让 Kanban 跟踪、实时 JD 关键词差距分析和可打印的定制 ATS 简历无缝协同工作。
- 语气：专注、赋能、结构化、清晰明了——平静的职业推进感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 实现 src/lib/atsMatcher.ts，从任何粘贴的职位描述中提取领域/技术关键词，并针对候选人当前激活的简历要点计算实时匹配百分比、已匹配标签和缺失的差距技能。
  - 在 src/index.css 中编写严格的 @media print CSS，隐藏导航外壳、看板（Kanban board）和抽屉，使打印时仅输出干净白色的 1 页 ATS 定制简历。
  - 在 src/content.ts 中集中管理初始申请、候选人主简历数据和准备清单；将所有用户编辑持久化到 localStorage。

## 变量
- [BRAND] — 求职工作区名称（默认："RolePilot"）。虚构的求职跟踪与简历定制应用名称
- [CANDIDATE_NAME] — 默认求职者姓名（默认："Maya Alvarez"）。虚构的候选人全名
- [TARGET_ROLE] — 目标职位名称（默认："Senior Product Engineer"）。目标职位标题
- [CANDIDATE_EMAIL] — 候选人简历邮箱（默认："maya@alvarez-dev.example"）。显示在定制简历上的虚构邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/job-search-tracker-resume-tailor-app（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/job-search-tracker-resume-tailor-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
