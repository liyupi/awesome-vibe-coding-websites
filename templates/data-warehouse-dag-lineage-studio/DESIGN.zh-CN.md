---
name: "数据仓库 DAG 血缘工作室"
name_en: "Data Warehouse DAG Lineage Studio"
colors:
  warehouse_obsidian: "#0B0F17"
  model_slate: "#131926"
  schema_hairline: "#243044"
  console_ink: "#F1F5F9"
  lineage_cyan: "#22D3EE"
  blast_crimson: "#F43F5E"
typography:
  platform_brand_mark_tier_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  inspector_controls_search_ops_narratives: { family: "Inter", weights: [400, 500, 600] }
  sql_cte_definitions_column_names_types_row_counts_query_cost: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 1440x900 数据工程 IDE：顶部 48px 命令栏、左侧 240px 模型/字段检索与分层浏览器、中央开阔的平移/缩放 5 层字段血缘 DAG 画布，以及下方可折叠的 220px SQL CTE / 字段映射 / 质量测试 / 样例行检查器（或右侧抽屉切换）。390x844 移动端将清爽的交互式血缘画布堆叠在「模型 / SQL / 爆炸半径」标签页上方。"
radius: "现代开发者工具质感：6px 模型卡片、4px 字段行与 SQL 代码块、999px SLA 与物化类型徽章。"
---

# 数据仓库 DAG 血缘工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **数仓黑曜石** `#0B0F17` — 主平移/缩放 DAG 画布底色
- **模型板岩灰** `#131926` — SQL 模型卡片、侧栏与检查器抽屉背景
- **结构细线** `#243044` — 1px 卡片边框、层级标题栏与非激活连线
- **控制台霜白** `#F1F5F9` — 模型标识符、SQL 代码与字段名称
- **血缘荧光青** `#22D3EE` — 激活追踪字段的血缘连线与上下游辉光
- **爆炸警报红** `#F43F5E` — 破坏性 Schema 变更影响告警与 SLA 违约提示

## 字体排版
- **平台品牌标志与层级表头** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **检查器控件、检索框与运维说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **SQL CTE 定义、字段名/类型、行数统计与查询成本** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全出血 1440x900 数据工程 IDE：顶部 48px 命令栏、左侧 240px 模型/字段检索与分层浏览器、中央开阔的平移/缩放 5 层字段血缘 DAG 画布，以及下方可折叠的 220px SQL CTE / 字段映射 / 质量测试 / 样例行检查器（或右侧抽屉切换）。390x844 移动端将清爽的交互式血缘画布堆叠在「模型 / SQL / 爆炸半径」标签页上方。
- 圆角：现代开发者工具质感：6px 模型卡片、4px 字段行与 SQL 代码块、999px SLA 与物化类型徽章。

## 动效语言
- 沿被追踪的上下游字段血缘贝塞尔曲线缓缓流动的微光方向虚线。
- 切换 Schema 变更模拟时，受波及的下游模型瞬时扫过爆炸半径高亮。
- 丝滑的缩放适配与深/浅色主题过渡。

## 视觉与图像风格
100% 锐利矢量多层级 DAG（带精确字段端口贝塞尔连线）、语法高亮 SQL CTE 与查询成本归因图表。

## 品牌语气
现代数据平台工艺美学：锋利清晰的暗色控制台层级、流光溢彩的血缘追踪、地道严谨的 SQL 工程质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/data-warehouse-dag-lineage-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
