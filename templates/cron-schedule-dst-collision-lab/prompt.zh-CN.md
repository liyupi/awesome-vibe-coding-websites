> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Cron 调度与夏令时冲突实验室

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款明亮瑞士工程风的 Cron 表达式、时区夏令时（DST）隐患与多任务集群并发重叠调试台（[BRAND]，预加载「[DEFAULT_CRON]」、「[DEFAULT_TZ]」、「[FLEET_BADGE]」）。支持实时解析 5 字段 POSIX Cron 语法并译为通俗易懂的自然语言说明，精准侦测夏令时春季拨快导致的跳过执行与秋季拨慢导致的重复计费执行，在交互式 SVG 甘特图上可视化 24 小时任务集群并发重叠窗口，并可导出 K8s CronJob / GitHub Actions / systemd 配置。

- 目标受众：运维生产定时任务的后端工程师、SRE、DevOps 负责人及数据管道维护人员。
- 核心目标：在上线生产环境前，以直观清晰的视觉呈现与即拷即用的基础设施 YAML 配置，提前捕获静默的夏令时跳过/重复执行故障与 `:00` 整点批处理踩踏。
- 语气风格：日光瑞士可靠性清晰感——洁净雪花白画布、精准的翡翠绿/琥珀橙/绯红风险标记、等宽对齐调度表，摒弃浮夸暗黑霓虹。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正确定性的 5 字段 POSIX Cron 解析与匹配引擎（`src/lib/cronParser.ts`），支持 `*`、`*/n`、逗号列表 `1,15`、范围 `1-5`、步长范围 `0-30/5`、语法校验报错、通俗自然语言转译、未来 10 次相对触发偏移（如 `2 小时 14 分后 · 周一 02:30`）、真实夏令时风险分析（检测分/时是否落入实行夏令时时区的 `01:00–02:59` 区间并对比安全的 `UTC`），以及 24 小时多任务并发冲突检测。
  - 严禁在执行预览中显示硬编码日历年份（`2024`、`2025`、`2026`、`2027`）——统一格式化为星期 + 相对偏移（如 `周一 · 02:30 EST · +14h`、`夏令时春季切换 周日 · 02:30 已跳过`），并将编辑后的任务集群持久化至 localStorage。

## 变量
- [BRAND] — Cron 调试控制台名称（默认：「刻盾 TickGuard」）。虚构的瑞士 DevOps 可靠性工具
- [BRAND_SLUG] — 小写域名标识（默认：「tickguard」）。用于导出的 Kubernetes YAML 元数据
- [DEFAULT_CRON] — 初始可编辑 5 字段 Cron 表达式（默认：「15 2 * * *」）。选择纽约/伦敦时区时立即触发夏令时春季拨快告警
- [DEFAULT_TZ] — 初始选中时区标签（默认：「America/New_York（实行夏令时）」）。开箱即刻演示夏令时隐患检测
- [FLEET_BADGE] — 集群状态摘要胶囊（默认：「5 个活跃集群任务 · 实时重叠检测」）。顶栏状态徽章
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/cron-schedule-dst-collision-lab（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cron-schedule-dst-collision-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
