> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 工程副总裁高管简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [NAME]（[ROLE]，所在地 [LOCATION]，联系方式 [EMAIL]、[HANDLE]）打造的高管级编辑式双模式网页档案，以及一份单页 ATS 打印 PDF 简历。将可交互的 Strategic Lens Filter（战略视角筛选器）与可点击的 Executive Case-Study Drawers（高管案例研究抽屉）相结合，并配以无瑕的单页 `@media print` ATS PDF 版式。

- 目标受众：B 轮到 D 轮初创公司 CEO、高管寻访合伙人、风险投资董事会董事，以及正在准备 VP/CTO 职位的工程高管。
- 目标：在 10 秒内传达沉稳的高管高度、组织建设履历、P&L 熟练度与企业级可靠性掌控力——无论在线浏览还是打印成一份清晰、可直接呈交董事会的单页 PDF。
- 语调：高管档案专著——沉稳的编辑式衬线权威感、量化的组织/ARR 指标、零行话废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 `@media print` 样式表，在排版一份清晰单页 Letter/A4 ATS 高管简历时隐藏交互式顶部控件、镜头筛选胶囊和抽屉。

## 变量
- [NAME] — 高管全名（默认："Marcus Lindholm"）。虚构的高管候选人姓名
- [ROLE] — 高管头衔与领域（默认："VP of Engineering · High-Scale B2B Infrastructure"）。主要领导者标题
- [LOCATION] — 城市及差旅/远程说明（默认："San Francisco · Global Distributed Orgs"）。候选人所在地行
- [EMAIL] — 高管联系邮箱（默认："marcus@lindholm.exec"）。用于复制邮件操作和打印版报头
- [HANDLE] — 写作或顾问站点标识（默认："lindholm.exec/principles"）。显示在联系栏中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/vp-of-engineering-executive-resume（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/vp-of-engineering-executive-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
