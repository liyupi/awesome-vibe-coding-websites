---
name: "商用 eVTOL 空中出租车融资路演"
name_en: "Commercial eVTOL Air Taxi Pitch Deck"
colors:
  aviation_titanium_white: "#F4F6F9"
  carbon_airframe_charcoal: "#0D131F"
  aerospace_cobalt: "#1D4ED8"
  runway_signal_orange: "#EA580C"
  altimeter_slate: "#475569"
  airframe_blueprint_rule: "#D8E0EB"
typography:
  aerospace_display_headlines_callout_figures: { family: "Space Grotesk", weights: [500, 600, 700] }
  briefing_body_copy_fleet_tables: { family: "Inter", weights: [400, 500, 600, 700] }
  knots_dba_kwh_kg_seat_mile_costs_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中 16:9 航空舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现不裁切；在 390x844 移动端呈现清晰响应式舞台与滑动翻页控制。"
radius: "利落工程风格：仪表卡片 6px、遥测标签 4px，配蓝图细线网格。"
---

# 商用 eVTOL 空中出租车融资路演 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **航空钛白** `#F4F6F9` — 日间飞行手册风 16:9 幻灯片主底色
- **碳纤机身黑** `#0D131F` — 封面/尾页驾驶舱锚点与锐利展示标题
- **航天钴蓝** `#1D4ED8` — 主航廊矢量航线、激活态切换与遥测进度条
- **跑道信号橙** `#EA580C` — 高可视度航空警示强调、进度轨道与耗时节省徽章
- **高度计岩灰** `#475569` — 次级工程规格与坐标轴说明
- **机体蓝图线** `#D8E0EB` — 利落的 1px 工程图纸细边框

## 字体排版
- **航空展示大标题与重点数据** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **简报正文与机队表格** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **节速、dBA、kWh/kg、座英里成本与页码计数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中 16:9 航空舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现不裁切；在 390x844 移动端呈现清晰响应式舞台与滑动翻页控制。
- 圆角：利落工程风格：仪表卡片 6px、遥测标签 4px，配蓝图细线网格。

## 动效语言
- 利落的 220ms ease-out 幻灯片切换过渡（prefers-reduced-motion 下瞬时切换）
- 在第 3 页切换都市垂直起降场航线时，航廊路径触发发光轨迹动画

## 视觉与图像风格
纯代码绘制的高精度自定义内联 SVG：正交视图 eVTOL 俯视/侧视蓝图线框、交互式都市垂直起降场航廊地图、同心圆声学 dBA 等值轮廓图，以及单位经济模型柱状图。

## 品牌语气
瑞士飞行运行手册与商用航空简报的结合——利落精准、遥测信息丰富、零浮夸噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/commercial-evtol-air-taxi-pitch-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
