> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 多云 AI GPU FinOps 支出控制台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND]（'[ORG_BADGE]'、'[BILLING_CYCLE]'、基线月度消耗 '[MONTHLY_BURN]'）的日间瑞士风格 AI 基础设施 FinOps 控制台。呈现空闲 GPU 浪费，可视化跨工作负载的 SM/Tensor 利用率热力图，实时模拟 Reserved/Spot/Auto-Suspend 节省，并导出可供 CFO 使用的优化简报。

- 受众：AI 工程副总裁、FinOps 总监、ML 平台负责人，以及正在控制六位数月度 GPU 云账单的技术型 CFO。
- 目标：将不透明的多云加速器发票转化为清晰的、以美元计价的浪费诊断，以及一键承诺/合理配置操作。
- 语气：日间瑞士金融精度——清晰的表格数字、高密度清晰度且无视觉噪音，以及即时的高管可信度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将所有 GPU 集群利用率指标、定价层级（On-Demand vs 1-Yr Reserved vs Preemptible Spot）以及交互式 right-sizing 操作保持为确定性的客户端状态，并干净地持久化到 localStorage 中。

## 变量
- [BRAND] — AI FinOps 控制台品牌名称（默认：“TensorLedger”）。虚构的 GPU FinOps SaaS 品牌
- [ORG_BADGE] — 机群规模与组织胶囊标签（默认：“PROD ML FLEET · 512 GPUS”）。顶栏中的集群摘要徽章
- [BILLING_CYCLE] — 计费周期标签（不含日历年）（默认：“BILLING CYCLE W1–W12”）。不含年份的时间范围胶囊标签
- [MONTHLY_BURN] — 基线月度 GPU 支出读数（默认：“$412,800”）。参考基线运行速率标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/multi-cloud-ai-gpu-finops-spend-console（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/multi-cloud-ai-gpu-finops-spend-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
