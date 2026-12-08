> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Postgres 迁移锁分析器

完全按照下面描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清晰的日光风格瑞士式 Postgres DDL 迁移锁分析器（[BRAND]，目标 '[DB_TARGET]'，示例 '[DEFAULT_MIGRATION]'，策略 '[GUARD_POLICY]'）。在客户端分析多语句 Postgres SQL 迁移，在交互式 SVG 时间线上揭示确切的锁模式与锁队列级联故障，并生成可直接部署的多步骤零停机 SQL 重写。

- 受众：后端工程师、资深基础设施架构师、DBA，以及运行高流量 PostgreSQL 集群的 SaaS 工程负责人。
- 目标：通过可视化锁队列争用机制，防止阻塞性 DDL 锁意外导致生产停机，并在数秒内向工程师交付可直接复制使用的安全 SQL 重写。
- 基调：权威的瑞士系统工程式清晰——清爽的雪花石膏画布、精准的深红/翠绿风险语义、等宽字体的 SQL 精确性，零暗色霓虹浮夸。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个确定性的客户端 Postgres DDL 静态分析器（`src/lib/ddlAnalyzer.ts`），至少支持 8 种真实的 Postgres 锁风险（`CREATE INDEX` 缺少 `CONCURRENTLY`、`ALTER TABLE ... ALTER COLUMN TYPE` 全表重写、`ADD COLUMN ... NOT NULL` 使用 volatile 默认值或缺少默认值、`ADD CONSTRAINT ... FOREIGN KEY` 缺少 `NOT VALID`、`ADD CHECK` 缺少 `NOT VALID`、`SET NOT NULL` 之前没有检查约束、缺少 `SET lock_timeout`，以及显式 `BEGIN/COMMIT` 内的多条 DDL 在语句之间持有锁）。
  - 将保存的审计运行持久化到 localStorage，并提供真正的一键复制安全 SQL 和下载 `.sql` 迁移文件导出。

## 变量
- [BRAND] — Postgres 锁分析器应用名称（默认："LockGuard"）。虚构的瑞士 DevOps 工具品牌
- [BRAND_SLUG] — 小写域名标识（默认："lockguard"）。用于导出的 SQL 文件名
- [DB_TARGET] — 集群配置标题标签（默认："PostgreSQL 16 · Orders Primary (64M rows)"）。目标集群遥测标签
- [DEFAULT_MIGRATION] — 预加载的 SQL 迁移文件名（默认："0038_orders_customer_fk_and_idx.sql"）。显示在 SQL 编辑器标签页中
- [GUARD_POLICY] — 当前生效的安全策略规则（默认："lock_timeout = 2000ms · Strict Zero-Downtime"）。顶栏中的策略徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/postgres-migration-lock-analyzer（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/postgres-migration-lock-analyzer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
