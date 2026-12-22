---
name: "圣诞老人全球飞行雷达指挥中心"
name_en: "Santa Global Flight Radar Command"
colors:
  orbital_void: "#040A12"
  tactical_slate: "#0B1826"
  radar_emerald: "#34F5A4"
  rudolph_beacon: "#F43F5E"
  priority_gold: "#FBBF24"
  atmosphere_cyan: "#60A5FA"
  instrument_white: "#EDF6FF"
typography:
  mission_command_header_city_waypoint_banners_certificate_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  drawer_controls_manifest_cards_priority_stop_editor: { family: "Inter", weights: [400, 500, 600] }
  live_gifts_counter_mach_speed_lat_lng_coordinates_radar_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 1440x900 航天追踪中心：利落 50px 顶部指挥栏（`[COMMAND_NAME]`、4 个机位视角、速度 `1x/3x/6x`、`定制我的城市`、`证书与影片`）、占据核心的交互式 3D 夜地球视口，以及不遮挡地球中心的纤细半透明右侧遥测条（迷你 CRT 雷达屏、实时已派送礼物计数、雪橇马赫/高度、下一航点与优先停靠卡）。390x844 移动端将 3D 地球清晰置于紧凑实时遥测与优先停靠按钮之上。"
radius: "航天仪器风格：6px 切角感描边面板、10px 玻璃卡片、999px 应答器状态胶囊。"
---

# 圣诞老人全球飞行雷达指挥中心 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **轨道深空** `#040A12` — 烘托 3D 地球的深邃太空背景
- **战术岩蓝** `#0B1826` — 任务遥测卡片、雷达边框与清单抽屉
- **雷达翡翠绿** `#34F5A4` — CRT 雷达扫描光束、激活航线弧与 ONLINE 在线遥测
- **鲁道夫信标红** `#F43F5E` — 超音速雪橇前鼻应答器与实时拦截指示
- **优先停靠金** `#FBBF24` — 收礼人专属城市信标、城市灯火与证书印章
- **大气青蓝** `#60A5FA` — 地球菲涅尔大气边缘光环与极地极光辉光
- **仪表雪白** `#EDF6FF` — 锐利清晰的战术显示屏读数与城市标签

## 字体排版
- **任务指挥顶栏、城市航点横幅与证书标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **抽屉控件、清单卡片与优先停靠编辑器** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时派送计数、马赫速度、经纬度坐标与雷达读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全视口 1440x900 航天追踪中心：利落 50px 顶部指挥栏（`[COMMAND_NAME]`、4 个机位视角、速度 `1x/3x/6x`、`定制我的城市`、`证书与影片`）、占据核心的交互式 3D 夜地球视口，以及不遮挡地球中心的纤细半透明右侧遥测条（迷你 CRT 雷达屏、实时已派送礼物计数、雪橇马赫/高度、下一航点与优先停靠卡）。390x844 移动端将 3D 地球清晰置于紧凑实时遥测与优先停靠按钮之上。
- 圆角：航天仪器风格：6px 切角感描边面板、10px 玻璃卡片、999px 应答器状态胶囊。

## 动效语言
- 持续 60fps 3D 轨道雪橇沿发光大圆航线疾驰，拖曳璀璨星光尾迹。
- 富有节奏的 CRT 雷达扫描光束与掠过城市时扩散的金色脉冲环。
- 锁定收礼人专属优先城市信标时的丝滑自动镜头转向。

## 视觉与图像风格
100% 程序化 Three.js 夜地球配定制 GLSL 大气与极光、精雕雪橇航线弧、Canvas2D CRT 雷达扫描与官方飞行证书视觉。

## 品牌语气
利落精准的航天测控质感融入温暖圣诞魔力：荧光绿雷达扫掠、金色城市灯火、绯红鲁道夫应答信标与纯粹童心奇观。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/santa-global-flight-radar-command · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
