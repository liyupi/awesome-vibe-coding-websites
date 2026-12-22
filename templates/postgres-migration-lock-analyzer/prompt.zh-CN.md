> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Postgres 迁移锁分析器

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款明朗日光瑞士工程风格的 Postgres DDL 迁移锁分析器（[BRAND]，目标集群「[DB_TARGET]」，示例迁移「[DEFAULT_MIGRATION]」，安全策略「[GUARD_POLICY]」）。在浏览器客户端直接解析多语句 Postgres SQL 迁移脚本，通过交互式 SVG 时间轴揭示精确的锁级别与锁队列级联雪崩风险，并一键生成可直接部署的多步骤零停机安全重写 SQL。

- 目标受众：运营高并发 PostgreSQL 集群的后端工程师、资深基础设施架构师、DBA 以及 SaaS 研发负责人。
- 目标：通过可视化呈现锁队列争用机制，并在数秒内交付可直接复制的安全重写 SQL，防止阻塞性 DDL 锁引发意外生产停机。
- 语调：权威严谨的瑞士系统工程清晰感——利落的雪花石膏白画布、外科手术般精准的深红/翡翠绿风险语义、等宽 SQL 精确排版，杜绝一切暗黑霓虹噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建确定性的客户端 Postgres DDL 静态分析器（`src/lib/ddlAnalyzer.ts`），至少支持 8 类真实 Postgres 锁隐患检测（缺少 `CONCURRENTLY` 的 `CREATE INDEX`、触发全表重写的 `ALTER TABLE ... ALTER COLUMN TYPE`、含易变默认值或缺少默认值的 `ADD COLUMN ... NOT NULL`、缺少 `NOT VALID` 的 `ADD CONSTRAINT ... FOREIGN KEY`、缺少 `NOT VALID` 的 `ADD CHECK`、缺少前置检查约束的 `SET NOT NULL`、缺失 `SET lock_timeout`，以及显式 `BEGIN/COMMIT` 事务内跨多条 DDL 语句持续持锁）。
  - 将保存的审计记录持久化到 `localStorage`，并提供真实可用的一键复制安全 SQL（Copy Safe SQL）与下载 `.sql` 迁移文件导出功能。

## 变量
- [BRAND] — Postgres 锁分析应用名称（默认：「锁盾」）。虚构的瑞士 DevOps 工具品牌
- [BRAND_SLUG] — 小写域名标识（默认：「lockguard」）。用于导出的 SQL 文件名
- [DB_TARGET] — 集群档案顶栏标签（默认：「PostgreSQL 16 · 订单主库（6,400 万行）」）。目标集群遥测标签
- [DEFAULT_MIGRATION] — 预加载的 SQL 迁移文件名（默认：「0038_orders_customer_fk_and_idx.sql」）。显示在 SQL 编辑器标签页中
- [GUARD_POLICY] — 当前生效的安全策略规则（默认：「lock_timeout = 2000ms · 严格零停机」）。顶栏策略徽章
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/postgres-migration-lock-analyzer 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/postgres-migration-lock-analyzer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
