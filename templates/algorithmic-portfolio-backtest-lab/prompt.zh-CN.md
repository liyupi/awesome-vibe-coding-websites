> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 算法投资组合回测实验室

请严格按照下方说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一座锐利清爽的浅色瑞士机构风算法投资组合回测实验室（默认策略「[STRATEGY_NAME]」对比「[BENCHMARK]」，初始资金「[CAPITAL]」）。以档案级纸张精度设计（干净的雪花石白底色、碳墨排版、用于正超额收益的深森林翠绿、用于回撤的克制朱砂绯红、1px 细线表格——零暗黑霓虹噪点），在纯前端 TypeScript 中运行真实的确定性量化模拟，跨越 6 类多资产序列与 1,260 个交易时段（标注为 5 个合成市场周期 Cycle I–V / 交易时段 S001–S1260，零日历日期）。用户可一键切换 5 套系统化策略或实时调校参数（回看窗口、调仓频率、目标波动率 %、最大回撤止损、滑点 bps、佣金 bps、初始资金、资产权重），即时观察六大模块联动更新：（1）高 DPI Canvas 同步净值曲线与基准叠加图，带交互式十字准星悬浮读数；（2）水下回撤图（Underwater Drawdown）；（3）周期 × 分期收益热力矩阵；（4）实时 500 路径自助抽样蒙特卡洛压力扇形图（P5/P25/P50/P75/P95）与宏观状态冲击场景（利率冲击、滞胀、流动性危机）；（5）机构级 KPI 指标条（年化复合收益率 CAGR、夏普比率、索提诺比率、最大回撤、卡玛比率、年化波动率、胜率、95% 日 VaR）；（6）可搜索/可排序的交易执行明细表（Trade Blotter）——并支持真正离线的 CSV 交易流水下载、JSON 策略配置导出以及清爽的 `@media print` 单页机构投研简报 PDF。

- 受众：量化策略开发者、金融科技初创团队、投资组合经理、系统化交易员以及金融工程教学者。
- 目标：展现高密度金融工程工作台亦能如瑞士私人银行投研专刊般沉静、易读、权威，同时在客户端执行货真价实的量化运算。
- 语调：瑞士机构级严谨、数值分毫必较、沉静高对比度的编辑排版风格。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 实现带固定随机种子的确定性多资产收益生成器（src/engine/marketData.ts），在 6 类资产上生成 1,260 个带相关性、波动率聚集与市场机制切换特征的日度交易时段（仅标注 Cycle I–V 与 Session S001–S1260——严格杜绝日历日期）。
  - 实现纯 TypeScript 回测与风控引擎（src/engine/backtest.ts），精确计算每日净值 NAV、基准净值、含精确 bps 佣金与滑点损耗的调仓交易、水下回撤序列、滚动 63 交易日夏普比率、资产配置演变历史、CAGR、夏普比率、索提诺比率、卡玛比率、最大回撤、95% VaR、盈亏比，以及 500 路径分块自助抽样（Block-Bootstrap）蒙特卡洛前瞻推演引擎。
  - 构建高 DPI Canvas2D 金融图表（净值曲线 + 基准对比 + 十字准星擦洗、水下回撤图、蒙特卡洛概率扇形图、资产权重堆叠面积图），辅以交互式周期 × 分期收益热力图与可排序/可筛选的交易执行明细表。
  - 内置真正的离线导出：交易流水 `.csv` 下载、策略配置 `.json` 导出/导入、清爽的 `@media print` 机构级投研简报 PDF 排版，以及用于保存自定义策略预设的 localStorage 持久化。
  - 在 src/content.ts 中集中管理 [BRAND]、[STRATEGY_NAME]、[BENCHMARK]、[CAPITAL]、策略预设与指标术语表。遵循 prefers-reduced-motion 规范，确保在 1440x900 与 390x844 下零控制台报错、零水平溢出。

## 变量
- [BRAND] — 投研平台名称（默认：「子午线量化」）。虚构的量化投研平台名
- [STRATEGY_NAME] — 默认策略标题（默认：「双动量阿尔法策略」）。初始激活的系统化策略
- [BENCHMARK] — 对比基准名称（默认：「60/40 均衡基准指数」）。基准组合指数标签
- [CAPITAL] — 初始资金展示（默认：「¥1,000,000」）。起始模拟组合名义本金
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接并指向 https://vibefather.ai/t/algorithmic-portfolio-backtest-lab（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写每一处标题、段落、标签与图示说明；布局、色彩、排版与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/algorithmic-portfolio-backtest-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
