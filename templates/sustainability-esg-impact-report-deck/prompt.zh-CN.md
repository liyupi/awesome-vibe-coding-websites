> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 可持续发展 ESG 影响力报告演示文稿

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
面向 [BRAND]（一家虚构的循环材料与建筑五金企业）打造的利落编辑级数据新闻风格 12 页 16:9 可持续发展与 ESG 影响力报告演示文稿，呈现其旗下 [FACILITY_COUNT] 实现 [CARBON_REDUCTION] 运营碳减排的成果。视觉以雪花亚麻白（#F3F5F0）、深林冠绿（#18362B）、鼠尾草苔绿（#4D7C5D）、太阳赭黄（#C78D2C）与赤陶风险强调色（#B4533C）为基底，搭配 Fraunces + DM Sans + JetBrains Mono 字体体系。内容流畅贯穿 12 页清晰易读的 16:9 幻灯片：（01）影响力报告专刊封面（[BRAND]、[REPORT_TITLE]、植物几何线条艺术 SVG，不含任何具体日历年份）；（02）高管实质性议题与影响力核心论点；（03）核心 ESG 计分卡（[CARBON_REDUCTION]、86% 可再生电力、94% 包装循环率、100% 一级供应商审计覆盖）；（04）范围 1、2 与 3 排放拆解（简洁的 SVG 比例条与环形遥测图，呈现 8% 范围 1、14% 范围 2、78% 范围 3 价值链排放）；（05）标志性交互页——范围 1/2/3 净零脱碳路径计算器（拖动可再生电网采用率 50%–100%、车队与货运电气化率 20%–100% 以及再生原料占比 30%–95% 滑块，实时更新基准线 vs 干预路径 SVG 排放轨迹曲线，横跨「基准线 → 第一阶段 → 第二阶段 → 第三阶段 → 净零目标」，并同步显示避免排放的 tCO2e、残余碳抵消需求及「目标达成」状态徽章）；（06）各工厂可再生能源与微电网转型；（07）循环包装与零填埋分流流程图 SVG；（08）供应链审计与合乎伦理的矿物可追溯性；（09）闭环水资源管理与流域修复；（10）员工公平、安全与体面薪酬透明度；（11）公司治理监督与独立鉴证范围；（12）开放数据附录与可持续发展联络台（[ESG_EMAIL]），附带打印为 PDF 按钮。完整的演讲者人机交互支持：方向键/空格键/Home/End 键翻页、触控滑动、底部进度条、G 键总览网格、N 键演讲者备注 + 实时计时器、F 键全屏，以及清晰的 @media print 16:9 横向 PDF 导出。

- 受众：发布年度影响力报告的可持续发展负责人、ESG 顾问、气候科技创始人与企业传播团队。
- 目标：将高密度的可持续发展指标转化为引人入胜、可核验的编辑级数据新闻演示文稿，通过交互式脱碳建模器生动呈现净零路径中的权衡取舍。
- 调性：透明、务实、编辑级质感、证据驱动——严肃的气候新闻报道风格，杜绝「漂绿」陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 将全部 12 页幻灯片内容、范围 1/2/3 基准排放数据、交互路径计算公式与演讲者备注集中维护在 src/content.ts 中。
  - 包含专用的 @media print 样式表，将全部 12 页 16:9 幻灯片清晰排版为每页一张横向页面并隐藏界面控件栏。

## 变量
- [BRAND] — 公司名称（默认：「森野新材」）。虚构的可持续制造或材料品牌
- [REPORT_TITLE] — 影响力报告标题（默认：「循环运营与碳排放总账」）。4-6 词左右的可持续发展影响力报告标题
- [CARBON_REDUCTION] — 核心减排指标（默认：「-42% 碳排放强度」）。核心碳强度指标
- [FACILITY_COUNT] — 运营生产规模（默认：「6 座零填埋生产基地」）。生产基地范围摘要
- [ESG_EMAIL] — 可持续发展联络邮箱（默认：「impact@senyematerials.example」）。虚构的 ESG 报告联系邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/sustainability-esg-impact-report-deck 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/sustainability-esg-impact-report-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
