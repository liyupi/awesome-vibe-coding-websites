> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 云 FinOps Kubernetes 成本仪表盘

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的 B2B Kubernetes FinOps 与云支出优化仪表盘，监控 `[CLUSTER_NAME]`，服务于 [ORG_NAME]（[ENV_REGION]，基线 `[MONTHLY_BASE]/mo`）。让平台工程师在交互式 Cost-vs-Waste SVG Treemap（成本与浪费对比 SVG 矩形树图）中点击命名空间，实时调整 Right-Sizing（合理配置）、Spot Mix（Spot 实例占比）和 Savings Commitment（节省承诺）滑块，并一键应用具体的浪费优化建议，实时观察预计年度节省和集群效率的更新。

- 受众：平台工程师、SRE 负责人、工程副总裁和云 FinOps 分析师，致力于削减 Kubernetes 空闲计算浪费。
- 目标：将不透明的容器计费转化为即时、可量化的美元节省，且交互式演示无需任何云凭证设置。
- 语气：瑞士式云财务清晰感——利落的表格数字、高对比度的节省与浪费视觉语义、零杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/content.ts 中预填充 6 个真实的 Kubernetes 命名空间、6 个具体的消除浪费操作、30 天燃烧遥测数据以及集群合理配置计算，以 [BRAND]、[CLUSTER_NAME]、[ORG_NAME]、[MONTHLY_BASE] 和 [ENV_REGION] 为键，并将已应用的优化和滑块预设持久化到 localStorage 中

## 变量
- [BRAND] — FinOps SaaS 产品名称（默认："KubeLedger"）。虚构的 FinOps 平台品牌
- [CLUSTER_NAME] — 活跃的 Kubernetes 集群 ID（默认："prod-us-east-mesh-01"）。显示在集群切换器中
- [ORG_NAME] — 组织名称（默认："Vektor Systems"）。显示在左侧栏页眉中
- [MONTHLY_BASE] — 当前未优化的月度支出（默认："$98,400"）。基线月度集群账单
- [ENV_REGION] — 集群规模摘要胶囊标签（默认："Production · 62 Worker Nodes"）。显示在顶部页眉中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/cloud-finops-kubernetes-cost-dashboard（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cloud-finops-kubernetes-cost-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
