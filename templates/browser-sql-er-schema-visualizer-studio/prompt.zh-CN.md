> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SQL 与 ER 数据库模型可视化工作台

请严格按照下方规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持一致。

## 简介
构建面向 [TARGET_AUDIENCE] 的高实用性、零后端浏览器 SQL 与实体关系（ER）数据库模型可视化工作台 [BRAND]。页面打开即直接进入精致的深色黑曜石点阵无限画布，预置三套完整生产级关系型数据模型（默认载入 [DEFAULT_WORKSPACE]），提供可拖拽数据表卡片、自动寻路鸡爪纹外键关系曲线、行内字段/索引/枚举编辑器、实时架构巡检（Schema Lint）、双向 PostgreSQL DDL / Drizzle TypeScript / Prisma 代码生成、SQL DDL 解析导入，以及离线矢量 SVG、2x 高清 PNG 与源码文件导出，并支持 `localStorage` 自动持久化。

- 目标受众：全栈开发者、数据库架构师、资深工程师以及在编写生产迁移脚本前需要推演关系型数据模型的技术创始人。
- 核心目标：无需任何后端服务即可在浏览器中完成可视化表结构建模、结构规范巡检、双向 SQL/ORM 代码生成以及可分享架构图导出。
- 整体气质：精密深色开发者工具工艺——克制、静谧、工程优先，信息高密度却井然有序，零营销废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下正常解析且 `dist/` 不含任何 Source Map。
  - 在 `src/main.tsx` 中直接引入自托管字体 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（`Space Grotesk`）、`sans`（`Inter`）、`mono`（`JetBrains Mono`），并定义深色黑曜石层级色与克制辉光阴影。
  - 将所有可编辑文案、品牌信息、预置数据模型、示例 SQL 导入片段及界面标签集中维护在单一 `src/content.ts` 文件中，修改 [BRAND] 或预设仅需编辑该文件。
  - 在 `src/lib/` 下清晰组织纯确定性逻辑模块：`schemaTypes.ts`（数据结构定义）、`codegen.ts`（PostgreSQL DDL、Drizzle TS、Prisma 生成器及词法高亮器）、`sqlParser.ts`（客户端 `CREATE TABLE` / `ALTER TABLE` / `ENUM` SQL 解析导入器）、`linter.ts`（实时 Schema 规范巡检引擎）、`autoLayout.ts`（拓扑分层自动排版求解器）与 `exporter.ts`（独立矢量 SVG 序列化与无污染 2x HiDPI PNG 渲染器）。
  - 使用基于 [BRAND_SLUG] 派生的键名（如 `<BRAND_SLUG>:workspace:v1`）将工作区状态自动持久化至 `localStorage`，并提供显式的「重置为预设」按钮及完整撤销/重做历史栈（最多 40 步快照）。
  - 在全部画布过渡、连线流动动画及面板切换中完整遵循 `prefers-reduced-motion`。

## 变量
- [BRAND] — 工作台品牌名称（默认：「图谱铸坊」）。显示于顶部栏与页面标题的虚构开发者工具名称。
- [BRAND_SLUG] — URL 与本地存储标识（默认：`tupuzhufang-canvas`）。用于导出文件名与 `localStorage` 存储键的小写连字符标识。
- [DEFAULT_WORKSPACE] — 首屏默认预置模型（默认：「SaaS 计费系统」）。初始渲染时自动载入的首个数据模型预设名称。
- [TARGET_AUDIENCE] — 核心目标用户（默认：「后端工程师与技术创始人」）。说明该数据库建模工作台面向的典型角色。
- [CREDIT] — 在底部保留精致小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/sql-er-schema-visualizer-studio（默认保留；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请同步改写所有标题、段落、标签与示例数据，保持同等篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需触碰组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-sql-er-schema-visualizer-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
