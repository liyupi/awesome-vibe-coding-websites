> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 创业公司资金跑道工作室（Startup Financial Runway Studio）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个高管级瑞士现代主义创业公司财务运营模型与 36 个月现金跑道情景工作室，预载 '[COMPANY_STAGE]'（'[STARTING_CASH]'，[CURRENCY]）。采用清爽的董事会雪花石膏色（`#F8F9FB`）、纯白账本卡片、高管石墨色（`#0F172A`）、Base 钴蓝色（`#2563EB`）、上行/默认存活祖母绿色（`#059669`）以及下行/燃烧警报绯红色（`#DC2626`）进行样式设计，它运行一个真正的逐月 36 个月确定性财务模型（`M1..M36`，零日历日期！）：(1) **实时高管跑道与默认存活头部面板** — 动态计算 5 个高信号 KPI：**现金跑道（`22.5 mo` 或 `Default Alive ✓`）**、**M36 期末 ARR**、**当前净燃烧/月**、**燃烧倍数（`Net Burn / Net New ARR`）** 和 **盈亏平衡月份**；(2) **同步 3 情景对比舞台（`Base`、`Upside`、`Downside`）** — 清爽的交互式 SVG 双图表：(A) **36 个月现金余额与零现金悬崖轨迹**，同时叠加全部 3 条情景曲线，并带有发光的阴影融资注入标记和垂直的零现金/盈亏平衡标注，以及 (B) **月度 MRR 与总运营费用及净燃烧** 瀑布图/面积图，显示确切的默认存活交叉月份！；(3) **交互式部门招聘计划甘特图** — 12+ 个可编辑角色，按 `Engineering`、`Product & Design`、`Sales & GTM` 和 `G&A` 分组，创始人可以切换角色开/关、拖动/移动入职开始月份（`M1–M30`）、编辑年度基本工资 + 雇主负担百分比，或点击 `+ Add Role`，同时即时观察现金跑道和薪资占燃烧百分比的变化！；(4) **融资与稀释模拟器 + 完整 36 个月损益账本** — 切换可选的系列轮次（`Raise Amount $`、`Close Month M1–M24`、`Pre-Money Valuation $`），立即查看融资后所有权稀释百分比和跑道延长月数，同时附带完整的可滚动 M1–M36 损益与现金流表（新 MRR、扩展、流失 MRR、毛利润、薪资、云/AI COGS、营销、净燃烧、期末现金）；(5) 4 个完整创业公司预设（Seed AI DevTool、Series A B2B SaaS、High-Growth PLG Consumer、Profitable Bootstrapped Studio）、50 步撤销/重做，以及真正的离线导出（36 个月运营模型 `.csv`、JSON 情景保存/加载，以及 `@media print` 季度董事会更新 PDF）。

- 受众：创业公司创始人、CFO、财务负责人、风险投资者和独立 SaaS 运营者。
- 目标：让创始人对每一个新员工、CAC 变化或过桥轮次如何改变其现金跑道和通往默认存活的路径获得即时、清晰的可视化直觉。
- 语气：冷静的瑞士投资者董事会权威：整洁、高对比度、可信赖的定量精确性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-serif (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/inter（400、500、600）、@fontsource/ibm-plex-serif（500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/engine/ 中架构 13+ 个模块化 TypeScript 文件（runwayTypes.ts、operatingModel.ts 运行精确的 36 个月现金流、MRR 队列瀑布、含福利负担的薪资、云/AI 毛利率、Burn Multiple、Default-Alive 检测、Zero-Cash 月份插值与跨 Base/Upside/Downside 乘数配置的融资稀释）、src/presets/（startups.ts 包含 4 个细节丰富的初创公司原型，使用 M1–M36 / Q1–Q12 标签且零日历年！）、src/store/（runwayStore.ts 含 50 步撤销/重做与 localStorage）、src/components/（TopBar.tsx、DriversRail.tsx、RunwayOverviewView.tsx、CashRunwayChart.tsx、MrrBurnChart.tsx、HiringGanttView.tsx、LedgerTableView.tsx、BoardMemoView.tsx）和 src/exporters/（exportRunway.ts）。
  - 使交互式 Hiring Gantt 条形图真正可在 M1–M36 月份间拖拽/调整（外加用于触摸/键盘无障碍的直接 +/- 月份步进按钮），让创始人感受到对招聘节奏的真实触觉控制。
  - 在两个 SVG 图表上提供交互式悬停十字准线，显示悬停月份处精确的 M1–M36 Base/Upside/Downside 现金余额、MRR、净燃烧和员工人数。
  - 实现完整的离线导出：36 个月运营模型 `.csv`、JSON 场景保存/加载，以及 `@media print` 执行董事会更新 PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨所有 4 个初创公司预设、Hiring Gantt 编辑、融资轮次切换、36 个月账本表和导出进行彻底验证，零控制台错误。

## 变量
- [BRAND] — 金融平台名称（默认：“RunwayCraft”）。虚构的创始人金融工作室名称
- [COMPANY_STAGE] — 默认初创企业原型（默认：“Seed AI DevTool”）。初始加载的初创企业模型
- [STARTING_CASH] — 起始资金徽章（默认：“$3.4M Treasury”）。初始现金余额显示标签
- [CURRENCY] — 运营货币（默认：“USD”）。财务模型的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/startup-financial-runway-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/startup-financial-runway-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
