---
name: "电动汽车充电路线伴侣 App"
name_en: "EV Charging Route Companion App"
colors:
  cockpit_slate_asphalt: "#0C1116"
  instrument_panel_charcoal: "#141B23"
  charge_pulse_emerald: "#10B981"
  ultra_fast_350kw_cyan: "#38BDF8"
  low_range_amber: "#F59E0B"
  grid_hairline: "#222D3A"
typography:
  app_title_station_names_and_oversized_soc_range_km_figures: { family: "Space Grotesk", weights: [500, 600, 700] }
  amenity_notes_route_steps_and_vehicle_settings: { family: "Inter", weights: [400, 500, 600] }
  kw_power_rates_wh_km_efficiency_kwh_tariffs_and_stall_counts: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "严禁假手机边框——全视口响应式 PWA：1440x900 桌面端采用 236px 左侧栏 + 高速走廊地图与抽屉分栏；390x844 移动端采用利落全屏视图 + 64px 固定底部 4 标签栏（触控热区 >=44px）。"
radius: "利落的 12px-16px 汽车座舱卡片，配细腻 1px 描边。"
---

# 电动汽车充电路线伴侣 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **座舱石板沥青黑** `#0C1116` — 车规级深色主画布
- **仪表盘炭灰** `#141B23` — 充电站详情抽屉、地图容器与导航栏
- **充能脉冲翡翠绿** `#10B981` — 空闲桩位、运行中 SoC 电量环与「开始充电」主按钮
- **350kW 超充极速青** `#38BDF8` — 350kW 走廊站点标点与 kW 功率曲线
- **低续航琥珀橙** `#F59E0B` — 繁忙站点提示与冬季低温续航预警标识
- **网格细线** `#222D3A` — 1px 座舱边框与高速地图网格线

## 字体排版
- **应用标题、站点名称与超大号 SoC % / 续航里程 km 数值** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **配套设施说明、路线步骤与车辆设置** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **kW 功率、Wh/km 能耗、单度电价与桩位数量** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：严禁假手机边框——全视口响应式 PWA：1440x900 桌面端采用 236px 左侧栏 + 高速走廊地图与抽屉分栏；390x844 移动端采用利落全屏视图 + 64px 固定底部 4 标签栏（触控热区 >=44px）。
- 圆角：利落的 12px-16px 汽车座舱卡片，配细腻 1px 描边。

## 动效语言
- 充电模拟运行时的平滑 SoC 环形动画、清晰的站点标点选中高亮，遵循 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的风格化 SVG 高速走廊充电地图、环形 SoC 充电仪表、kW 功率衰减曲线与电池包遥测示意图。

## 品牌语气
车规级利落、静谧、可靠、高信息清晰度——现代纯电数字仪表盘般的从容质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ev-charging-route-companion-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
