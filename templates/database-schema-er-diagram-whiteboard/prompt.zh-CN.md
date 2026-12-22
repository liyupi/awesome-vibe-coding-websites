> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 数据库 Schema ER 图白板

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一款深色蓝图风格的交互式 SQL 实体关系（ER）图白板，名为 [BRAND]，当前正在编辑 `[SCHEMA_NAME]`（[ENGINE_BADGE]）。支持开发者直观拖拽数据表卡片、通过实时 SVG 鸦足（Crow's-Foot）关系曲线连接与检视外键关系、行内增改字段与约束条件、实时查看生成的 PostgreSQL DDL 语句，并完全离线导出 `.sql` 或 `.svg` 文件。

- 目标受众：后端工程师、全栈开发者、数据库架构师以及负责关系型 Schema 设计的技术负责人。
- 核心目标：无需登录门槛，首次打开即可立即开展可视化数据建模，并即时输出真实、可直接复制执行的 PostgreSQL 迁移 DDL 代码。
- 整体调性：工程蓝图明晰感——深色 IDE 人体工学、分色标识的 PK/FK 语义系统以及锐利精准的等宽代码排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)
  - 在 src/ddlExporter.ts 中构建整洁的 PostgreSQL DDL 序列化器与 SVG 图表导出器（纯前端通过 Blob URLs 触发 [EXPORT_PREFIX].sql 与 [EXPORT_PREFIX].svg 下载），并在 src/content.ts 中预置 3 套丰富的 5–6 张表起始 Schema（SaaS 计费系统、电商订单系统、协作文档系统），通过 src/storage.ts 持久化至 localStorage

## 变量
- [BRAND] — Schema 工作台名称（默认值：「构图库坊」）。虚构的 SQL 建模绘图工具品牌
- [SCHEMA_NAME] — 当前 Schema 命名空间（默认值：「saas_billing_core」）。显示于顶栏与 SQL 注释中
- [STARTER_PRESET] — 默认加载的 Schema 预设（默认值：「SaaS 计费系统」）。首次加载时默认激活的预设模板
- [ENGINE_BADGE] — SQL 方言徽章（默认值：「PostgreSQL 16 · DDL」）。展示于顶部工具栏徽章
- [EXPORT_PREFIX] — 下载文件名前缀（默认值：「schemaforge_ddl」）。用于导出 .sql 与 .svg 文件名
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/database-schema-er-diagram-whiteboard（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
