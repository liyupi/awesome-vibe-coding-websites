> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Agentic AI 工作区发布页

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（'[PRODUCT_TAGLINE]'，可通过 `[CLI_CMD]` 安装，起价 [STARTING_PRICE]/席位）打造一个旗舰级、极致工艺的 AI 开发者工作区发布网站。场景设定于深空蓝宝石-黑曜石（sapphire-obsidian）之中，由电钴蓝体积光束照亮，并辅以棱镜薄荷绿精准点缀；首屏（hero）内嵌一个真正可交互的实时多智能体工作区模拟器，访客可点击 4 个真实工作流中的任意一个（'Migrate Auth to Passkeys'、'Fix P99 Query Lock'、'Generate E2E Matrix'、'Audit Stripe Webhook'），并在首屏之上观看流式并行 DAG 执行图、实时智能体日志、毫秒级延迟计时器和语法高亮代码差异实时运行。首屏之下，每个区块都保持鲜活：6 个微交互 Bento 能力磁贴、一个可交互的工作负载吞吐量/延迟基准可视化器、一个实时团队席位与账单定价计算器，以及一个可交互的 CLI / 早期访问抽屉。

- 受众：AI 初创公司创始人、开发者工具团队、工程副总裁，以及发布旗舰 SaaS 平台的技术产品营销人员。
- 目标：为 AI SaaS 产品发布页面树立全新的视觉与交互黄金标准——在第一帧就以交互方式证明能力，不依赖任何一张伪造的静态截图或通用的紫色渐变。
- 基调：锐利的工程清晰度、沉静的技术权威感、可触知的迅捷感、零炒作陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源在任何位置都能干净地解析。
  - 在 src/main.tsx 中直接导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 hero 后方构建丝滑、微妙的体积蓝宝石钴光速与精确坐标网格 Canvas2D 背景（零重 GPU 卡顿，完全支持 prefers-reduced-motion），外加清晰的交互式 SVG DAG 节点图和基准曲线。
  - 在 src/content.ts 中集中管理品牌变量（[BRAND]、[PRODUCT_TAGLINE]、[CLI_CMD]、[STARTING_PRICE]）、所有 4 个交互式 hero 代理工作流（含逼真的步骤 DAG 节点、时长和统一代码差异）、6 个 bento 小部件数据集、3 个基准工作负载配置文件、定价层级和 FAQ 条目。
  - 确保零控制台错误、零外部 API 调用、在 1440x900 下清晰的首屏 hero 构图，以及在 390x844 下无瑕的单列响应式。

## 变量
- [BRAND] — AI 工作区产品名称（默认：“Helios Grid”）。虚构的 AI 工程平台名称
- [PRODUCT_TAGLINE] — 主视觉产品承诺（默认：“Orchestrate parallel agents at native speed.”）。简洁的主视觉标题陈述
- [CLI_CMD] — 快速开始 CLI 命令（默认：“npx helios-grid init”）。在主视觉和 CTA 中展示的一行可复制命令
- [STARTING_PRICE] — Pro 席位起始价格（默认：“$24”）。定价部分展示的每月起始席位价格
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/agentic-ai-workspace-launch-page（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/agentic-ai-workspace-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
