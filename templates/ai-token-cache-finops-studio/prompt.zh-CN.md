> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI Token 缓存 FinOps 工作台

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款利落的日间瑞士风格 AI Token 成本、提示词缓存与 GPU 盈亏平衡 FinOps 工作台（[BRAND]，默认负载「[WORKLOAD_PRESET]」、「[SEAT_PRICE]」、「[FINOPS_BADGE]」）。跨 4 个可编辑通用模型档位精准建模多轮对话缓存命中率、输入/输出 Token 偏斜、异步批处理 50% 折扣与 SaaS 毛利率，并配备实时堆叠成本 SVG 图表、GPU 盈亏平衡曲线与 CSV 导出。

- 目标受众：AI 创业创始人、CTO、FinOps 负责人，以及为 AI 原生 SaaS 套餐与智能体工作流定价的产品经理。
- 核心目标：以即时透明的电子表格级数学，直观揭示提示词缓存、输出 Token 膨胀以及专属 GPU 自建盈亏平衡点的真实单位经济账。
- 整体调性：日间瑞士机构级 FinOps——利落等宽对齐数字、清晰翡翠绿缓存节省标注、精准毛利预警，杜绝浮夸暗黑 AI 噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现精确透明的 Token 计费数学引擎（`src/lib/tokenFinopsMath.ts`）：未命中缓存输入 Token × inputRate + 缓存命中读取 Token × (inputRate × (1 - cacheDiscount)) + 输出 Token × outputRate（开启异步批处理 50% 折扣时减半），并结合专属 GPU 集群月度包月成本（$/hr × 730 × 满足峰值 TPS 所需副本数）精确求解每日请求量盈亏平衡交点。
  - 将保存的测算方案持久化至 `localStorage`，并提供真实的一键 CSV 预算表下载（`Blob`）以及复制高管 Markdown 摘要表功能。

## 变量
- [BRAND] — AI FinOps 控制台名称（默认：「Token 毛利台」）。虚构瑞士风格 AI FinOps 品牌名
- [BRAND_SLUG] — 小写域名标识（默认：「tokenmargin」）。用于导出的 CSV 文件名
- [WORKLOAD_PRESET] — 初始业务负载原型标签（默认：「RAG 客服副驾 · 8K 上下文 · 78% 缓存命中」）。预加载的 FinOps 测算场景
- [SEAT_PRICE] — 参考 SaaS 席位定价说明（默认：「$25 / 付费用户 · 目标 75% 毛利率」）。单位经济基准
- [FINOPS_BADGE] — 核心能力摘要徽章（默认：「缓存读取精算 · 异步批处理 5 折 · GPU 盈亏平衡」）。顶部工具栏徽章
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/ai-token-cache-finops-studio（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-token-cache-finops-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
