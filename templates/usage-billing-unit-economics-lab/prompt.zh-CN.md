> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 用量计费单位经济学实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超深度瑞士机构级用量计费与单位经济学模拟器，预载 '[MODEL_NAME]'（计量单位：'[METER_UNIT]'，[CURRENCY]）。采用明亮档案石材色（`#F7F8FA`）、清爽白色卡片、高管墨色（`#0F172A`）、机构靛蓝（`#3730A3`）、盈利翡翠绿（`#047857`）和利润悬崖绯红（`#DC2626`）配色，直接在 TypeScript 中运行真正的确定性种子 **1,000 客户重尾对数正态用量模拟**，因此每次滑块变动都会在 <10ms 内重新计算全部 1,000 个独立客户账单、精确 COGS 和精确边际贡献！整合四个深度集成的视图：(1) 费率卡与利润指挥台（左侧栏：配置混合基础订阅 `$`、包含用量额度、3 个渐进超额层级（阈值与单价可编辑）、年度承诺折扣 %、固定基础设施开销、每单位可变 COGS——例如 GPU/Token 成本；中央舞台：5 张实时高管 KPI 卡片——月度 ARR、混合毛利率 %、亏损账户 %、净收入留存率 NRR %、LTV:CAC——位于两个交互式 SVG 可视化之上：一个 **1,000 客户收入 vs 利润率 % 散点图**，实时高亮绯红利润悬崖重尾离群点，以及一个 **MRR 与 NRR 扩张瀑布图**，分解基础、包含池、渐进超额、扩张和流失）；(2) **5×5 毛利率敏感性与队列十分位表**（交互式矩阵，交叉超额单价 × 每单位可变 COGS，外加 P10/P50/P90/P99 客户十分位细分，精确揭示前 1% 鲸鱼客户如何影响混合利润率）；(3) **实时买家自助报价估算器**（交互式面向客户的估算器，由你精确设计的费率卡驱动，让买家输入席位、月度计量用量以及年度 vs 月度期限，查看逐层分项账单明细和有效单位费率！）；以及 (4) **结构化费率卡 Schema 与导出**（导出生产计费费率卡 `.json`、1,000 账户模拟队列 `.csv`、JSON 场景保存/加载，以及 `@media print` CFO 董事会定价备忘录 PDF）。预载 4 个完整 AI/云业务模型（Agentic AI Credit Platform、LLM Token Inference API、Serverless Vector Database、Cloud GPU Batch Engine）和 50 步撤销/重做。

- 受众：AI 初创公司创始人、SaaS CFO、RevOps 架构师、设计信用/Token 定价的产品经理，以及风险分析师。
- 目标：在一个机构级工作台中，让复杂的 AI 单位经济学和重尾利润风险在视觉上无可辩驳且可操作。
- 基调：瑞士董事会级定量严谨：通透日光般的清晰、可扫读的表格数字、鲜明的红/绿诊断纪律。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-serif (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/inter（400、500、600）、@fontsource/ibm-plex-serif（500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/engine/ 中架构 13+ 个模块化 TypeScript 文件（prng.ts 种子化 Box-Muller 对数正态生成器，生成 1,000 个真实重尾客户工作负载；billingEngine.ts 计算精确的阶梯/批量/套餐层级账单、包含池消耗、可变 COGS + 固定席位开销、客户级毛利率 %、NRR 与 LTV:CAC；sensitivity.ts 生成 5x5 价格 × COGS 利润率矩阵与 P10..P99 十分位数）、src/presets/（billingModels.ts 包含 4 个不同的 AI/Cloud 计量模型，经过校准，使得在测试激进的无限制/统一费率方案与智能阶梯层级时，利润悬崖变得生动可见！）、src/store/（billingStore.ts 带 50 步撤销/重做）、src/components/（TopBar.tsx、RateCardRail.tsx、MarginCommandDeck.tsx、ScatterMarginChart.tsx、NrrWaterfallChart.tsx、SensitivityDecilesView.tsx、BuyerQuoteView.tsx、SchemaExportView.tsx）和 src/exporters/（exportBilling.ts）。
  - 包含一键“Compare Flat-Rate vs Graduated Hybrid”切换或预设胶囊，让创始人立即看到统一费率无限制层级如何创造深红色重尾利润悬崖，而阶梯超额层级如何将混合毛利率从约 54% 挽救至约 78%！
  - 确保每个 SVG 图表（1,000 客户散点图、NRR 瀑布图、阶梯价格曲线）都包含丰富的交互式悬停工具提示，显示确切的客户十分位数、使用量、账单、COGS 和利润率 %。
  - 实现完整的离线导出：结构化 Billing Rate-Card `.json`、1,000 客户模拟 Cohort Ledger `.csv`、JSON 模型保存/加载，以及 `@media print` CFO Pricing Board Memo。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对所有 4 个模型、所有 4 个视图、费率卡滑块编辑、Buyer Quote 估算器和导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 平台名称（默认："MeterCraft"）。虚构的变现与计费工作室名称
- [MODEL_NAME] — 默认计费模型（默认："Agentic AI Credit Model"）。初始加载的用量定价架构
- [METER_UNIT] — 主要计费计量单位（默认："1K Agent Runs"）。用量计量单位标签
- [CURRENCY] — 货币代码（默认："USD"）。用于计费与 COGS 计算的货币代码
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/usage-billing-unit-economics-lab（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/usage-billing-unit-economics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
