> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 量子计算硬件路线图演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一套 10 页、16:9 的深度物理学编辑风格超导量子计算硬件路线图演示文稿，具备键盘/触摸/网格导航、可折叠的演讲者备注、一个交互式 SVG 表面码量子比特晶格探索器幻灯片、一个交互式 300K->15mK 稀释制冷机热级检查器幻灯片、一个逻辑量子比特扩展曲线幻灯片，以及横向 PDF 打印导出功能。

- 受众：深度科技风投基金、国家研究实验室合作伙伴、药物模拟团队，以及量子系统咨询委员会。
- 目标：以博物馆级的演示工艺，传达可信的纠错物理、低温系统工程和容错扩展里程碑。
- 基调：严谨的实验物理学——冷静、精确，在低温黑曜石般的暗色背景上散发深邃光芒，且不带有科幻式的炒作。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist` 中的静态文件。无后端、无服务端代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [BRAND] — 量子公司名称（默认：“CryoLattice Quantum”）。虚构的超导量子硬件公司
- [PROCESSOR_NAME] — 旗舰 QPU 名称（默认：“CL-256 Fluxonium Processor”）。主打量子芯片架构名称
- [CHIEF_PHYSICIST] — 首席量子架构师（默认：“Dr. Clara Lindholm, Chief Quantum Physicist”）。虚构的首席科学家姓名与职位
- [GATE_FIDELITY] — 头条门保真度（默认：“99.82% Two-Qubit Fidelity”）。旗舰实测双量子比特保真度指标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/quantum-computing-hardware-roadmap-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/quantum-computing-hardware-roadmap-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
