> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 数据仓库 DAG 血缘工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个极致清晰、资深工程师级别的数据仓库管道 DAG 与列级血缘工作室，预载 '[PIPELINE_NAME]'（'[WAREHOUSE_STATS]'，[CURRENCY]）。整体以深色数据控制台石墨色（`#0C1017`）为框架，搭配抬升式模型卡片（`#141A24`）、层级强调色（Source Amber、Staging Sky、Intermediate Indigo、Mart Emerald、BI Rose）、发光的青色活动列血缘连线，以及深红色爆炸半径警报——外加可切换的 Clean Light Documentation Theme！功能包括：(1) 交互式平移/缩放 5 层仓库 DAG 画布，将 14–18 个结构化模型整齐组织在 5 个对齐的架构列中（`01 Raw Sources`、`02 Staging`、`03 Intermediate`、`04 Analytics Marts`、`05 BI Dashboards`）；每个模型卡片显示其物化徽章（`RAW`、`VIEW`、`INCR`、`TABLE`、`DASH`）、新鲜度 SLA 圆点（`Fresh · 4m` / `Warning · 42m`）、月度查询花费 `$`、测试通过胶囊（`8/8`），以及可交互展开的**列 Schema 列表**，包含数据类型（`uuid`、`numeric`、`timestamp`、`varchar`）和血缘端口手柄；(2) **真正的列级上游与下游追踪器**——点击任意列（例如 `mart_arr_monthly.net_expansion_usd`），引擎会遍历真实的列依赖图，淡化无关节点，同时以发光的定向 Bezier 路径和转换表达式徽章（`SUM(delta)`、`COALESCE`、`JOIN`）点亮确切的上游源列和下游高管仪表盘指标；(3) **交互式 Schema 变更爆炸半径模拟器**——在任意列上切换 `⚡ Simulate Breaking Change`（`Drop Column` 或 `Change Type numeric → text`）以实时计算下游影响：受影响模型数、损坏的高管 BI 仪表盘、受影响团队，以及按优先级排序的迁移检查清单；(4) **停靠式模型检查器与 SQL CTE 抽屉**——4 个清晰标签页：`SQL Definition`（语法高亮的多 CTE SQL，并高亮活动列引用）、`Column Lineage Table`（精确的上游 -> 转换 -> 下游映射）、`Data Quality & Freshness`（自动化测试套件 `not_null`、`unique`、`accepted_values`、`freshness` + 延迟迷你折线图），以及 `Sample Rows`（真实感预览记录，不含日历年，使用相对 `T-1d` / `Cycle 14` 时间戳）；(5) **添加模型 / 编辑血缘模式 + 实时成本与 SLA 运维概览**（条形图排列最昂贵的 SQL 模型和最慢的增量运行）；(6) 4 套完整生产数据栈（SaaS Revenue & Churn Lakehouse、E-Commerce Attribution & Inventory Mart、Fintech Ledger & Fraud Pipeline、AI Telemetry & Eval Warehouse）；以及 (7) 真正的离线导出（完整 DAG 矢量 `.svg`、打包 SQL 模型 `.sql`、Mermaid `flowchart LR` `.mmd`、JSON 血缘图保存/加载，以及 `@media print` 数据架构 RFC）。

- 受众：分析工程师、数据平台工程师、资深后端开发者、BI 负责人和数据初创公司创始人。
- 目标：交付一个令人震惊地真实、列级数据血缘与爆炸半径可观测性 IDE，在浏览器中直接解决真实的仓库工程痛点。
- 基调：现代数据平台工艺：锐利的深色控制台层级、发光的血缘追踪、真实的 SQL 工程。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 13+ 个模块化 TypeScript 文件（lineageTypes.ts、lineageGraph.ts 真实 BFS 上游与下游模型 + 列级图遍历、blastRadius.ts 计算受影响的模型、损坏的 BI KPI、严重性评分与迁移检查清单、exporters.ts 生成有效的 Mermaid LR、捆绑的 SQL 模型与清晰的矢量 DAG SVG）、src/presets/（warehouses.ts，包含 4 条精心编写的 14–16 模型数据管道，具有真实的多 CTE SQL、真实的列到列边映射、测试、计算成本与零日历日期）、src/store/（dagStore.ts）、src/components/（TopBar.tsx、ModelTreeSidebar.tsx、LineageDagCanvas.tsx、SqlInspectorDrawer.tsx、CostSlaOpsView.tsx、BlastRadiusBanner.tsx）和 src/exporters/（exportDag.ts）。
  - 直接打开时已有一个签名列处于活跃追踪状态（例如 `mart_arr_monthly.net_expansion_usd`），以便第 1 帧立即展示发光的青色列到列 Bezier 血缘路径，从 Raw Sources 一路流畅地穿过全部 5 层进入 Executive BI Dashboards，且零节点碰撞！
  - 在无限平移/缩放画布上使节点可拖动，并具有平滑的 SVG 三次 Bezier 路径重新计算、按模型/列/标签搜索/过滤，以及即时 Zoom-to-Fit。
  - 实现完整的离线导出：DAG 矢量 `.svg`、捆绑 SQL `.sql`、Mermaid `.mmd`、JSON 保存/加载，以及 `@media print` Lineage RFC。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨全部 4 个数据栈、列级血缘点击追踪、Breaking Schema Blast-Radius 模拟、SQL CTE 抽屉、Cost/SLA Ops 视图、浅色/深色模式以及导出功能进行彻底验证，且零控制台错误。

## 变量
- [BRAND] — 数据平台名称（默认："LineageOS"）。虚构的数据血缘工作室品牌
- [PIPELINE_NAME] — 默认数仓技术栈（默认："SaaS Revenue Lakehouse"）。初始加载的 DAG 架构
- [WAREHOUSE_STATS] — 管道规模徽章（默认："16 Models · 142 Columns"）。摘要规模徽章
- [CURRENCY] — 计算成本货币（默认："USD"）。月度查询成本归因所用货币
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/data-warehouse-dag-lineage-studio 的小链接 "Template by VibeFather"（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/data-warehouse-dag-lineage-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
