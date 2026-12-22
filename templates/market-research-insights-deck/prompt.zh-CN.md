> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 市场调研洞察演示文稿

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
为虚构的气候科技与清洁出行研究机构 [BRAND] 打造一份杂志级 12 页年度市场调研与数据叙事演示文稿，标题为「[REPORT_TITLE]」。演示文稿包含醒目的单数字主视觉统计页、支持悬停提示与细分赛道切换的交互式多系列 SVG 折线图与柱状图、区域渗透率条形图、五大宏观趋势卡片、行动建议矩阵以及研究方法论。

- 目标受众：机构投资者、气候科技创始人、城市政策规划师及企业战略高管团队。
- 目标：以杂志编排质感与透明的方法论，清晰传达跨年度市场渗透趋势及五大可落地的宏观趋势。
- 语调：权威、清晰、实证导向、新闻杂志风格；明确标注为说明性研究模型测算数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL)、@fontsource/inter (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces (600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/ibm-plex-mono (400, 500, 600)。
  - 将所有研究数据集、区域渗透序列、宏观趋势、方法论信息与演讲者备注集中存储在 src/data/researchDeck.ts 中。
  - 在 src/index.css 中配置 @media print 并设置 @page { size: landscape; margin: 0; }，打印时隐藏工具栏控件并将全部 12 页幻灯片清晰分页输出（每页一张）。
  - 支持 URL hash 幻灯片路由追踪（#/slide/1..12）、键盘快捷键（方向键、Space、Home、End、G、N、F、Escape）以及移动端滑动翻页。

## 变量
- [BRAND] — 研究机构名称（默认：「青原政策研究院」）。虚构的气候与出行研究机构
- [REPORT_TITLE] — 年度报告标题（默认：「全球清洁出行与城市交通展望」）。封面主报告标题
- [HERO_STAT] — 核心头条指标（默认：「38.4%」）。在封面与核心数据页突出展示的主指标
- [SAMPLE_SCOPE] — 调研覆盖范围说明（默认：「42 个都市圈 · 2,180 支车队」）。展示于封面与方法论页的样本范围
- [LEAD_ANALYST] — 首席研究员（默认：「林栖博士，研究总监」）。虚构的首席作者
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/market-research-insights-deck（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/market-research-insights-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
