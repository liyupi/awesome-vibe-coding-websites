---
name: "新能源超充站查找小程序"
name_en: "EV Charging Station Finder Mini-App"
rounded: "full"
colors:
  obsidian_void: "#070A0F"
  graphite_panel: "#0E131C"
  slate_chamber: "#151D2A"
  carbon_hairline: "#222E42"
  ice_white: "#F1F5FB"
  steel_mist: "#8D9DB5"
  volt_cyan: "#00D8FF"
  kinetic_lime: "#52F296"
  peak_amber: "#FFB020"
  fault_coral: "#FF5A6E"
typography:
  display_headings_station_names_hero_telemetry_headers_and_route_corridor_titles: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  body_ui_controls_stall_status_descriptions_filter_pills_and_receipt_line_items: { family: "Inter", weights: [400, 500, 600, 700] }
  soc_percentages_kw_power_voltage_amperage_temperatures_tariff_rates_timers_and_bay_ids_tabular_nums: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "锐利 4px/8px 精密仪表网格：移动端视口边距 16px，卡片内边距 16px–20px，桌面双栏间距 24px，所有交互热区不小于 44px×44px，1px 边框搭配顶部微弱高光边。"
radius: "现代车机 HUD 几何圆角：主地图容器与 SOC 仪表模块 20px，站点详情卡与路线卡 16px，枪位瓷砖与按钮 12px，功率标签、电价徽章与激活导航胶囊 9999px。"
---

# 新能源超充站查找小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石深空** `#070A0F` — 全视口深色座舱底层画布背景
- **石墨仪表** `#0E131C` — 抬升的站点详情卡、左侧导航栏、矢量地图画框及遥测功能面板
- **板岩内槽** `#151D2A` — 内凹枪位卡片、筛选胶囊槽、电价柱状图底色与交互滑块轨道
- **碳纤细线** `#222E42` — 精密 1px 结构边框、地图经纬网格线与仪表分割线
- **冰感纯白** `#F1F5FB` — 核心遥测数字、站点标题、大标题与激活导航文字（WCAG AAA 高对比度）
- **精钢冷灰** `#8D9DB5` — 次级站点元信息、距离标签、坐标轴刻度与辅助说明（WCAG AA 对比度）
- **电光青** `#00D8FF` — 标志性强强调色 #1：350kW 超充标点、实时 kW 曲线描边、锁位光环与主充电操作按钮
- **动能青柠** `#52F296` — 标志性强强调色 #2：空闲枪位指示、实时径向 SOC 电量弧填充、谷电省钱徽章与安全抵达续航余量
- **峰电琥珀** `#FFB020` — 高峰时段电价柱、繁忙站点占用提示与低电量走廊预警
- **警示珊瑚** `#FF5A6E` — 占用/维护中枪位状态点与结束充电主停止按钮

## 字体排版
- **展示标题、站点名称、主遥测标题与走廊路线标题** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **正文界面控件、枪位状态说明、筛选胶囊与账单明细** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **SOC 百分比、kW 功率、电压、电流、电芯温度、电价、计时与枪位号（等宽数字）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：锐利 4px/8px 精密仪表网格：移动端视口边距 16px，卡片内边距 16px–20px，桌面双栏间距 24px，所有交互热区不小于 44px×44px，1px 边框搭配顶部微弱高光边。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化绘制的内联 SVG 与 HTML5 Canvas 图形（深色矢量城市充电地图、双环径向 SOC 电量弧仪表、实时 kW 充电功率衰减曲线、走廊海拔与电量轨迹带及极简纯电车型线框），配合 Lucide 图标，零外部图片与地图瓦片。

## 形状与圆角
- 圆角规范：现代车机 HUD 几何圆角：主地图容器与 SOC 仪表模块 20px，站点详情卡与路线卡 16px，枪位瓷砖与按钮 12px，功率标签、电价徽章与激活导航胶囊 9999px。（规范档位：`full`）

## 动效语言
- 充电激活时，径向 SVG SOC 电量弧通过 stroke-dashoffset 平滑过渡（300ms cubic-bezier(0.22, 1, 0.36, 1)）并带柔和能量流光脉冲。
- 实时 kW 功率曲线当前工作点附同心脉冲光环，指针悬停或触摸划动时顺滑追踪任意 SOC 功率读数。
- 地图标点选中时展开电光青遥测环，切换车型电量时平滑缩放续航半径光环并高亮目标枢纽。
- 枪位预约块、功率筛选胶囊与座舱开关采用 scale(0.975) 触感按压阻尼（160ms ease-out）。
- 所有动效严格遵循 @media (prefers-reduced-motion: reduce)，关闭脉冲与流光动画同时保留即时数据刷新。

## 品牌语气
沉稳、超高可读性、精密车规级仪表美学——克制的曜石深空玻璃表面叠加冷冽电光青与动能青柠遥测数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ev-charging-station-finder-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
