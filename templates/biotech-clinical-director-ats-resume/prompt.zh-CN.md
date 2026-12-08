> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 生物技术临床总监 ATS 简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个双模式交互式生物技术临床高管档案，以及一份适合打印的单栏 ATS 简历（[CANDIDATE_NAME]、'[ROLE_TITLE]'、位于 '[LOCATION]'、专注领域 '[PRIMARY_AREA]'）。包含可筛选的 I–III 期临床试验组合矩阵、监管批准记录、领导履历、发表成果，以及即时 ATS 纯文本复制与 PDF 打印功能。

- 受众：生物技术高管猎头合作伙伴、首席医学官、临床阶段生物制药董事会，以及生命科学招聘委员会。
- 目标：以既吸引招聘人员、又便于交互查阅的档案，以及一份坚不可摧的 ATS 打印简历，来呈现深厚的 I–III 期临床试验领导经验与监管批准实证。
- 基调：医学期刊专著结合瑞士编辑式的精准——宁静的象牙纸色、深临床云杉绿所传递的权威感、高可读性的字体排版，以及零视觉杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/source-serif-4 (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/source-serif-4（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 实现一个无缝的顶部工具栏，在 `Interactive Dossier`（可筛选的试验组合表格、可展开的项目影响摘要、治疗领域筛选器）和 `ATS Print View`（使用简洁标题和项目符号列表的单栏语义文档布局）之间切换，并配合清晰的 `@media print` CSS 隐藏交互式 UI 界面元素，使 `window.print()` 生成一份无瑕的 1–2 页高管 PDF。
  - 包含一个真正的 `Copy Plain-Text ATS` 按钮，生成格式整洁的 ASCII/UTF-8 ATS 就绪纯文本版本，直接复制到剪贴板，并带有视觉确认提示。

## 变量
- [CANDIDATE_NAME] — 虚构的临床高管全名（默认：“Dr. Clara Lindholm, MD PhD”）。虚构的医学总监人设
- [ROLE_TITLE] — 高管临床职称（默认：“Senior Director, Global Clinical Development”）。候选人姓名下方的主标题
- [LOCATION] — 所在地与流动说明（默认：“Boston, MA · Hybrid / Global”）。城市与搬迁说明
- [EMAIL] — 虚构的职业邮箱（默认：“clara.lindholm@clinicaldossier.example”）。用于一键复制邮箱
- [PRIMARY_AREA] — 核心治疗领域专长（默认：“Autoimmune Biologics & Rare Neurology”）。在摘要与资质中突出显示
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/biotech-clinical-director-ats-resume（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/biotech-clinical-director-ats-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
