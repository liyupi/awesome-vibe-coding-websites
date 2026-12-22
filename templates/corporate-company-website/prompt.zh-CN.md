> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 企业集团官网

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
为多元化虚构工业集团 [BRAND]（股票代码：[TICKER]，总部位于 [HQ_CITY]，由首席执行官 [CEO_NAME] 领衔）构建一套采用 Hash 路由的多页面企业集团官网，业务横跨先进材料、电气化轨道交通系统与电网级储能三大板块。整站将风格统一的暮色工业建筑摄影与深海军蓝、信号青绿、暖白及氧化铜强调色融为一体，完整覆盖集团概览、投资者关系、可持续发展、新闻中心、管理层与人才招聘，以及按咨询类型智能分流的联系页面。

- 目标受众：机构投资者、市政轨道与电力公用事业采购负责人、可持续发展分析师、潜在工程研发人才以及行业媒体。
- 核心目标：从第一帧即传递建筑级公信力与运营透明度——以满幅暮色轨道主图与精炼宣言开篇，继而呈现可交互验证的图表、全球区域办公室、进度圆环与分流联系表单。
- 语气风格：沉稳、权威、以工程实力为核心的企业叙事——具体到产能吨位、兆瓦时储能规模与事业部指标，同时在每项财务数据上明确标注「示意样本数据」提示。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 6 张生成的暮色建筑 WebP 摄影下载至 public/images/，并通过相对路径 ./images/<name>.webp 引用。
  - 将全部业务板块、区域办公室、财务样本序列、可持续发展目标、新闻稿件、管理层履历及热招职位统一存放在 src/data/corporateData.ts 中，并关联 [BRAND]、[TICKER]、[HQ_CITY] 与 [CEO_NAME]。
  - 在每一张股价图表、季度财务表及财务 KPI 指标上明确渲染「示意样本数据」徽章。

## 变量
- [BRAND] — 工业集团名称（默认值：「瓦尔肯工业集团」）。虚构的多元化工业集团名称
- [TICKER] — 示例股票代码（默认值：「VLKN」）。4 字母虚构交易所股票代码
- [HQ_CITY] — 总部所在城市（默认值：「苏黎世」）。集团主总部所在城市
- [CEO_NAME] — 首席执行官姓名（默认值：「亨里克·林德霍姆」）。虚构集团 CEO 姓名
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/corporate-company-website（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/corporate-company-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
