---
name: "房地产投资推介演示文稿"
name_en: "Real Estate Investment Offering Deck"
colors:
  limestone_charcoal: "#16181A"
  warm_travertine: "#F4F1EA"
  alabaster_card: "#FCFBF8"
  burnished_bronze: "#B07D4F"
  institutional_emerald: "#1E6B52"
  graphite_muted: "#555B61"
  stone_rule: "#DCD6CA"
typography:
  editorial_slide_headlines_cover_title: { family: "Cormorant Garamond", weights: [500, 600] }
  body_copy_bullet_points_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  financial_metrics_cap_rates_irr_slide_counters: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "桌面端呈现严格 16:9 居中建筑感演示舞台（在 1440×900 下 100% 完整适配，外围配深曜石哑光衬边 + 底部紧凑 44px HUD 控制栏）；移动端（390×844）优雅自适应为通宽可滑动卡片组，零文字裁切、零横向溢出。"
radius: "利落建筑锐度（幻灯片、图表与摄影画框采用 2px–6px；胶囊圆角严格限定于情景切换开关与 HUD 控件）。"
---

# 房地产投资推介演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石灰岩炭黑** `#16181A` — 深色专著风幻灯片（封面、画廊、尾页）及演示控制栏 HUD
- **暖洞石米白** `#F4F1EA` — 财务表格与图表页面的浅色主画布
- **雪花石卡片** `#FCFBF8` — 暖洞石画布上的高阶 KPI 与计算器面板
- **古铜拉丝金** `#B07D4F` — 建筑分割线、页码索引、激活标签与资本结构强调色
- **机构翡翠绿** `#1E6B52` — 正向 IRR 增量、乐观情景柱条与达成指示器
- **柔和石墨灰** `#555B61` — 暖洞石画布上的次级图注与坐标轴标签（WCAG AA ≥ 4.5:1）
- **岩纹细线** `#DCD6CA` — 利落的 1px 财务表格与建筑网格分割线

## 字体排版
- **社论感幻灯片大标题与封面主标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **正文、要点说明与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **财务指标、资本化率、IRR 与页码计数器** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：桌面端呈现严格 16:9 居中建筑感演示舞台（在 1440×900 下 100% 完整适配，外围配深曜石哑光衬边 + 底部紧凑 44px HUD 控制栏）；移动端（390×844）优雅自适应为通宽可滑动卡片组，零文字裁切、零横向溢出。
- 圆角：利落建筑锐度（幻灯片、图表与摄影画框采用 2px–6px；胶囊圆角严格限定于情景切换开关与 HUD 控件）。

## 动效语言
- 12 页幻灯片之间采用干脆利落的水平叠化滑移过渡（280ms cubic-bezier(0.22, 1, 0.36, 1)）。
- 第 08 页 IRR 敏感性计算器中，随着投资人拖动资本化率、出租率与租金增速滑块，SVG 柱状图实时平滑过渡更新。
- 全部动效严格遵循 prefers-reduced-motion。

## 视觉与图像风格
同一场暮色/黄金时刻拍摄的六张统一质感中画幅建筑摄影（暮色建筑外立面封面、景观中庭庭院、挑高顶层公寓室内、石材首层商业拱廊、屋顶花园露台亭、洞石入户大堂），每张分别独占专属幻灯片呈现，绝不重复拼贴。

## 品牌语气
机构级、建筑感、克制沉稳、具私募推介书的精准笃定感（所有财务指标均明确标注为示例测算）。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/real-estate-investment-offering-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
