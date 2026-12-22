> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SQL 查询计划索引优化工作台

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES] 中的变量值，其余部分保持不变。

## 简介
为 [BRAND]（「[WORKSPACE]」「[SCHEMA_TAG]」）打造一款明亮瑞士工程风格的开发者工作台，用于可视化 PostgreSQL `EXPLAIN ANALYZE` 执行计划树，精准定位全表顺序扫描（Sequential Scan）、磁盘排序溢出（Sort Spill）与行数估算偏差，实时模拟候选索引优化效果，并一键导出零停机在线变更 DDL。

- 目标受众：正在排查生产环境慢 SQL 的后端工程师、资深基础架构师、数据库可靠性工程师（DBRE）与 SaaS 技术创始人。
- 核心目标：将晦涩难读的 `EXPLAIN ANALYZE` 文本输出转化为一目了然的可视化根因诊断，以及可直接落地的零停机 `CREATE INDEX CONCURRENTLY` 索引优化方案。
- 语气风格：明亮瑞士精密工程风——利落锋锐的细线网格、零视觉冗余、严谨权威的等宽表格式指标，以及开箱即用的开发者人体工学体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式（严禁绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现确定性的前端 PostgreSQL `EXPLAIN ANALYZE` 执行节点数据模型与交互式解析器，同时支持内置慢查询预设场景以及用户手动粘贴自定义 `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` 或纯文本执行计划。

## 变量
- [BRAND] — SQL 优化工作台名称（默认：「PlanLens DB」）。虚构的开发者工具品牌名
- [WORKSPACE] — 目标数据库集群徽章（默认：「core-commerce-ro · PG 16.4」）。顶栏显示的集群与引擎标识
- [SCHEMA_TAG] — 数据库负载标签（默认：「高并发 OLTP」）。技术工作负载标签
- [DEFAULT_QUERY] — 默认载入的慢查询场景（默认：「多租户订单流水全表顺序扫描」）。初始选中的预设场景标题
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/sql-query-plan-index-optimizer-studio 的小号「Template by VibeFather」链接（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签与图片说明。布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/sql-query-plan-index-optimizer-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
