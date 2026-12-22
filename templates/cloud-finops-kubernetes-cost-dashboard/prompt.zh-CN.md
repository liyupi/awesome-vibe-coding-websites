> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Cloud FinOps Kubernetes 成本仪表盘

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款名为 [BRAND] 的 B2B Kubernetes FinOps 与云支出优化仪表盘，为 [ORG_NAME] 监控集群 `[CLUSTER_NAME]`（[ENV_REGION]，基准月度支出 `[MONTHLY_BASE]/月`）。平台工程师可在交互式成本与浪费对比 SVG 矩形树图中点击命名空间，实时拖动规格调优（Right-Sizing）、竞价实例比例（Spot Mix）与预留节省承诺滑块，并一键模拟应用具体的浪费治理建议，即时查看预期年化节支与集群能效变化。

- 目标受众：致力于削减 Kubernetes 闲置算力浪费的平台工程师、SRE 负责人、研发副总裁及云 FinOps 分析师。
- 目标：将不透明的容器账单转化为即时、可量化的资金节约方案，在交互式演示中无需配置任何云凭证即可开箱体验。
- 语气与调性：瑞士云财务级清晰度——锐利的等宽数字、高对比度的节支与浪费视觉语义，零多余干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对路径 ./assets/... 资源引用
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)
  - 在 src/content.ts 中基于 [BRAND]、[CLUSTER_NAME]、[ORG_NAME]、[MONTHLY_BASE] 与 [ENV_REGION] 预置 6 个真实感 Kubernetes 命名空间、6 条具体浪费治理操作、30 天消耗遥测数据以及集群规格调优计算逻辑，并将已应用的优化项与滑块预设持久化至 localStorage

## 变量
- [BRAND] — FinOps SaaS 产品名称（默认：“云账立方”）。虚构的 FinOps 平台品牌
- [CLUSTER_NAME] — 当前活跃的 Kubernetes 集群 ID（默认：“prod-us-east-mesh-01”）。显示在集群切换器中
- [ORG_NAME] — 组织名称（默认：“矢量系统”）。显示在左侧导航栏顶部
- [MONTHLY_BASE] — 当前未优化月度支出（默认：“$98,400”）。月度集群基准账单
- [ENV_REGION] — 集群规模摘要胶囊（默认：“生产环境 · 62 个工作节点”）。显示在顶部导航栏
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/cloud-finops-kubernetes-cost-dashboard（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cloud-finops-kubernetes-cost-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
