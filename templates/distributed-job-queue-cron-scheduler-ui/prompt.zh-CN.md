> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 分布式任务队列 Cron 调度器 UI

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款名为 [BRAND] 的暗黑模式分布式工作节点队列与 Cron 定时调度编排控制台，管理集群 `[CLUSTER_ID]`（[WORKER_COUNT]，默认聚焦队列 `[PRIMARY_QUEUE]` 与初始定时表达式 `[DEFAULT_CRON]`）。为后端工程师提供实时可视化 5 字段 Cron 表达式构建器与真实后续触发时间计算器，并配备基于 localStorage 持久化的交互式多队列与死信队列（Dead-Letter）重试工作台。

- 目标受众：运维后台任务工作节点、Webhook、ETL 流水线与周期性 Cron 调度任务的后端工程师、SRE 及平台研发团队。
- 目标：在一个利落的控制平面内，让排查死信失败任务、重试阻塞任务以及验证复杂 5 字段 Cron 表达式变得轻松高效。
- 语气与调性：基础设施级可靠性——锐利的黑曜石面板、高对比度状态胶囊与精确等宽遥测数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对路径 ./assets/... 资源引用
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)
  - 在 src/cronParser.ts 中编写纯净的纯 TypeScript 5 字段 Cron 表达式校验器、自然语言可读翻译器与未来 8 次触发时间计算器（将未来触发槽位格式化为星期 + HH:MM UTC 与相对倒计时，如“12 分钟后”——绝不硬编码公历年份！）
  - 在 src/content.ts 中基于 [BRAND]、[CLUSTER_ID]、[PRIMARY_QUEUE]、[DEFAULT_CRON] 与 [WORKER_COUNT] 预置 4 个真实感工作队列、12 个多状态任务（执行中、延迟中、已完成、失败死信——附 JSON 载荷与堆栈跟踪）以及 5 条定时 Cron 调度任务，并将所有重试、手动触发、暂停及新建 Cron 调度持久化至 localStorage

## 变量
- [BRAND] — 任务编排产品名称（默认：“脉动队列”）。虚构的任务队列 SaaS 品牌
- [CLUSTER_ID] — 工作节点集群标识符（默认：“us-east-workers-01”）。显示在顶部徽章中
- [PRIMARY_QUEUE] — 核心主队列标识（默认：“billing-webhooks”）。侧边栏首个队列
- [DEFAULT_CRON] — 初始 5 字段 Cron 字符串（默认：“0 */2 * * 1-5”）。Cron 构建器初始表达式
- [WORKER_COUNT] — 工作节点池摘要标签（默认：“18 / 24 并发槽位”）。显示在顶部状态胶囊中
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/distributed-job-queue-cron-scheduler-ui（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/distributed-job-queue-cron-scheduler-ui?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
