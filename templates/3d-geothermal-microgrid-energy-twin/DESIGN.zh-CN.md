---
name: "3D 地热微电网数字孪生平台"
name_en: "3D Geothermal Microgrid Energy Twin"
rounded: "full"
colors:
  volcanic_obsidian: "#060B12"
  graphite_console: "#0D1623"
  grid_cyan: "#22E3C9"
  geothermal_magma: "#FF6B2B"
  volt_emerald: "#34D399"
  solar_gold: "#F5B942"
  ice_mist: "#EAF2F8"
  steel_telemetry: "#8AA1B4"
typography:
  platform_title_district_header_zone_inspection_headings_and_modal_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  command_controls_slider_labels_scenario_buttons_and_operational_descriptions: { family: "Inter", weights: [400, 500, 600] }
  megawatt_dispatch_metrics_frequency_readouts_battery_soc_carbon_offset_and_event_logs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "满屏 100vw × 100dvh 三维指挥视口，桌面端悬浮暗色玻璃浮层内缩 16px（移动端 10px），右侧 360px 宽指挥舱保留超过 70% 无遮挡海岸微电网沙盘，卡片采用 12px/14px 紧凑工程节奏，移动端触控目标不小于 44px。"
radius: "精密工业圆角：悬浮指挥面板 14px，控制卡片与按钮 10px，分区机位胶囊与并网状态徽标 999px。"
---

# 3D 地热微电网数字孪生平台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **火山曜石黑** `#060B12` — 夜间指挥画布主大气背景、深邃底色与弹窗底层
- **石墨控制台** `#0D1623` — 半透明指挥舱、悬浮遥测胶囊与图表容器背景
- **电网青** `#22E3C9` — 主清洁电力传输弧线、风电遥测、当前机位指示与频率锁定健康态
- **地热熔岩橙** `#FF6B2B` — 地热井口辉光、基荷调度序列、热能管网与断网孤岛告警强调色
- **储能翡翠绿** `#34D399` — 电池集群充电态、孤岛储能稳压进度条与碳减排读数
- **光伏暖金** `#F5B942` — 单轴逐日光伏发电通道、正午辐照高亮与阵列状态
- **冰雾白** `#EAF2F8` — 暗色控制台界面的高对比主文字、实时数字与图标（WCAG AAA）
- **钢蓝遥测灰** `#8AA1B4` — 工程单位副标题、坐标轴刻度、量程标注与发丝级边框

## 字体排版
- **平台标题、园区顶栏、分区检视标题与弹窗主标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **指挥控件、滑块标签、场景预设按钮与运维说明文字** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **兆瓦调度指标、电网频率、电池荷电状态、碳减排与运行日志** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：满屏 100vw × 100dvh 三维指挥视口，桌面端悬浮暗色玻璃浮层内缩 16px（移动端 10px），右侧 360px 宽指挥舱保留超过 70% 无遮挡海岸微电网沙盘，卡片采用 12px/14px 紧凑工程节奏，移动端触控目标不小于 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 海岸能源基础设施、带地形等高线着色的玄武岩半岛、动态暗色港湾水面着色器、多层次雾化峡湾远景山脊、离屏 CanvasTexture 建筑立面与光伏电池网格、加法发光电力流粒子、内联 SVG 24 小时调度曲线与品牌六边形脉冲徽标，搭配 Lucide 图标。零外部图片、零外部 HDRI/GLTF 文件、零第三方外链。

## 形状与圆角
- 圆角规范：精密工业圆角：悬浮指挥面板 14px，控制卡片与按钮 10px，分区机位胶囊与并网状态徽标 999px。（规范档位：`full`）

## 动效语言
- 持续 60fps Three.js 物理驱动仿真：风机叶片转速与风速（m/s）平滑联动，单轴光伏阵列随太阳高度角实时俯仰追踪，多层柔和蒸汽羽流从地热冷却塔升腾并顺风飘散。
- 高亮度加法混合粒子流沿高架三维弧形输电通道持续奔涌，粒子速度、亮度与方向随电池充放电状态平滑反向切换。
- 一键触发电网断网压力测试即刻启动可视化故障响应：主网联络线闪红断电、变电站信标橙红闪烁、电池柜 LED 切入高功率放电并改道向城区供电。
- 五个分区镜头预设与点击 3D 设施之间采用三次缓动轨道平滑飞行，用户拖拽或滚轮缩放即刻接管控制权。
- 全面响应 prefers-reduced-motion，暂停持续粒子流、蒸汽飘散与叶片旋转，同时保留即时滑块响应、静态电力指示、机位切换与断网状态色彩。

## 品牌语气
精密工业能源遥测风格：深邃、利落、沉稳、权威、高对比，立足扎实的兆瓦、兆瓦时、赫兹与碳减排工程数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-geothermal-microgrid-energy-twin · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
