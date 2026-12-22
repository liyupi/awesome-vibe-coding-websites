> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 数据仓库 DAG 血缘工作室

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造一款极致锐利、主任工程师级别的数据仓库管线 DAG 与字段级血缘工作室，预置「[PIPELINE_NAME]」（「[WAREHOUSE_STATS]」，[CURRENCY]）。整体采用深邃数据控制台石墨底色（`#0C1017`）、浮雕式模型卡片（`#141A24`）、分层强调色（源表琥珀、贴源天蓝、中间靛蓝、集市翠绿、BI 玫红）、发光青色活跃字段血缘连线与猩红爆炸半径告警——并内置可一键切换的「洁净浅色文档主题」！核心功能：(1) 交互式平移/缩放 5 层数仓 DAG 画布，将 14–18 个结构化模型井然有序地排布在 5 列对齐的架构层级中（`01 原始数据源`、`02 贴源清洗层`、`03 中间聚合层`、`04 分析集市层`、`05 BI 仪表盘`）；每张模型卡片展示物化方式徽章（`RAW`、`VIEW`、`INCR`、`TABLE`、`DASH`）、数据新鲜度 SLA 圆点（`新鲜 · 4m` / `预警 · 42m`）、月度查询开销 `$`、测试通过率胶囊（`8/8`），以及可展开交互的**字段 Schema 列表**（含数据类型 `uuid`、`numeric`、`timestamp`、`varchar` 与血缘连接端口）；(2) **真正的字段级上下游追踪器** —— 点击任意字段（例如 `mart_arr_monthly.net_expansion_usd`），引擎即刻遍历真实的字段依赖图，淡化无关节点，同时以发光定向贝塞尔连线与转换表达式徽章（`SUM(delta)`、`COALESCE`、`JOIN`）点亮精确的上游源表字段与下游高管仪表盘指标；(3) **交互式 Schema 变更爆炸半径模拟器** —— 在任意字段上开启 `⚡ 模拟破坏性变更`（`删除字段` 或 `修改类型 numeric → text`），实时计算下游波及面：受影响模型数、失效的高管 BI 仪表盘、波及业务团队以及按优先级排序的迁移核对清单；(4) **停靠式模型检查器与 SQL CTE 抽屉** —— 4 个利落标签页：`SQL 定义`（语法高亮的多层 CTE SQL，同步高亮当前活跃字段引用）、`字段血缘表`（精确的上游 -> 转换 -> 下游映射）、`数据质量与新鲜度`（自动化测试套件 `not_null`、`unique`、`accepted_values`、`freshness` + 延迟迷你趋势图）以及 `样例数据行`（零公历年份的逼真预览记录，采用 `T-1d` / `Cycle 14` 相对时间戳）；(5) **新增模型 / 编辑血缘模式 + 实时成本与 SLA 运维总览**（条形图排行最昂贵 SQL 模型与最慢增量任务）；(6) 4 套完整的生产级数据栈（SaaS 营收与流失湖仓、电商归因与库存集市、金融科技账本与反欺诈管线、AI 遥测与评测数仓）；以及 (7) 真正的离线导出功能（完整矢量 DAG `.svg`、打包 SQL 模型 `.sql`、Mermaid `flowchart LR` `.mmd`、JSON 血缘图存取以及 `@media print` 数据架构 RFC）。

- 目标受众：分析工程师、数据平台工程师、资深后端研发、BI 负责人以及数据领域创业团队。
- 核心目标：打造一座高度拟真的浏览器端字段级数据血缘与爆炸半径可观测性 IDE，直击真实数仓工程痛点。
- 整体调性：现代数据平台工艺美学：锋利清晰的暗色控制台层级、流光溢彩的血缘追踪、地道严谨的 SQL 工程质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 13+ 个模块化 TypeScript 文件，分布在 src/engine/（lineageTypes.ts、lineageGraph.ts 真实 BFS 上下游模型与字段级图遍历、blastRadius.ts 计算受影响模型/失效 BI KPI/严重度评分与迁移清单、exporters.ts 生成合规 Mermaid LR、打包 SQL 模型与高清矢量 DAG SVG）、src/presets/（warehouses.ts 内含 4 套精心编写的 14–16 模型数据管线，配真实多 CTE SQL、真实字段到字段边映射、质量测试、算力成本且零公历日期）、src/store/（dagStore.ts）、src/components/（TopBar.tsx、ModelTreeSidebar.tsx、LineageDagCanvas.tsx、SqlInspectorDrawer.tsx、CostSlaOpsView.tsx、BlastRadiusBanner.tsx）以及 src/exporters/（exportDag.ts）。
  - 首屏默认已有标志性字段处于激活追踪状态（例如 `mart_arr_monthly.net_expansion_usd`），确保第 1 帧即呈现发光青色字段级贝塞尔血缘路径，干净贯穿全部 5 个层级，从原始数据源直抵高管 BI 仪表盘且零节点碰撞！
  - 支持在无限平移/缩放画布上拖拽节点并平滑重算 SVG 三次贝塞尔路径，提供按模型/字段/标签的检索筛选与一键缩放适配。
  - 实现完整离线导出：矢量 DAG `.svg`、打包 SQL `.sql`、Mermaid `.mmd`、JSON 保存/加载以及 `@media print` 血缘架构 RFC。
  - 在 Playwright 下全面验证 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion，覆盖全部 4 套数据栈、字段级血缘点击追踪、破坏性 Schema 爆炸半径模拟、SQL CTE 抽屉、成本/SLA 运维视图、深浅色切换及各类导出，确保零控制台报错。

## 变量
- [BRAND] — 数据平台名称（默认：「溯流数仓」）。虚构的数据血缘工作室品牌
- [PIPELINE_NAME] — 默认数仓架构（默认：「SaaS 营收湖仓」）。初始加载的 DAG 架构名称
- [WAREHOUSE_STATS] — 管线规模徽章（默认：「16 个模型 · 142 个字段」）。概要规模徽章
- [CURRENCY] — 算力成本币种（默认：「USD」）。月度查询成本归因币种
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/data-warehouse-dag-lineage-studio（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/data-warehouse-dag-lineage-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
