> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 多云 AI GPU FinOps 支出控制台

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（“[ORG_BADGE]”、“[BILLING_CYCLE]”，月度基准消耗“[MONTHLY_BURN]”）打造的日光瑞士风格 AI 基础设施 FinOps 支出控制台。直观揭示闲置 GPU 算力浪费，通过跨工作负载 SM/Tensor 利用率热力图定位低效节点，实时模拟预留实例 / 抢占式 Spot / 自动休眠节流方案，并一键导出可供 CFO 审阅的成本优化简报。

- 受众：AI 工程副总裁、FinOps 总监、机器学习平台负责人，以及需要管控每月数十万美元 GPU 云账单的技术型 CFO。
- 目标：将晦涩难懂的多云加速器账单转化为清晰、以美元精确量化的浪费诊断与一键承诺/规格调整动作。
- 调性：日光瑞士财务精密感——利落的等宽表格数字、无视觉噪点的高信息密度，以及即刻建立的高管级可信度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 @fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将所有 GPU 集群利用率指标、计费档位（按需 On-Demand vs 1 年期预留 Reserved vs 抢占式 Spot）与交互式规格优化操作作为确定性前端状态管理，并干净地持久化至 `localStorage`。

## 变量
- [BRAND] — AI FinOps 控制台品牌名（默认：“算账云台”）。虚构的 GPU FinOps SaaS 品牌
- [ORG_BADGE] — 集群规模与组织徽章（默认：“生产 ML 集群 · 512 GPUS”）。顶栏展示的集群汇总徽章
- [BILLING_CYCLE] — 账期标签（不含公历年份）（默认：“账单周期 W1–W12”）。不含具体年份的时间范围胶囊
- [MONTHLY_BURN] — 月度基准 GPU 支出读数（默认：“$412,800”）。参考基准月消耗标签
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/multi-cloud-ai-gpu-finops-spend-console（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/multi-cloud-ai-gpu-finops-spend-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
