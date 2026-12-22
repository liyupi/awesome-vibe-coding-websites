> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创业公司财务跑道工作室

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一套高管级瑞士现代主义创业公司财务运营模型与 36 个月现金跑道推演工作室，预加载「[COMPANY_STAGE]」（「[STARTING_CASH]」，[CURRENCY]）。整体采用利落的董事会议室雪花石膏白（`#F8F9FB`）、纯白账簿卡片、高管石墨黑（`#0F172A`）、基准钴蓝（`#2563EB`）、乐观/自负盈亏祖母绿（`#059669`）与悲观/烧钱预警绯红（`#DC2626`），运行真实的逐月 36 个月确定性财务模型（`M1..M36`，零日历日期！）：(1) **实时高管现金跑道与自负盈亏（Default-Alive）抬头面板** — 动态测算 5 项高信号核心 KPI：**现金跑道（`22.5 个月` 或 `自负盈亏 ✓`）**、**M36 期末 ARR**、**当前月净烧钱额**、**烧钱倍数（`净烧钱 / 净新增 ARR`）** 以及 **盈亏平衡月份**；(2) **三情景同步对比舞台（`基准 Base`、`乐观 Upside`、`悲观 Downside`）** — 双联锐利交互式 SVG 图表：(A) **36 个月现金余额与零现金悬崖轨迹**，同时叠加三条情景曲线，配备发光阴影融资注资标记与垂直零现金/盈亏平衡标注线，以及 (B) **月度 MRR vs 总运营支出与净烧钱** 瀑布/面积图，清晰勾勒精准的自负盈亏交叉月份！；(3) **交互式分部门招聘计划甘特图** — 按 `研发 Engineering`、`产品与设计 Product & Design`、`销售与增长 Sales & GTM` 与 `行政综合 G&A` 分组的 12+ 可编辑岗位，创始人可启停岗位、拖拽/平移入职月份（`M1–M30`）、调整年薪与雇主附加成本率，或点击「+ 新增岗位」，实时目睹现金跑道与人力支出占烧钱比例瞬时变化！；(4) **融资与稀释模拟器 + 完整 36 个月损益表（P&L）账簿** — 开关可选新一轮融资（`融资金额 $`、`交割月份 M1–M24`、`投前估值 $`），即时洞察投后股权稀释百分比与跑道延长月数，并附完整可滚动的 M1–M36 损益与现金流明细表（新增 MRR、增购扩张、流失 MRR、毛利润、薪酬支出、云与 AI 算力成本、市场投放、净烧钱、期末现金）；(5) 4 套完整创业公司预设（种子轮 AI 开发工具、A 轮 B2B SaaS、高增长 PLG 消费级应用、盈利自举独立工作室）、50 步撤销/重做，以及真正的离线导出（36 个月运营模型 `.csv`、JSON 情景保存/加载与 `@media print` 季度董事会简报 PDF）。

- 目标受众：创业公司创始人、CFO、财务负责人、风险投资人以及独立 SaaS 运营者。
- 核心目标：赋予创始人直观且晶莹剔透的财务洞察，一眼看清每一次新增招聘、CAC 波动或过桥融资如何重塑现金跑道与通往自负盈亏的路径。
- 整体调性：沉稳瑞士投资人董事会权威感：简洁克制、高对比度、值得信赖的量化精准度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-serif (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/inter (400, 500, 600)、@fontsource/ibm-plex-serif (500, 600) 及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 规划 13 个以上模块化 TypeScript 文件，分布在 src/engine/（runwayTypes.ts、operatingModel.ts 执行精确的 36 个月现金流、MRR 留存队列瀑布、含福利附加成本的薪酬体系、云/AI 毛利率、烧钱倍数、自负盈亏判定、零现金月份插值及覆盖基准/乐观/悲观系数档位的融资稀释测算）、src/presets/（startups.ts 含 4 个细节丰富的创业原型，严格使用 M1–M36 / Q1–Q12 标签且零日历年份！）、src/store/（runwayStore.ts 支持 50 步撤销/重做与 localStorage）、src/components/（TopBar.tsx、DriversRail.tsx、RunwayOverviewView.tsx、CashRunwayChart.tsx、MrrBurnChart.tsx、HiringGanttView.tsx、LedgerTableView.tsx、BoardMemoView.tsx）及 src/exporters/（exportRunway.ts）。
  - 确保交互式招聘甘特条可在 M1–M36 月份间真正拖拽调节（同时配备直接 +/- 月份步进按钮以兼顾触屏与键盘无障碍操作），让创始人切实感受掌控招聘节奏的触感体验。
  - 在两张 SVG 图表上均提供交互式悬停十字准星，精准展示悬停月份 M1–M36 的基准/乐观/悲观现金余额、MRR、净烧钱与团队人数。
  - 实现完整离线导出：36 个月运营模型 `.csv`、JSON 情景保存/加载与 `@media print` 高管董事会简报 PDF。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下全面验证全部 4 套创业预设、招聘甘特图编辑、融资轮次开关、36 个月账簿表格与各项导出功能，确保零控制台报错。

## 变量
- [BRAND] — 财务平台名称（默认：「跑道精算」）。虚构创始人财务工作室名称
- [COMPANY_STAGE] — 默认创业原型（默认：「种子轮 AI 开发工具」）。初始加载的创业模型
- [STARTING_CASH] — 初始现金储备徽标（默认：「$3.4M 账面现金」）。初始现金余额展示标签
- [CURRENCY] — 运营结算币种（默认：「USD」）。财务模型币种代码
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/startup-financial-runway-studio 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/startup-financial-runway-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
