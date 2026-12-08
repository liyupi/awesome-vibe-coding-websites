> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 可持续发展 ESG 影响力报告演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造一份清晰锐利的编辑式数据新闻风格 12 页 16:9 可持续发展与 ESG 影响报告演示文稿。[BRAND] 是一家虚构的循环材料与建筑五金公司，报告其 [FACILITY_COUNT] 个生产场地实现了 [CARBON_REDUCTION] 的运营碳减排。整体以雪花石膏亚麻色（#F3F5F0）、深森林冠层色（#18362B）、鼠尾草苔藓色（#4D7C5D）、日光赭石色（#C78D2C）和陶土风险强调色（#B4533C）为基调，搭配 Fraunces + DM Sans + JetBrains Mono 字体排印。内容贯穿 12 页可快速浏览的 16:9 幻灯片：（01）影响报告专著封面（[BRAND]、[REPORT_TITLE]、植物几何线描 SVG、零日历年）；（02）执行重要性（Materiality）与影响论点；（03）头条 ESG 记分卡（[CARBON_REDUCTION]、86% 可再生电力、94% 包装循环性、100% 一级供应商已审计）；（04）范围 1、2 和 3 排放分解（简洁的 SVG 比例条形图与环形遥测图，显示 8% 范围 1、14% 范围 2、78% 范围 3 价值链）；（05）标志性互动幻灯片——范围 1/2/3 净零脱碳路径计算器（拖动滑块调整可再生电网采用率 50%–100%、车队与货运电气化 20%–100%、再生原料占比 30%–95%，实时更新 SVG 基线 vs 干预排放轨迹曲线，贯穿基线 → 第一阶段 → 第二阶段 → 第三阶段 → 净零地平线，显示避免的 tCO2e、剩余碳抵消需求以及目标达成状态徽章）；（06）各设施的可再生能源与微电网转型；（07）循环包装与零填埋分流流程 SVG；（08）供应链审计与道德矿产可追溯性；（09）闭环水资源管理与流域恢复；（10）劳动力公平、安全与生活工资透明度；（11）治理监督与独立鉴证范围；（12）开放数据附录与可持续发展服务台（[ESG_EMAIL]），附打印为 PDF 按钮。完整的演示者人体工学：方向键/空格/Home/End 键、触摸滑动、底部进度轨、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及清晰的 @media print 16:9 横向 PDF 导出。

- 受众：可持续发展负责人、ESG 顾问、气候科技创始人，以及发布年度影响报告的企业传播团队。
- 目标：将密集的可持续发展指标转化为一份引人入胜、可验证的编辑式数据新闻演示文稿，并配备互动脱碳建模器，让净零权衡生动呈现。
- 语调：透明、扎实、编辑式、证据驱动——严肃的气候新闻风格，摒弃漂绿陈词滥调。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）以及 @fontsource/jetbrains-mono（400、500）。
  - 将所有 12 张幻灯片、Scope 1/2/3 基准排放数值、交互式路径公式以及演讲者备注集中放在 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将全部 12 张 16:9 幻灯片以每页横向一页的方式清晰渲染，并隐藏 UI 界面元素。

## 变量
- [BRAND] — 公司名称（默认："Sylva Materials"）。虚构的可持续制造或材料品牌
- [REPORT_TITLE] — 影响力报告标题（默认："Circular Operations & Carbon Ledger"）。4-6 个词的可持续发展影响力报告标题
- [CARBON_REDUCTION] — 头条减排指标（默认："-42% Carbon Intensity"）。头条碳强度指标
- [FACILITY_COUNT] — 运营足迹（默认："6 Zero-Landfill Sites"）。设施范围摘要
- [ESG_EMAIL] — 可持续发展部门邮箱（默认："impact@sylvamaterials.example"）。虚构的 ESG 报告联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/sustainability-esg-impact-report-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/sustainability-esg-impact-report-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
