> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Cron 调度与夏令时冲突实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清爽日光瑞士风格的 cron 表达式、时区 DST 隐患与多任务队列重叠调试器（[BRAND]，预加载 '[DEFAULT_CRON]'、'[DEFAULT_TZ]'、'[FLEET_BADGE]'）。将 5 字段 POSIX cron 语法实时解析为人类可读英文，检测 DST 春季拨快导致的跳过运行和秋季拨回导致的重复计费运行，在交互式 SVG 甘特图上可视化 24 小时任务队列并发重叠，并导出 K8s CronJob / GitHub Actions / systemd 配置。

- 受众：后端工程师、SRE、DevOps 负责人，以及运维定时生产工作负载的数据管道维护者。
- 目标：在部署到生产前，以即时视觉清晰度和可直接复制的基础设施 YAML，捕获静默的 DST 跳过/重复 cron 事故和 `:00` 批处理踩踏。
- 语气：日光瑞士式可靠性清晰感——清爽的雪花石膏画布、精准的祖母绿/琥珀/绯红风险标记、表格化等宽调度，以及零暗色霓虹冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个真正的确定性 5 字段 POSIX Cron 解析器与匹配器（`src/lib/cronParser.ts`），支持 `*`、`*/n`、逗号列表 `1,15`、范围 `1-5`、步进范围 `0-30/5`、语法验证错误、人类可读的英文翻译、接下来 10 次的相对触发偏移（`In 2h 14m · Mon 02:30`）、真实的 DST 风险分析（检查分钟/小时是否在遵守 DST 的时区中命中 `01:00–02:59`，对比安全的 `UTC`），以及 24 小时多任务并发冲突检测。
  - 绝不在运行预览中显示硬编码的日历年（`2024`、`2025`、`2026`、`2027`）——格式化为简洁的星期 + 相对偏移（`Mon · 02:30 EST · +14h`、`DST Spring Transition Sun · 02:30 SKIPPED`），并将编辑后的任务队列持久化到 localStorage。

## 变量
- [BRAND] — Cron 调试器控制台名称（默认："TickGuard"）。虚构的瑞士 DevOps 可靠性工具
- [BRAND_SLUG] — 小写域名标识（默认："tickguard"）。用于导出的 Kubernetes YAML 元数据
- [DEFAULT_CRON] — 初始可编辑的 5 字段 cron 表达式（默认："15 2 * * *"）。当选择 NY/London 时触发实时 DST 春季前跳警告
- [DEFAULT_TZ] — 初始选中的时区标签（默认："America/New_York (DST Observed)"）。立即演示 DST 危险检测
- [FLEET_BADGE] — 队列状态摘要胶囊（默认："5 Active Fleet Jobs · Live Overlap Check"）。顶栏徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/cron-schedule-dst-collision-lab（默认：是；删除此行以移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cron-schedule-dst-collision-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
