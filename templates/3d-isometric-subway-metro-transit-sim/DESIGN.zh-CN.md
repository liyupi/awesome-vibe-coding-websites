---
name: "3D 等距地铁公交模拟器"
name_en: "3D Isometric Subway Metro Transit Sim"
colors:
  control_charcoal: "#0E1118"
  dispatch_slate: "#171C28"
  line_1_vermilion: "#EF4444"
  line_2_cobalt: "#2563EB"
  line_3_emerald: "#10B981"
  line_4_amber: "#F59E0B"
typography:
  swiss_transit_line_numerals_city_titles_and_studio_mark: { family: "Space Grotesk", weights: [500, 600, 700] }
  line_routing_controls_station_labels_and_export_options: { family: "Inter", weights: [400, 500, 600, 700] }
  ridership_pax_hr_headway_sec_train_count_wait_time_and_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏满幅 1440x900 等距城市沙盘：顶部 48px 城市/时段光照/高峰激增/导出控制栏，居中占据主视觉的 Three.js 3D 等距城市视口，右侧 316px 实时运营遥测与 1:1 瑞士拓扑微缩图面板，底部 100px 4 线发车与布线控制甲板（`L1–L4` 彩色徽标、`+ 列车`、`编辑线路`、`快车`、`跟随列车`、`20s 巡航`）。390x844 移动端将等距城市置于上方，下方切换线路/遥测/线网图标签页。"
radius: "瑞士轨道导视清晰度：调度按钮 4px，遥测卡片 8px，线路圆标徽章 999px。"
---

# 3D 等距地铁公交模拟器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **调度炭黑** `#0E1118` — 轨道调度总控台主外框
- **调度板岩蓝** `#171C28` — 线路控制甲板、拓扑微缩图与遥测面板
- **1 号线朱砂红** `#EF4444` — 快车红线与早晚高峰预警
- **2 号线钴蓝** `#2563EB` — 跨河蓝线与线路编辑激活态
- **3 号线祖母绿** `#10B981` — 公园环绿线与准点率 KPI 高亮
- **4 号线琥珀金** `#F59E0B` — 港口环金线与导出主按钮 CTA

## 字体排版
- **瑞士轨道线路编号、城市名称与工作室标识** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **线路规划控件、车站标签与导出选项** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **客流 pax/hr、发车间隔秒数、列车数量、候车时间与时间码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全屏满幅 1440x900 等距城市沙盘：顶部 48px 城市/时段光照/高峰激增/导出控制栏，居中占据主视觉的 Three.js 3D 等距城市视口，右侧 316px 实时运营遥测与 1:1 瑞士拓扑微缩图面板，底部 100px 4 线发车与布线控制甲板（`L1–L4` 彩色徽标、`+ 列车`、`编辑线路`、`快车`、`跟随列车`、`20s 巡航`）。390x844 移动端将等距城市置于上方，下方切换线路/遥测/线网图标签页。
- 圆角：瑞士轨道导视清晰度：调度按钮 4px，遥测卡片 8px，线路圆标徽章 999px。

## 动效语言
- 三节铰接列车平稳加速出站，在跨河大桥弯道轻盈倾转，到站后停靠完成乘客上下车。
- 高峰激增期间站台独立通勤小点迅速汇集，拥堵车站亮起脉冲警示光环。
- 在等距全景、列车跟拍与 20 秒空中巡航机位之间丝滑切换。

## 视觉与图像风格
100% 实时 Three.js 3D 等距城市、彩色编码高架地铁高架桥、发光铰接列车以及实时瑞士拓扑 SVG 地铁线网图。

## 品牌语气
瑞士轨道导视设计与触感建筑微缩沙盘交融：一目了然的线路色码、川流不息的微缩都市生机、毫不费力的爽快操控。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-isometric-subway-metro-transit-sim · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
