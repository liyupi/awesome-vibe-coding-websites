> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 量化研究员双模式简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份为 [CANDIDATE_NAME]（'[ROLE_TITLE]'、'[LOCATION_LINE]'、'[EMAIL_HANDLE]'、'[HEADLINE_METRIC]'）打造的极致锐利的双模式瑞士机构风格简历。可在交互式编辑研究模式（可展开的策略档案、匿名化的 Sharpe/turnover SVG、BibTeX 论文副本、能力筛选器）与严格单栏 ATS / 打印 PDF 模式之间无缝切换，并支持一键复制纯文本 ATS 版本。

- 受众：量化研究员、算法交易员、机器学习博士科学家，以及审阅技术档案的买方量化招聘人员。
- 目标：传达无可置疑的数学严谨性与机构式的沉稳气质，同时保持 100% 可被 ATS 解析，并在打印为 1 页或 2 页 PDF 时依然洁净无瑕。
- 基调：苏黎世机构排版风格——清晰的衬线/无衬线层级、档案纸张般的克制、零技能条花招，以及数学上的清晰性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/source-serif-4（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/source-serif-4（500、600、700）、@fontsource/inter（400、500、600、700）以及 @fontsource/jetbrains-mono（400、500、600）。
  - 编写真正的 `@media print` CSS 规则，隐藏所有交互式工具栏/抽屉，并在 `window.print()` 时无缝渲染出清晰单栏的 A4/Letter 学术机构简历；同时提供真正的一键复制纯文本 ATS 简历生成器，以及为每篇出版物提供一键复制 BibTeX 引用。
  - 绝不在职位、学位或出版物上使用日历年份——使用简洁的任期与卷册描述符（`Current · 4 yrs`、`Prior · 3 yrs`、`PhD · 5 yrs`、`Monograph Vol. IV`）。

## 变量
- [CANDIDATE_NAME] — 研究员全名（默认："Dr. Adrian Lindqvist"）。虚构的量化研究员姓名
- [ROLE_TITLE] — 目标机构头衔（默认："Staff Quantitative Researcher · Market Microstructure"）。候选人姓名下方的副标题
- [LOCATION_LINE] — 所在地与工作授权（默认："New York & Zurich · US / EU Authorized"）。页眉元数据行
- [EMAIL_HANDLE] — 直接联系邮箱（默认："adrian.lindqvist@stochastic-cv.org"）。页眉联系链接
- [HEADLINE_METRIC] — 关键匿名化影响力摘要（默认："2.8 Live Net Sharpe · 14µs C++20 Path · 7 Papers"）。高管亮点行
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/quantitative-researcher-dual-mode-cv（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/quantitative-researcher-dual-mode-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
