> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 网络安全事件事后复盘演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一套 10 页、16:9 的深色安全工程与 SRE 事故复盘演示文稿，具备键盘/触摸/网格导航、可折叠的演讲者备注、一页交互式 SVG 事故爆炸半径与时间线回放探索器、一页交互式 MTTD/MTTR 恢复曲线模拟器、一页可筛选的加固修复矩阵，以及横向 PDF 打印导出。

- 受众：CISO、工程副总裁、董事会审计委员会、企业安全审查人员，以及主持无责复盘简报的 SRE 事故指挥官。
- 目标：以无可置疑的工程严谨性，传达根因、爆炸半径遏制、对客户影响的诚实说明，以及具体的零信任修复方案。
- 语气：无责、干脆、取证式、透明且冷静——精确时间戳（`T+00m`）、零含糊其辞，并保持严谨的视觉层级。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [BRAND] — 工程组织（默认：“Aegis Cloud Platform”）。虚构的云平台或 SaaS 平台，负责发布该复盘报告
- [INCIDENT_ID] — 事件参考代码（默认：“INC-4092 · SEV-1 Postmortem”）。不含具体年份的事件标识符（无日历年）
- [COMMANDER] — 事件指挥官（默认：“Elena Rostova, Staff SRE Lead”）。虚构的事件指挥官姓名和职务
- [DURATION_HEADLINE] — 总影响时长（默认：“47 Minutes · Zero Data Exfiltration”）。面向高管的核心安抚性数字
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/cybersecurity-incident-postmortem-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
