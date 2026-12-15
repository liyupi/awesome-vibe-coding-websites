> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 交互式甘特图资源规划器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个为 [BRAND] 打造的平静、富有触感的浅色模式交互式甘特图与关键路径资源规划器，用于管理 '[PROGRAM_NAME]'（'[TEAM_LABEL]'、'[HORIZON]'）。以温暖的石板白、清晰的细线边框、钴蓝色活动条、朱红色关键路径高亮和翡翠绿已完成进度填充精心打造，它将左侧可折叠的 WBS 任务树与右侧直接操作的 SVG/HTML 甘特图画布相结合，使用相对排期坐标（Week W01–W20 / Sprint S01–S10 / Day D01–D100——零日历日期！）。管理者可拖动条形以重新排期，拖动左右边缘以调整工期，切换关键路径高亮（通过前向/后向 CPM 拓扑遍历动态计算！），切换基线偏差幽灵条，点击任意条形在滑出式检查器中编辑进度百分比、负责人、每日工时、状态和前驱依赖，监控下方同步的团队容量与过度分配热力图（以琥珀色/绯红色高亮负载超过 100% 的团队成员），在 4 个视图之间切换（甘特图 + 容量分栏、完整工作负载矩阵、可筛选任务表、里程碑跟踪器），切换 3 个完整的预加载项目，撤销/重做编辑，并导出清晰的离线 SVG/PNG 排期图、CSV 任务表或横向 `@media print` 高管 PDF。

- 受众：工程经理、技术项目经理、代理机构制作人、初创公司创始人以及硬件/软件发布负责人。
- 目标：交付一个真正交互、坚如磐石的 CPM 甘特图 + 团队容量工作台，在第一帧就呈现出干净利落的工程感，并能实时真正解决排期冲突。
- 基调：清晰的产品工程感、Linear 级别的触感克制、高可读性的运营式平静。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个真正的关键路径法（Critical Path Method，CPM）图调度器（src/engine/cpm.ts），计算最早开始/完成、最晚开始/完成、总浮动/松弛、关键路径任务 ID、依赖编辑时的循环检测、拖动前置任务时自动完成到开始的级联，以及每周每人利用率百分比（容量 = 40h/week）。
  - 在 src/content.ts 中编写 3 个完整、真实的 16–20 任务多工作流项目，仅使用相对进度标签（Day D01–D100、Week W01–W20、Sprint S01–S10——零日历日期）：(1) Platform v2.0 Launch、(2) Mobile App Rewrite、(3) Hardware EVT-to-MP Program。
  - 支持在甘特图任务条上直接指针拖动移动和边缘拖动调整大小，吸附到整天，实时 SVG 正交/贝塞尔依赖连接线，可切换的关键路径发光/描边，基线幽灵条对比，Add Task / Add Milestone / Auto-Level Conflicts 操作，以及 40 步撤销/重做 + localStorage 持久化。
  - 实现真正的离线导出：干净的独立甘特图 `.svg` 下载、Canvas 渲染的高 DPI `.png`、`.csv` 任务与资源进度表、JSON 项目保存/加载，以及横向 `@media print` Executive Schedule 样式表。
  - 遵循 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 规划工具名称（默认："CadencePlan"）。虚构的项目排期工具名称
- [PROGRAM_NAME] — 默认项目路线图名称（默认："Platform v2.0 Launch"）。初始加载的多工作流项目
- [TEAM_LABEL] — 默认工程团队（默认："Core Product & Infra"）。页眉副标题中的团队标签
- [HORIZON] — 相对排期时间范围（默认："16 Weeks · 8 Sprints"）。非日期的时长跨度标签
- [CREDIT] — 在页脚保留一个小型"Template by VibeFather"链接，指向 https://vibefather.ai/t/interactive-gantt-resource-planner（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/interactive-gantt-resource-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
