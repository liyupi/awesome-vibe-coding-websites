> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 用量计费单位经济实验室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一套高度深度的瑞士机构级按量计费与单位经济模型模拟器，默认预载「[MODEL_NAME]」（计量单位：「[METER_UNIT]」，[CURRENCY]）。整体采用通透档案浅石底色（`#F7F8FA`）、利落纯白卡片、高管墨黑（`#0F172A`）、机构靛蓝（`#3730A3`）、健康盈利翡翠绿（`#047857`）与毛利悬崖绯红（`#DC2626`），直接在 TypeScript 中运行确定性随机种子的 **1,000 客户重尾对数正态用量模拟**，确保任意滑块调整都能在 10ms 内重算全部 1,000 个独立客户账单、精确 COGS 成本与贡献毛利率！整合四大深度联动视图：（1）费率卡与毛利指挥台（左侧栏：配置混合基础订阅费 `$`、内含免费额度、3 档可编辑阈值与单价的阶梯超额计费、年付承诺折扣 %、固定基础设施分摊成本，以及单位可变 COGS 成本——如 GPU/Token 推理成本；中央舞台：5 张实时高管 KPI 卡片——月度年化 ARR、综合毛利率 %、亏损客户占比 %、净收入留存率 NRR %、LTV:CAC——上方俯瞰两幅交互式 SVG 可视化图表：**1,000 客户收入与毛利率 % 散点图**实时标红毛利悬崖重尾异常大户，以及**MRR 与 NRR 扩张瀑布图**拆解基础费、额度池、阶梯超额、增购扩张与流失）；（2）**5×5 毛利率敏感性矩阵与分位群组表**（交叉映射超额单价 × 单位可变 COGS 的交互式热力矩阵，外加 P10/P50/P90/P99 客户分位拆解，精准揭示头部 1% 超大用量客户如何拉低综合毛利）；（3）**实时买家自助报价估算器**（完全由你所设计的精确费率卡驱动的面向客户报价器，买家可输入席位数、月度计量用量以及年付/月付周期，实时查看逐档明细账单与有效综合单价！）；（4）**结构化费率卡 Schema 与导出中心**（导出生产可用的计费费率卡 `.json`、1,000 客户模拟群组台账 `.csv`、JSON 方案保存/载入，以及支持 `@media print` 的 CFO 董事会定价备忘录 PDF）。预载 4 套完整 AI/云服务商业模型（智能体 AI 积分平台、LLM Token 推理 API、无服务器向量数据库、云端 GPU 批处理引擎），并支持 50 步撤销/重做。

- 受众：AI 创业公司创始人、SaaS CFO、RevOps 营收架构师、设计积分/Token 定价的产品经理及风险投资分析师。
- 目标：将复杂的 AI 单位经济模型与重尾毛利风险浓缩为一眼清晰、可直接指导定价决策的机构级工作台。
- 调性：瑞士董事会议室般的量化严谨：明净日光清晰度、易扫读等宽数字、犀利的红绿诊断纪律。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-serif (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/inter (400, 500, 600)、@fontsource/ibm-plex-serif (500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在以下目录中架构 13 个以上模块化 TypeScript 文件：src/engine/（prng.ts 基于确定性种子的 Box-Muller 对数正态生成器，生成 1,000 个贴近现实的重尾客户负载；billingEngine.ts 计算精确的阶梯/累进/套餐档位账单、内含额度消耗、可变 COGS + 固定席位分摊、客户级毛利率 %、NRR 与 LTV:CAC；sensitivity.ts 生成 5x5 价格 × COGS 毛利矩阵与 P10..P99 分位表）、src/presets/（billingModels.ts 包含 4 套精心校准的 AI/云计量模型，使测试激进无限量包月套餐与精巧阶梯定价时的毛利悬崖差异一目了然！）、src/store/（billingStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、RateCardRail.tsx、MarginCommandDeck.tsx、ScatterMarginChart.tsx、NrrWaterfallChart.tsx、SensitivityDecilesView.tsx、BuyerQuoteView.tsx、SchemaExportView.tsx）以及 src/exporters/（exportBilling.ts）。
  - 提供一键「对比一口价无限量 vs 混合阶梯计费」开关或预设胶囊，让创始人直观看到一口价无限量套餐如何引发绯红重尾毛利悬崖，而阶梯超额定价如何将综合毛利率从约 54% 拯救至约 78%！
  - 确保每一幅 SVG 图表（1,000 客户散点图、NRR 瀑布图、阶梯单价曲线）均具备丰富的悬停提示框，展示精确客户分位、用量规模、账单金额、COGS 与毛利率 %。
  - 实现完整离线导出：结构化计费费率卡 `.json`、1,000 客户模拟群组台账 `.csv`、JSON 模型保存/载入，以及支持 `@media print` 的 CFO 董事会定价备忘录。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端与 prefers-reduced-motion 全面验证全部 4 套模型、4 大视图、费率滑块调节、买家报价估算器与导出流程，确保零控制台报错。

## 变量
- [BRAND] — 平台名称（默认值：「量度工坊」）。虚构的商业化与计费设计工作室名称
- [MODEL_NAME] — 默认计费模型（默认值：「智能体 AI 积分模型」）。初始加载的按量定价架构
- [METER_UNIT] — 核心计费计量单位（默认值：「千次智能体调用」）。用量计量单位标签
- [CURRENCY] — 货币代码（默认值：「CNY」）。计费与 COGS 测算所用货币代码
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/usage-billing-unit-economics-lab 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/usage-billing-unit-economics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
