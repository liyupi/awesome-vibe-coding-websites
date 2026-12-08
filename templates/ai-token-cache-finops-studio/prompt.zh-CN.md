> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# AI Token Cache FinOps Studio

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清爽日光瑞士风格的 AI token 成本、提示缓存与 GPU 盈亏平衡 FinOps 工作台（[BRAND]，默认工作负载 '[WORKLOAD_PRESET]'、'[SEAT_PRICE]'、'[FINOPS_BADGE]'）。跨 4 个可编辑的通用模型层级，对多轮缓存命中率、输入/输出 token 偏斜、异步批处理 50% 节省以及 SaaS 毛利率进行建模，并提供实时堆叠成本 SVG、GPU 盈亏平衡曲线和 CSV 导出。

- 受众：AI 初创公司创始人、CTO、FinOps 负责人，以及为 AI 原生 SaaS 层级和 agent 工作流定价的产品经理。
- 目标：以即时、透明、电子表格级的计算，揭示提示缓存、输出 token 膨胀和专用 GPU 盈亏平衡阈值的真实单位经济性。
- 语气：日光瑞士机构式 FinOps——清晰的表格数字、明确的祖母绿缓存节省、精准的利润率警告，以及零暗黑 AI 炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现精确的透明 token 计费数学计算（`src/lib/tokenFinopsMath.ts`）：未缓存输入 token 数 × inputRate + 缓存读取 token 数 × (inputRate × (1 - cacheDiscount)) + 输出 token 数 × outputRate（启用 Async Batch 50% 时减半），加上专用 GPU 集群月度预留成本（$/hr × 730 × 峰值 TPS 所需的副本数），求解精确的每日请求盈亏平衡交点。
  - 将已保存的场景持久化到 localStorage，并提供真正的一键 CSV 预算表下载（`Blob`）+ 复制 Executive Markdown Table。

## 变量
- [BRAND] — AI FinOps 控制台名称（默认："TokenMargin"）。虚构的瑞士 AI FinOps 品牌
- [BRAND_SLUG] — 小写域名标识（默认："tokenmargin"）。用于导出的 CSV 文件名
- [WORKLOAD_PRESET] — 初始工作负载原型标签（默认："RAG Support Copilot · 8K Context · 78% Cache Hit"）。预加载的 FinOps 场景
- [SEAT_PRICE] — 参考 SaaS 席位定价说明（默认："$25 / Paid User · Target 75% Gross Margin"）。单位经济学基准
- [FINOPS_BADGE] — 能力摘要徽章（默认："Cache Read Math · Batch 50% · GPU Breakeven"）。顶部工具栏徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ai-token-cache-finops-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ai-token-cache-finops-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
