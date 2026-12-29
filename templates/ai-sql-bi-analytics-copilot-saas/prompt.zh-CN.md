> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI SQL 与实时 BI 分析副驾驶 SaaS

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你的自有内容，其余设计、结构与交互细节全部保持一致。

## 简介
为 [BRAND] 打造高转化精密暗色商用 SaaS 官网，聚焦由 [SEMANTIC_ENGINE] 驱动、支持零拷贝 [PRIMARY_WAREHOUSE] 直连的 AI 自然语言 SQL 与高管实时 BI 看板副驾驶。首屏核心是一个真实可交互的 AI SQL 与实时 BI 工作台：访客可点选经典业务分析提问或输入自定义查询，即时观看带语法高亮、方言切换与血缘图谱的规范 SQL 生成过程，在右侧同步切换查看交互式 SVG 图表、支持表头排序与本地 CSV 导出的明细表以及高管摘要简报，并向下依次探索语义指标治理层、虚构云数仓连接器矩阵与透明团队定价体系。

- 目标受众：数据团队、分析工程师、SaaS 创始人、财务负责人，以及正在评估 AI SQL 与自助 BI 平台的产品经理。
- 核心目标：借助极具质感的可交互首屏 SQL 到 BI 实时工作台，在五秒内向技术与高管决策者证明查询准确率与响应速度，高效转化为免费沙盒工作区注册。
- 语气风格：沉静、精准锐利、值得信赖且工程驱动——宛如现代暗色代码 IDE 与董事会级经营分析套件的完美融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意嵌套子路径下干净运行且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中分别映射至 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部品牌变量、5 组预置经营分析场景（业务提问、多方言 SQL、图表数据集、表格行、高管摘要与表血缘节点）、语义指标定义、虚构数仓连接器、定价方案与常见问题集中维护在 `src/content.ts`。
  - 在 `src/lib/sqlHighlight.ts` 中编写轻量级零依赖 SQL 词法高亮分词器，无需引入第三方高亮库即可为关键字、聚合函数、表别名、字符串、数值与注释渲染清晰语义配色。
  - 为所有 KPI 卡片、查询耗时读数、定价测算与表格数值启用 `tabular-nums`；在 `html`/`body` 上设置 `overflow-x: clip`，并确保 1440x900 桌面端与 390x844 移动端均实现 0px 横向溢出。

## 变量
- [BRAND] — AI 分析 SaaS 品牌名（默认：「青薄析 QueryMint」）。虚构的 AI SQL 与高管 BI 副驾驶产品名称。
- [PRODUCT_TAGLINE] — 首屏核心价值主张（默认：「用自然语言直接提问数仓，数秒内交付可审计 SQL 与实时董事会图表。」）。凝练阐释产品定位的一句话副标题。
- [PRIMARY_WAREHOUSE] — 主打云数据仓库名称（默认：「冰川云数仓 GlacierDB Cloud」）。虚构的零拷贝云数仓连接器名称。
- [SEMANTIC_ENGINE] — 语义指标治理层名称（默认：「MintGraph 语义层」）。虚构的防 AI SQL 幻觉指标治理引擎名称。
- [CONTACT_EMAIL] — 工作区联系邮箱（默认：「hello@querymint.example」）。展示在注册弹窗与页脚的虚构占位邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/ai-sql-bi-analytics-copilot-saas（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你的变量值不同，请按相同篇幅、语气与信息结构改写所有标题、段落、标签与配图说明；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-sql-bi-analytics-copilot-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
