---
name: "算法投资组合回测实验室"
name_en: "Algorithmic Portfolio Backtest Lab"
colors:
  swiss_paper_white: "#FAFAF8"
  alabaster_surface: "#F2F1EC"
  carbon_ink: "#141619"
  alpha_forest: "#0E7A56"
  drawdown_crimson: "#C23B3B"
  benchmark_slate: "#64748B"
typography:
  platform_title_section_headers_strategy_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_kpi_numerals_returns_bps_fees_trade_blotter_axes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 利落瑞士机构栅格：54px 顶栏（品牌、5 个策略预设胶囊、对比基准开关、导出 CSV / 打印简报）、左侧 300px 可视化策略规则与交易摩擦参数栏，右侧主分析工作区在首屏呈现 6 项机构 KPI 遥测条与主视觉同步净值曲线 + 水下回撤 Canvas，下方衔接分页式深度研究工作台（收益矩阵与归因 / 500 路径蒙特卡洛压力实验室 / 资产配置 / 交易流水）。390x844 移动端优先展示清爽 KPI 条与净值曲线，并将策略规则与深度分析收拢于利落横向标签页内。"
radius: "瑞士编辑级锐利感——数据卡片与输入框 4px、按钮 6px，全域贯穿 1px 细线边框。"
---

# 算法投资组合回测实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士档案纸白** `#FAFAF8` — 机构级投研画布主背景色
- **雪花石浅灰** `#F2F1EC` — 策略规则侧边栏、KPI 卡片与表头底色
- **碳墨黑** `#141619` — 主表格等宽数字、标题与清晰坐标轴文字
- **阿尔法森林绿** `#0E7A56` — 策略净值曲线、正收益与激活运行强调色
- **回撤朱砂红** `#C23B3B` — 水下回撤填充、负收益热力格与风控告警
- **基准石板灰** `#64748B` — 虚线基准曲线、网格线与次级坐标标签

## 字体排版
- **平台标题、区块标题与策略说明** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽 KPI 数值、收益率、bps 费率、交易流水与坐标轴** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 利落瑞士机构栅格：54px 顶栏（品牌、5 个策略预设胶囊、对比基准开关、导出 CSV / 打印简报）、左侧 300px 可视化策略规则与交易摩擦参数栏，右侧主分析工作区在首屏呈现 6 项机构 KPI 遥测条与主视觉同步净值曲线 + 水下回撤 Canvas，下方衔接分页式深度研究工作台（收益矩阵与归因 / 500 路径蒙特卡洛压力实验室 / 资产配置 / 交易流水）。390x844 移动端优先展示清爽 KPI 条与净值曲线，并将策略规则与深度分析收拢于利落横向标签页内。
- 圆角：瑞士编辑级锐利感——数据卡片与输入框 4px、按钮 6px，全域贯穿 1px 细线边框。

## 动效语言
- 滑块或策略预设变更时实现瞬时（<20ms）曲线重绘与 KPI 数值更新。
- 净值曲线与水下回撤 Canvas 双图联动，支持丝滑 60fps 交互式十字准星擦洗读数。
- 干脆利落的蒙特卡洛 500 路径压力重算动画（在 prefers-reduced-motion 下瞬时完成）。

## 视觉与图像风格
100% 高 DPI Canvas2D 金融图表、蒙特卡洛概率扇形图、资产配置面积图以及色彩分级收益热力矩阵表。

## 品牌语气
瑞士机构级严谨、数值分毫必较、沉静高对比度的编辑排版风格。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/algorithmic-portfolio-backtest-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
