---
name: "退休蒙特卡洛财富规划器"
name_en: "Retirement Monte Carlo Wealth Planner"
colors:
  warm_parchment: "#F8F6F1"
  crisp_ivory_card: "#FFFFFF"
  spruce_charcoal: "#16211D"
  forest_spruce: "#1B5E4B"
  antique_gold: "#B8893A"
  terracotta_risk: "#C4513D"
typography:
  brand_wordmark_calm_editorial_section_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  navigation_sliders_event_cards_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  net_worth_figures_survival_age_axes_csv_tax_tables: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "真正的三断点响应式 PWA：1440x900 桌面端采用 220px 左侧导航栏（5 大功能区 + 3 套档案预设 + 导出 PDF/CSV）与宽敞主分栏工作台（顶部 4 枚 KPI 卡片、主视觉蒙特卡洛 P10–P90 扇形图 + 可直接拖拽的人生事件年龄轨，以及右侧核心假设与方案 A/B 抽屉）。390x844 移动端呈现清爽 52px 顶栏、醒目达成率 % + 紧凑蒙特卡洛图 + 快捷人生事件胶囊，底部固定 64px 原生标签栏（`概览`、`事件`、`资产`、`压力`、`债务`）。"
radius: "温润有机编辑卡片——KPI 与图表面板 10px、交互式里程碑胶囊 8px、状态标签 999px。"
---

# 退休蒙特卡洛财富规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调羊皮纸** `#F8F6F1` — 沉静柔和的主画布背景色
- **净白象牙卡** `#FFFFFF` — 抬升 KPI 卡片、图表面板与移动端卡片底色
- **云杉炭墨** `#16211D` — 主衬线标题、等宽财富数值与坐标轴标签
- **森林云杉绿** `#1B5E4B` — P50 中位财富曲线、激活导航栏与高达成率指示色
- **古董金** `#B8893A` — FIRE 目标里程碑标记、方案 B 对比线与 P75/P90 高亮区
- **赤陶风险红** `#C4513D` — P10 下行压力锥、暴跌冲击标记与资金缺口警示

## 字体排版
- **品牌字标与沉静编辑区块标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **导航、滑块、事件卡片与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **净资产数值、达成概率 %、年龄坐标轴与 CSV/税务表格** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：真正的三断点响应式 PWA：1440x900 桌面端采用 220px 左侧导航栏（5 大功能区 + 3 套档案预设 + 导出 PDF/CSV）与宽敞主分栏工作台（顶部 4 枚 KPI 卡片、主视觉蒙特卡洛 P10–P90 扇形图 + 可直接拖拽的人生事件年龄轨，以及右侧核心假设与方案 A/B 抽屉）。390x844 移动端呈现清爽 52px 顶栏、醒目达成率 % + 紧凑蒙特卡洛图 + 快捷人生事件胶囊，底部固定 64px 原生标签栏（`概览`、`事件`、`资产`、`压力`、`债务`）。
- 圆角：温润有机编辑卡片——KPI 与图表面板 10px、交互式里程碑胶囊 8px、状态标签 999px。

## 动效语言
- 当用户在 32–95 岁区间左右拖拽人生事件里程碑时，蒙特卡洛概率扇形锥以 60fps 实时平滑变形。
- 平滑纵向十字准星悬停擦洗，即时检视任意年龄节点的 P10 / P50 / P90 资产余额与年度安全提取额。
- 利落的标签切换与方案 A vs 方案 B 对比叠加淡入淡出。

## 视觉与图像风格
100% 高 DPI Canvas2D 蒙特卡洛概率锥、交互式可拖拽年龄轨时间线、堆叠税务账户环形/条形图与债务清偿曲线。

## 品牌语气
私人财富杂志般的沉静格调、透明清晰的数学推演、温润克制的安心感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/retirement-monte-carlo-wealth-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
