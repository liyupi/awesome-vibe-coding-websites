> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 管理咨询战略演示文稿

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
由 [BRAND] 为 [CLIENT_NAME] 编制的 12 页董事会级管理咨询战略网页演示文稿，系统阐述面向 [INDUSTRY_SECTOR] 的 [ENGAGEMENT_TITLE]，旨在达成 [TARGET_UPLIFT] 的财务提升目标。内置完整键盘与触控滑动翻页、按 G 呼出缩略图总览网格、按 N 展开带实时计时器的演讲者备注抽屉、按 F 切换全屏演示、精准 16:9 导出 PDF 打印样式表，以及可交互切换情景的 EBITDA 利润率瀑布桥图表。

- 目标受众：审阅企业扭亏或增长战略方案的董事会成员、高管团队、企业战略负责人及咨询合伙人。
- 目标：在浏览器中直接进行严谨、数据驱动的高管战略汇报，支持现场交互式情景压力测试与零阻力一键导出 PDF。
- 语调：权威、利落、证据先行、严守金字塔原理，具备董事会汇报级的专业水准。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/newsreader (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/newsreader（500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 将全部 12 页幻灯片的行动标题、数据表、瀑布情景数据、演讲者备注与元数据集中维护在由模板变量驱动的单一模块 src/content.ts 中。
  - 在 src/index.css 中编写完善的 @media print 打印样式表，使用 @page { size: 16in 9in landscape; margin: 0; }，隐藏全部界面外框、工具栏与备注，并通过 break-after: page 将 12 页幻灯片以每页一帧横向 16:9 的形式清晰导出为 PDF。
  - 确保当前幻灯片在 1440x900 桌面视口内完整居中容纳（16:9 舞台内部零溢出），并在 390x844 移动端优雅折排为易读卡片且零横向溢出。

## 变量
- [BRAND] — 咨询公司名称（默认：「奥尔德与万斯咨询」）。原创虚构战略咨询机构名称。
- [CLIENT_NAME] — 客户企业名称（默认：「北星家居」）。原创虚构客户企业。
- [ENGAGEMENT_TITLE] — 战略报告标题（默认：「2027 供应链利润率提升与扭亏战略计划」）。董事会核心演示主题。
- [INDUSTRY_SECTOR] — 所属行业（默认：「全渠道专业零售」）。业务所在行业背景。
- [TARGET_UPLIFT] — 核心财务目标（默认：「+460 bps EBITDA 利润率（+$54.2M）」）。顶层财务价值提升目标。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/management-consulting-strategy-deck（默认：yes；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请围绕新内容重写所有标题、段落、标签与画面表述，并保持相同的篇幅、语调与结构。布局、色彩、字体排版与动效保持原样。
请将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/management-consulting-strategy-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
