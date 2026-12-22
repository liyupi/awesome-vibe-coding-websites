---
name: "仓库货位优化履约数字孪生"
name_en: "Warehouse Slotting Fulfillment Twin"
colors:
  facility_alabaster: "#F3F5F8"
  console_white: "#FFFFFF"
  industrial_navy: "#0F1D2E"
  amr_signal_orange: "#EA580C"
  velocity_emerald: "#059669"
  grid_hairline: "#D8E0EA"
typography:
  brand_wordmark_facility_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_order_queue_ops_cards: { family: "Inter", weights: [400, 500, 600] }
  picks_hr_travel_meters_aisle_codes_fleet_soc_cost_per_order: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全幅 1440x900 运营仿真工作台：52px 顶部仿真指挥栏、250px 左侧布局画笔/车队与热力图控制栏、居中的宽阔仓库孪生画布（支持 2D / 等轴测切换，底部紧接 148px 吞吐量与优化前后 ROI KPI 仪表台），以及 290px 右侧实时订单波次、机器人检查器与 SKU ABC 分布边栏。390x844 移动端将清晰的 44vh 仿真画布置于 KPI、优化器与车队标签页上方。"
radius: "瑞士工业清晰度：地面瓦片 2px、KPI 卡片与控件 6px、仿真与热力图胶囊 999px。"
---

# 仓库货位优化履约数字孪生 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **仓区雪花白** `#F3F5F8` — 主工作台背景与仓库地面画布
- **控制台纯白** `#FFFFFF` — KPI 卡片、工具面板与遥测图表底色
- **工业海军蓝** `#0F1D2E` — 主标题、建筑承重墙与深色激活控件
- **AMR 信号橙** `#EA580C` — 自主拣选机器人、当前行驶路径与瓶颈告警
- **高频翡翠绿** `#059669` — A 类黄金拣选区、优化吞吐量增益与 SLA 达标状态
- **网格浅钢灰** `#D8E0EA` — 1px 建筑仓库网格线与面板细边框

## 字体排版
- **品牌字标与仓区标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控制面板、订单队列与运营卡片** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **每小时拣选量、行走米数、巷道编码、车队电量 SOC 与单笔成本** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全幅 1440x900 运营仿真工作台：52px 顶部仿真指挥栏、250px 左侧布局画笔/车队与热力图控制栏、居中的宽阔仓库孪生画布（支持 2D / 等轴测切换，底部紧接 148px 吞吐量与优化前后 ROI KPI 仪表台），以及 290px 右侧实时订单波次、机器人检查器与 SKU ABC 分布边栏。390x844 移动端将清晰的 44vh 仿真画布置于 KPI、优化器与车队标签页上方。
- 圆角：瑞士工业清晰度：地面瓦片 2px、KPI 卡片与控件 6px、仿真与热力图胶囊 999px。

## 动效语言
- 丝滑 60fps A* 机器人滑行配平滑转向朝向、渐隐路径足迹与取箱微闪提示。
- 随仿真波次推进、巷道流量累积而自然晕染的锐利热力图分布。
- 触发算法级 ABC 货位优化器时的瞬时 KPI 增量动效揭示。

## 视觉与图像风格
100% 锐利 Canvas2D/SVG 建筑级仓库数字孪生、2.5D 等轴测挤出货架、动态 AMR 车队与实时运营图表。

## 品牌语气
洁净的瑞士工业工程精度、通透明亮的日间运营可读性，拒绝浮夸科幻杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/warehouse-slotting-fulfillment-twin · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
