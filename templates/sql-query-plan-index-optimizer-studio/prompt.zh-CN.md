> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# SQL 查询计划索引优化器工作室（SQL Query Plan Index Optimizer Studio）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND]（'[WORKSPACE]'、'[SCHEMA_TAG]'）的日光瑞士开发者工作台，用于可视化 PostgreSQL EXPLAIN ANALYZE 执行树，精确定位顺序扫描、排序溢出和行数估算错误，实时模拟候选索引，并导出安全的并发迁移 DDL。

- 受众：后端工程师、资深基础设施架构师、数据库可靠性工程师（DBRE），以及调试缓慢生产 SQL 查询的 SaaS 创始人。
- 目标：将密集、难以阅读的 EXPLAIN ANALYZE 文本转储转化为即时可视化诊断和可操作的零停机 `CREATE INDEX CONCURRENTLY` 建议。
- 语气：日光瑞士工程精度——锐利的细线、零视觉杂乱、权威的表格化指标，以及即时的开发者人体工学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个确定性的客户端 PostgreSQL EXPLAIN ANALYZE 节点模型和交互式解析器，同时支持内置的慢查询场景和自定义粘贴的 EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) 或文本计划。

## 变量
- [BRAND] — SQL 优化器工作台名称（默认："PlanLens DB"）。虚构的开发者工具品牌
- [WORKSPACE] — 目标数据库集群徽章（默认："core-commerce-ro · PG 16.4"）。顶栏中的集群与引擎徽章
- [SCHEMA_TAG] — 数据库工作负载标签（默认："HIGH-THROUGHPUT OLTP"）。技术工作负载标签
- [DEFAULT_QUERY] — 初始加载的慢查询场景（默认："Multi-Tenant Order Ledger Seq Scan"）。选中的预设场景标题
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/sql-query-plan-index-optimizer-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/sql-query-plan-index-optimizer-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
