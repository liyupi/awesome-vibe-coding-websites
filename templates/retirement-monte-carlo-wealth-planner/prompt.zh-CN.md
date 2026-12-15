> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 退休蒙特卡洛财富规划器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款沉稳、可信赖的编辑式金融风格退休与净资产蒙特卡洛规划器 PWA，面向 [BRAND]（'[PLAN_TITLE]'，货币 '[CURRENCY_SYM]'，'[TARGET_SWR]'）。采用暖羊皮纸象牙色、深森林云杉绿、柔和鼠尾草绿、古金色，以及柔和赤陶色风险区间进行设计——完全不含任何虚假手机边框——它可从宽敞的桌面左侧栏多窗格工作台无缝适配到清爽的移动端底部标签应用（`Overview`、`Events`、`Portfolio`、`Stress`、`Debt`）。由真实的带种子 1,000 次试验客户端蒙特卡洛引擎驱动，跨相对年龄（Age 32 → Age 95，严格为零日历年！），它显示：(1) 主视觉生存概率仪表（'92.4% Plan Success · 1,000 Trials'）、中位遗产财富、FIRE 目标年龄和每月安全支出；(2) 主导的高 DPI Canvas2D 蒙特卡洛扇形图（P10/P25/P50/P75/P90 概率锥 + Scenario B 虚线对比叠加 + 交互式年龄悬停刷选）；(3) 图表正下方的交互式可拖拽人生事件条，用户可左右拖动里程碑芯片（Home Purchase Age 36、Sabbatical Age 41、Target Retirement Age 52、Pension Age 67）以实时重新计算全部 1,000 次试验；(4) 投资组合与税务桶分配 + 下滑路径工作室；(5) 通胀 / 收益顺序崩盘 / 安全提取率压力实验室；(6) 债务雪球 vs. 雪崩偿还模拟器；以及 (7) 真正的离线导出（`@media print` 高管计划 PDF、逐年龄 `.csv` 表格，以及 `.json` 保存/加载）。

- 受众：技术专业人士、独立创始人、规划财务独立的家庭，以及个人理财教育者。
- 目标：用一款宁静、深度交互的蒙特卡洛财富工作台取代令人生畏的退休电子表格，在笔记本电脑和手机上都能轻松运行。
- 语气：私人财富编辑式的宁静、清晰透明的数学、温暖令人安心的克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个真正的带种子 1,000 次试验的 Box-Muller 蒙特卡洛退休模拟器（src/engine/monteCarlo.ts），建模实际与名义通胀调整后回报、资产类别预期回报与波动率矩阵（股票（Equities）、债券（Bonds）、房地产（Real Estate）、现金（Cash））、年度储蓄缴款、税收桶提取顺序（应税（Taxable）→ 递延税（Tax-Deferred）→ 免税（Tax-Free））、一次性与经常性生活事件、可选的提前退休崩盘冲击（回报顺序压力测试），以及从当前年龄到 Age 95 每个年龄的 P10/P25/P50/P75/P90 百分位数。
  - 实现一个纯 TypeScript 的债务雪球（Debt Snowball）vs. 雪崩（Avalanche）逐月摊销比较器（src/engine/debtPayoff.ts），计算节省的总利息和节省的还款月数。
  - 遵循 track-standards.md 的移动优先 PWA 规范：绝不绘制假手机边框；`<768px` 使用清晰的原生底部标签栏（5 个目的地，>=44px 触摸目标）且零水平溢出；`>=768px` 使用干净的左侧导航栏 + 宽敞的分屏工作台。
  - 严格避免真实日历年（不使用 2026–2089）；每个图表轴、事件标签和 CSV 行都按年龄（`Age 32` → `Age 95`）和相对年份（`Yr +0` → `Yr +63`）标注。
  - 在 src/content.ts 中预填充 3 个真实家庭档案（提前 FIRE 工程师 Age 32、双收入家庭 Age 38、退休前优化者 Age 54），带 localStorage 持久化、场景 A vs B 快照比较，以及离线 CSV + JSON + `@media print` 高管财务计划 PDF 导出。
  - 尊重 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 财富应用品牌名（默认：“HarborPlan”）。虚构的个人财富规划器名称
- [PLAN_TITLE] — 默认计划档案标题（默认：“Age 32→95 FIRE Blueprint”）。初始激活的家庭场景
- [CURRENCY_SYM] — 显示货币符号（默认：“$”）。所有余额使用的货币符号
- [TARGET_SWR] — 默认提取率说明（默认：“3.75% SWR”）。安全提取率胶囊标签
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/retirement-monte-carlo-wealth-planner（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
