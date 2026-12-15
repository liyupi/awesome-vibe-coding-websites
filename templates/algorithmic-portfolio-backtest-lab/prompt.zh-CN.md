> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 算法投资组合回测实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余所有内容保持不变。

## 简介
一个为 [BRAND] 打造的锐利浅色模式瑞士机构级算法投资组合回测实验室（默认策略 '[STRATEGY_NAME]' 对比 '[BENCHMARK]'，初始资本 '[CAPITAL]'）。以档案纸张般的精确性设计（清透的雪花石膏背景、碳炭黑字体、代表正 alpha 的深沉机构森林祖母绿、代表回撤的柔和朱砂绯红、发丝级 1px 表格——零暗色霓虹杂乱），它在 6 个多资产序列上运行真实的确定性纯 TypeScript 量化模拟，覆盖 1,260 个交易时段（5 个合成市场周期，标记为 Cycle I–V / Sessions 001–1260，零日历日期）。用户可从 5 个系统化策略中选择，或实时自定义参数（Lookback Window、Rebalance Frequency、Target Volatility %、Max Drawdown Stop、Slippage bps、Commission bps、Initial Capital、Asset Weights），并立即观察：(1) 同步的高 DPI Canvas 权益曲线与基准叠加，带交互式十字准线提示框，(2) 水下回撤图，(3) 周期 × 时段收益热力图矩阵，(4) 实时 500 路径 Bootstrap 蒙特卡洛压力扇形图（P5/P25/P50/P75/P95）+ 制度压力情景（Rate Shock、Stagflation、Liquidity Crash），(5) 机构级 KPI 条（CAGR、Sharpe、Sortino、Max Drawdown、Calmar、Annualized Vol、Win Rate、95% Daily VaR），以及 (6) 可搜索/可排序的交易执行记录簿——外加真正的离线 CSV 记录簿下载、JSON 策略导出，以及干净的 `@media print` 单页机构级 Tear Sheet PDF。

- 受众：量化开发者、金融科技初创公司、投资组合经理、系统化交易员和金融教育者。
- 目标：证明一个复杂的数据密集型金融工程工作台，在客户端进行真实数学计算的同时，也能看起来像瑞士私人银行研究专著一样平静、清晰且权威。
- 语气：瑞士机构级严谨、数值精确、平静的高对比度编辑排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个带种子的确定性多资产收益生成器（src/engine/marketData.ts），跨 6 个资产类别生成 1,260 个相关的每日交易时段，具有真实的波动率聚集和状态转换（标记为 Cycle I–V 和 Session S001–S1260——严格禁止使用日历日期）。
  - 实现一个真正的纯 TypeScript 回测与风险引擎（src/engine/backtest.ts），计算每日 NAV、基准 NAV、含精确 bps 佣金/滑点拖累的再平衡交易、水下回撤序列、滚动 63 个交易时段 Sharpe、资产配置历史、CAGR、Sharpe、Sortino、Calmar、最大回撤、95% VaR、盈利因子，以及一个带种子的 500 路径块自举蒙特卡洛前向投影引擎。
  - 构建清晰的高 DPI Canvas2D 金融可视化（净值曲线 + 基准 + 十字准线擦洗、水下回撤图、蒙特卡洛扇形图、资产权重堆叠面积图），外加一个交互式 Cycle × Period 收益热力图和可排序/筛选的交易记录表。
  - 包含真正的离线导出：交易记录 `.csv` 下载、策略配置 `.json` 下载/导入，以及清晰的 `@media print` 机构级 Tear Sheet PDF 布局，外加用于自定义策略预设的 localStorage 持久化。
  - 将 [BRAND]、[STRATEGY_NAME]、[BENCHMARK]、[CAPITAL]、策略预设和术语表注释集中到 src/content.ts 中。遵循 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 研究平台名称（默认：“Meridian Quant”）。虚构的量化研究平台名称
- [STRATEGY_NAME] — 默认策略标题（默认：“Dual Momentum Alpha”）。初始启用的系统化策略
- [BENCHMARK] — 对比基准名称（默认：“60/40 Balanced Index”）。基准投资组合指数标签
- [CAPITAL] — 初始资本显示（默认：“$1,000,000”）。起始模拟投资组合名义金额
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/algorithmic-portfolio-backtest-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/algorithmic-portfolio-backtest-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
