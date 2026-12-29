> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年副业启动计划器

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与交互保持不变。

## 简介
构建 `[BRAND]`，一款面向独立开发者与单人创客的精密暗色系新年 90 天副业与微 SaaS 启动工作台 Web 应用，用于推动 `[PRODUCT_NAME]`（`[PRODUCT_PITCH]`）面向 `[TARGET_AUDIENCE]` 完成从验证到收款的闭环。整体采用黑曜石遥测质感表面、1px 建筑级细线网格、高亮电光青柠（Volt Lime）行动与营收主色以及信号青（Signal Cyan）阶段流转指示色。应用首屏直接进入预填充真实感示例数据的可操作驾驶舱，包含：（1）实时冲刺遥测总览（Hero Sprint Telemetry Deck），内置自定义双环 SVG 冲刺就绪度仪表盘与 4 项动态 KPI 指标；（2）可交互 12 周横向甘特发布时间线（第 1–12 周，覆盖需求验证、精益 MVP、候补名单预热、公开发布、首批 10 位付费客户五大阶段），支持点击里程碑条循环切换状态、行内编辑、阶段筛选与新增里程碑；（3）实时逆向 MRR 漏斗计算器，集成滑块、目标预设、4 阶段渐收式 SVG 转化漏斗图及 ARPU 定价杠杆矩阵；（4）支持多渠道筛选的获客实战清单；（5）第 1–12 周营收与增长周报台账及双序列 SVG 累计 MRR 对比目标曲线；（6）自动 `localStorage` 本地持久化、一键导出 Markdown 启动计划（支持复制与 `.md` 文件下载）、JSON 备份与恢复以及清晰的 `@media print` 打印样式。全部文案与初始示例数据集中存放于单一 `src/content.ts` 文件中，全站严禁硬编码公历年份或固定日期。

- 目标受众：执行 90 天纪律化冲刺、从零构想到首批经常性收入（MRR）的独立开发者、单人程序员、产品设计师与副业创始人。
- 产品目标：为单人创客提供开箱即用的副业发布操作系统——调整营收目标、切换甘特里程碑状态、勾选分发任务与录入每周增长数据时，所有 KPI、图表与 Markdown 导出内容实时联动。
- 视觉与文案语气：建筑感、克制利落、务实高效、遥测数据驱动、贴近实战创始人视角——零鸡汤口号、零空洞修辞，每一项数字皆可执行。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在子路径托管下正常解析且不生成 source map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在 `tailwind.config.js` 中映射 `fontFamily.display`、`fontFamily.sans` 与 `fontFamily.mono`。
  - 将全部可配置变量（`[BRAND]`、`[PRODUCT_NAME]`、`[PRODUCT_PITCH]`、`[FOUNDER_HANDLE]`、`[TARGET_AUDIENCE]`、`[CREDIT]`）、5 大发布阶段定义、16 条初始 12 周甘特里程碑、3 套逆向 MRR 场景预设、16 条获客实战清单以及第 1–6 周初始营收台账集中存放在单一强类型文件 `src/content.ts` 中。
  - 将全部用户状态（当前冲刺周次 1–12、甘特里程碑、逆向漏斗计算器参数、获客清单勾选状态与周营收台账）持久化写入 `localStorage`（键名基于 `[BRAND]` 生成 slug，如 `firstdollar-os-state-v1`），并提供一键导出 JSON、导入 JSON 与重置示例数据操作。
  - 在纯前端实现确定性 Markdown 导出（支持一键复制到剪贴板与通过 Blob 下载 `90-day-launch-plan.md`），自动汇总实时品牌信息、漏斗测算结果、按阶段分组的甘特清单、获客执行进度以及周营收 Markdown 表格。
  - 在 `src/index.css` 中编写专属 `@media print` 打印样式表：隐藏顶部操作按钮、弹窗遮罩与表单输入控件，将背景切换为适合纸面打印的纯净白底、高对比深色文字与清晰边框，使冲刺摘要、12 周路线图、漏斗目标与营收记录分页排版整洁。
  - 对所有 KPI 数值、周次标签、滑块读数、漏斗指标与台账单元格启用 `font-variant-numeric: tabular-nums`，确保实时交互时数字零抖动。
  - 兼顾桌面端（1440x900）与移动端（390x844）无横向页面溢出：移动端将 12 周甘特图包裹在独立横向滚动容器内并提供紧凑卡片列表切换模式，计算器控制区与 SVG 漏斗上下堆叠，顶部导航收拢为流畅的横向滚动锚点胶囊。

## 变量
- [BRAND] — 工作台系统名称（默认：「首金 OS」）。显示在顶部导航栏、品牌字标、文档标题与 Markdown 导出页眉的虚构启动工作台名称。
- [PRODUCT_NAME] — 副业产品名称（默认：「账单脉搏」）。在 90 天冲刺周期内计划推出的虚构微 SaaS 或数字产品名称。
- [PRODUCT_PITCH] — 一句话产品定位（默认：「面向独立工作室的自动化逾期账单催收与现金流预警工具」）。展示在冲刺遥测总览与导出计划书中的精炼一句话价值主张。
- [FOUNDER_HANDLE] — 创客代号（默认：「@林屿_ships」）。显示在工作台徽章与导出启动档案中的虚构独立创客标识。
- [TARGET_AUDIENCE] — 目标客群（默认：「独立设计工作室与精品自由职业团队」）。贯穿验证里程碑、漏斗说明与获客任务的具体细分客户群体。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-side-hustle-launch-planner（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。当你更换变量值时，请同步改写所有标题、正文、标签与示例数据，保持相近篇幅、语气与结构；布局、色彩、字体与动效保持原规范。
请将所有文案、资源路径与链接集中保存在单一内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-side-hustle-launch-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
