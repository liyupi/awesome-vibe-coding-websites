> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 分布式任务队列定时调度器 UI

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的深色模式分布式工作队列与 cron 调度编排控制台，管理 `[CLUSTER_ID]`（[WORKER_COUNT]，以 `[PRIMARY_QUEUE]` 和起始 cron `[DEFAULT_CRON]` 为锚点）。为后端工程师提供实时可视化的 5 字段 Cron 表达式构建器 + 真实即将运行时间计算器，以及一个持久化在 localStorage 中的交互式多队列与死信重试工作台。

- 受众：运维后台工作进程、webhook、ETL 管道和周期性 cron 调度的后端工程师、SRE 和平台团队。
- 目标：让检查死信失败、重试停滞任务和验证棘手的 5 字段 cron 表达式在一个清晰的控制平面中变得轻而易举。
- 基调：基础设施可靠性——清晰的黑曜石质感表面、高对比度状态胶囊、精确的等宽遥测。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/cronParser.ts 中编写一个简洁的纯 TypeScript 5 字段 Cron 表达式验证器、纯英文人性化器和下次 8 次即将运行的调度器（用星期几 + HH:MM UTC 和相对增量（如 'In 12m'）干净地格式化即将到来的时段——零硬编码日历年！）
  - 在 src/content.ts 中预填充 4 个真实的工作队列、12 个多状态作业（Active、Delayed、Completed、Failed Dead-Letter，带 JSON 负载和堆栈跟踪）和 5 个计划 cron 作业，以 [BRAND]、[CLUSTER_ID]、[PRIMARY_QUEUE]、[DEFAULT_CRON] 和 [WORKER_COUNT] 为键，将所有重试、触发器、暂停和新 cron 计划保存到 localStorage

## 变量
- [BRAND] — 编排器产品名称（默认："QueuePulse"）。虚构的任务队列 SaaS 品牌
- [CLUSTER_ID] — Worker 集群标识符（默认："us-east-workers-01"）。显示在页头徽章中
- [PRIMARY_QUEUE] — 精选主队列 slug（默认："billing-webhooks"）。侧边栏中的第一个队列
- [DEFAULT_CRON] — 初始 5 字段 cron 字符串（默认："0 */2 * * 1-5"）。Cron 构建器中的初始表达式
- [WORKER_COUNT] — Worker 池摘要标签（默认："18 / 24 Concurrency Slots"）。显示在顶部状态胶囊中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/distributed-job-queue-cron-scheduler-ui（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/distributed-job-queue-cron-scheduler-ui?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
