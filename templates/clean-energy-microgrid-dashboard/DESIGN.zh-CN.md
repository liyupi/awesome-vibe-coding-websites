---
name: "清洁能源微电网仪表盘"
name_en: "Clean Energy Microgrid Dashboard"
colors:
  control_obsidian: "#090E14"
  telemetry_steel: "#121923"
  scada_hairline: "#233044"
  solar_amber: "#F59E0B"
  storage_emerald: "#10B981"
  grid_cobalt: "#38BDF8"
  island_coral: "#F43F5E"
  instrument_chalk: "#F1F5F9"
typography:
  site_header_module_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_labels_alerts_descriptions: { family: "Inter", weights: [400, 500, 600] }
  kw_power_readings_hz_frequency_soc_timestamps: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端呈现高清晰度 SCADA 调度驾驶舱：顶部状态与情景指挥栏 + 4 格 KPI 遥测带 + 8/4 分栏（左侧实时交互式 SVG 能量流拓扑，右侧分支断路器与仿真调节机架）+ 下方 24 小时曲线与储能逆变器矩阵；390x844 移动端切换为利落的纵向遥测堆叠。"
radius: "精密工业 6px 仪表模块、4px 断路器跷板开关，以及锐利发光 LED 胶囊状态灯。"
---

# 清洁能源微电网仪表盘 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **主控黑曜石** `#090E14` — SCADA 主控室主背景画布
- **遥测精钢灰** `#121923` — 抬升的仪表卡片、拓扑外壳与断路器机架
- **SCADA 发丝蓝灰** `#233044` — 1px 仪表边框与坐标刻度线
- **光伏琥珀黄** `#F59E0B` — 光伏发电通路、实时 kW 辐照曲线与光伏 KPI
- **储能翡翠绿** `#10B981` — 磷酸铁锂电池 SoC 仪表、充放电线路与净节费增幅
- **电网钴蓝** `#38BDF8` — 市电联络线潮流、频率稳定徽章（60.00 Hz）与电动车充电负荷线
- **孤岛珊瑚红** `#F43F5E` — 电网断电孤岛告警横幅、跳闸断路器指示与峰值负荷警报
- **仪表粉笔白** `#F1F5F9` — 高对比度主等宽数字读数

## 字体排版
- **站点顶栏与模块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控件标签、告警信息与说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **kW 功率读数、Hz 频率、SoC % 与时间戳** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端呈现高清晰度 SCADA 调度驾驶舱：顶部状态与情景指挥栏 + 4 格 KPI 遥测带 + 8/4 分栏（左侧实时交互式 SVG 能量流拓扑，右侧分支断路器与仿真调节机架）+ 下方 24 小时曲线与储能逆变器矩阵；390x844 移动端切换为利落的纵向遥测堆叠。
- 圆角：精密工业 6px 仪表模块、4px 断路器跷板开关，以及锐利发光 LED 胶囊状态灯。

## 动效语言
- 沿输电线路游走的 SVG stroke-dashoffset 能量流脉冲，其速率与方向随实时 kW 功率动态自适应（在 prefers-reduced-motion 下呈现静态方向箭头）
- 切换运行情景或拉闸切除分支断路器时，所有 kW 功率平衡、电池续航小时数与电网购售电状态瞬时重算刷新

## 视觉与图像风格
100% 定制 SCADA 精密矢量图形：交互式 5 节点动态能量流母线拓扑、24 小时多图层 SVG 发电/负荷面积图，以及 8 机柜磷酸铁锂电池热/电压健康矩阵。

## 品牌语气
主控室级精密感——高对比度深色黑曜石仪表、利落等宽字体 kW/MWh 遥测读数、明确无误的色彩语义。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/clean-energy-microgrid-dashboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
