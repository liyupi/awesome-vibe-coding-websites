> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Agentic AI 工作区发布页

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[PRODUCT_TAGLINE]」，可通过 `[CLI_CMD]` 快速安装，[STARTING_PRICE]/席位起）打造的旗舰级超高水准 AI 开发者工作区发布官网。以深空蓝宝石黑曜石为舞台，映衬电光钴蓝体积光束与棱镜薄荷绿精密高亮，首屏即内嵌真正可交互的实时多 Agent 工作区模拟器：访客点击 4 个真实工程工作流中的任意一项（「认证迁移至 Passkeys」、「修复 P99 查询锁」、「生成端到端测试矩阵」、「审计支付 Webhook」），即可在首屏直观看到流式并行 DAG 执行图、实时 Agent 运行日志、毫秒级延迟计数器与语法着色代码 Diff 现场演进。首屏之下每个区块均保持鲜活可交互：6 枚微交互 Bento 能力瓷砖、交互式工作负载吞吐/延迟基准可视化仪、实时团队席位与账单定价计算器，以及交互式 CLI / 抢先体验抽屉。

- 目标受众：AI 创业公司创始人、开发者工具团队、工程副总裁以及发布旗舰 SaaS 平台的技术产品营销团队。
- 核心目标：为 AI SaaS 产品发布页树立全新的视觉与交互标杆——在第一帧即以真实可交互的能力证明实力，拒绝虚假静态截图与廉价紫粉渐变。
- 语调风格：锋锐清晰的工程明晰度、沉稳的技术权威感、利落触感速度，零浮夸营销套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径资源在任意部署目录下稳定解析。
  - 在 src/main.tsx 中直接引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在首屏背后构建丝滑克制的蓝宝石-钴蓝体积光束与精密坐标网格 Canvas2D 背景（零重度 GPU 卡顿，完整支持 prefers-reduced-motion），并搭配清晰的交互式 SVG DAG 节点图与基准曲线。
  - 将品牌变量（[BRAND]、[PRODUCT_TAGLINE]、[CLI_CMD]、[STARTING_PRICE]）、全部 4 个交互式首屏 Agent 工作流（含真实步骤 DAG 节点、耗时与统一代码 Diff）、6 组 Bento 微组件数据、3 套基准工作负载配置、定价档位与 FAQ 集中管理于 src/content.ts。
  - 确保零控制台报错、零外部 API 调用，1440x900 首屏构图利落完整，390x844 单栏响应式洁净无瑕。

## 变量
- [BRAND] — AI 工作区产品名称（默认：「曜网矩阵」）。原创 AI 工程平台名称
- [PRODUCT_TAGLINE] — 首屏核心产品主张（默认：「以原生速度编排并行智能体。」）。凝练的首屏主标题宣言
- [CLI_CMD] — 快速启动 CLI 命令（默认：「npx yaowang-grid init」）。展示于首屏与行动号召区的一键复制命令
- [STARTING_PRICE] — 专业版席位起始价（默认：「¥168」）。定价区按月起始席位价格
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/agentic-ai-workspace-launch-page（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/agentic-ai-workspace-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
