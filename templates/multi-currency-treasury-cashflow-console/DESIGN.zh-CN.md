---
name: "多币种资金管理现金流控制台"
name_en: "Multi-Currency Treasury Cashflow Console"
colors:
  warm_ivory_slate: "#F7F8F6"
  pure_paper_card: "#FFFFFF"
  deep_forest_slate: "#0F2E28"
  mint_inflow: "#059669"
  coral_outflow: "#E11D48"
  amber_fx_alert: "#D97706"
  accounting_hairline: "#E4E6E1"
typography:
  consolidated_liquidity_totals_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  account_labels_scenario_cards_invoice_descriptions: { family: "Inter", weights: [400, 500, 600, 700] }
  exact_tabular_currency_amounts_fx_rates_basis_points_week_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用利落的全宽 CFO 指挥控制台布局（顶栏 -> 4 项合并 KPI -> 13 周瀑布图 SVG + 汇率/情景压力台 -> 5 大多币种账户条 -> 交互式应付/应收账龄台账）；390x844 移动端转为整洁堆叠的响应式仪表盘。"
radius: "精致的机构级 8px 卡片、6px 情景切换按钮与利落 1px 细线边框。"
---

# 多币种资金管理现金流控制台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖象牙岩白** `#F7F8F6` — 明亮日光感机构级工作区主底色
- **纯白纸张卡片** `#FFFFFF` — 利落的悬浮余额、瀑布图与发票台账卡片
- **深林岩绿** `#0F2E28` — 核心受托权威锚色、激活情景胶囊与主行动按钮
- **薄荷流入绿** `#059669` — 周度现金流入、国债收益徽章与已结应收账款行
- **珊瑚流出红** `#E11D48` — 周度现金流出、薪资支出峰值与逾期应付告警
- **琥珀汇兑预警** `#D97706` — 未对冲汇率敞口提醒与汇兑敏感度读数
- **财务细线灰** `#E4E6E1` — 利落的 1px 瑞士财务表格分隔线

## 字体排版
- **合并流动性总额与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **账户标签、情景卡片与发票说明** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **精确等宽货币金额、汇率、基点与周次编号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用利落的全宽 CFO 指挥控制台布局（顶栏 -> 4 项合并 KPI -> 13 周瀑布图 SVG + 汇率/情景压力台 -> 5 大多币种账户条 -> 交互式应付/应收账龄台账）；390x844 移动端转为整洁堆叠的响应式仪表盘。
- 圆角：精致的机构级 8px 卡片、6px 情景切换按钮与利落 1px 细线边框。

## 动效语言
- 切换 CFO 压力测试情景或拖动汇率冲击滑块时，SVG 柱体高度与现金跑道折线以 220ms 平滑过渡（在 prefers-reduced-motion 下瞬时响应）
- 点击任意应收/应付发票的「模拟结算」按钮时，即时重算全盘现金余额

## 视觉与图像风格
纯粹的机构级金融数据可视化：交互式 13 周流入/流出/期末余额 SVG 瀑布图、币种配置堆叠条以及等宽账龄状态指示器。

## 品牌语气
瑞士企业财务级精密感——沉静象牙白底面、深林绿受托权威感与刀锋般齐整的等宽财务对账栏。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/multi-currency-treasury-cashflow-console · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
