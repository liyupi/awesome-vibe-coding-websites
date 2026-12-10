> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 数据库模式 ER 图白板

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的交互式深蓝图纸风格 SQL 实体关系白板，用于编辑 `[SCHEMA_NAME]`（[ENGINE_BADGE]）。让开发者可以可视化拖拽数据库表卡片，通过实时 SVG 鸦爪（Crow's-Foot）曲线连接并检查外键关系，内联添加/编辑列和约束，查看实时生成的 PostgreSQL DDL SQL，并完全离线导出 `.sql` 或 `.svg` 文件。

- 目标受众：后端工程师、全栈开发者、数据库架构师，以及设计关系型 schema 的技术负责人。
- 目标：让可视化数据建模在首次加载时即可交互，无需账号门槛，并输出真正可复制使用的 PostgreSQL 迁移 DDL。
- 基调：工程蓝图般的清晰感——深色 IDE 的人体工学、颜色编码的 PK/FK 语义、锐利的等宽字体排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/ddlExporter.ts 中构建一个简洁的 PostgreSQL DDL 序列化器 + SVG 图表导出器（完全通过 Blob URL 下载 [EXPORT_PREFIX].sql 和 [EXPORT_PREFIX].svg），并在 src/content.ts 中预填充 3 个丰富的 5 到 6 表起始 schema（SaaS Billing、E-Commerce Orders、Collaborative Docs），在 src/storage.ts 中实现 localStorage 持久化

## 变量
- [BRAND] — Schema 工作台名称（默认：“SchemaForge”）。虚构的 SQL 图表工具品牌
- [SCHEMA_NAME] — 活动 schema 命名空间（默认：“saas_billing_core”）。显示在页眉和 SQL 注释中
- [STARTER_PRESET] — 默认加载的 schema 预设（默认：“SaaS Billing”）。首次加载时激活的预设
- [ENGINE_BADGE] — SQL 方言标签（默认：“PostgreSQL 16 · DDL”）。显示在工具栏徽章中
- [EXPORT_PREFIX] — 下载文件名主干（默认：“schemaforge_ddl”）。用于 .sql 和 .svg 下载
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接指向 https://vibefather.ai/t/database-schema-er-diagram-whiteboard（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
