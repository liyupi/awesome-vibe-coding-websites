> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 应用密码学家研究简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份双模式交互式应用密码学研究员档案，以及一份可直接打印的单栏 ATS/学术简历（[CANDIDATE_NAME]、'[ROLE_TITLE]'、'[LOCATION]'，专业方向 '[SPECIALTY]'）。包含交互式证明系统基准矩阵、可筛选的带 BibTeX 复制的出版物台账、经审计的开源 crate，以及无瑕的 `@media print` PDF 导出。

- 受众：密码学研究实验室、协议安全团队、学术招聘委员会，以及深科技研发创始人。
- 目标：在交互式档案与坚不可摧的 ATS 打印简历中，同时展示严谨的理论密码学出版物与经审计的常数时间系统工程。
- 基调：数学研究专著——宁静的象牙纸色、深邃的学术靛蓝权威感、清晰的衬线标题、干净的渐近复杂度标签，以及零视觉噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/source-serif-4 (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/source-serif-4（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个清晰的顶部模式切换，在 `Interactive Dossier`（交互式 Proof-System Benchmark 比较器 + 可筛选的 Publications Ledger，带一键 Copy BibTeX 抽屉）和 `ATS Print View`（单栏线性学术/ATS CV）之间切换，并搭配无瑕的 `@media print` CSS 隐藏交互式 UI 栏。
  - 包含真正的 `Copy Plain-Text ATS` 和 `Copy PGP Fingerprint` 按钮，并带有视觉确认 toast。

## 变量
- [CANDIDATE_NAME] — 虚构密码学家的全名（默认："Dr. Henrik Lindstrom"）。虚构的密码学研究人物设定
- [ROLE_TITLE] — 主标题研究头衔（默认："Principal Applied Cryptographer & Protocol Architect"）。显示在候选人姓名下方
- [LOCATION] — 城市与远程灵活性（默认："Stockholm · Remote / Europe"）。地理位置页眉注释
- [EMAIL] — 虚构的专业邮箱（默认："henrik.lindstrom@cryptocv.example"）。用于一键复制邮箱
- [SPECIALTY] — 核心密码学研究领域（默认："Succinct Zero-Knowledge Proofs, Threshold MPC & Post-Quantum Lattices"）。在研究陈述中高亮显示
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/applied-cryptographer-research-cv（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/applied-cryptographer-research-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
