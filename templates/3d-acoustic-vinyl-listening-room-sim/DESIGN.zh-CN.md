---
name: "3D 黑胶声学听音室模拟器"
name_en: "3D Acoustic Vinyl Listening Room Sim"
rounded: "full"
colors:
  nocturnal_walnut_obsidian: "#130F0C"
  smoked_cedar_surface: "#1E1814"
  warm_parchment_paper: "#F2E9D8"
  roasted_ink_on_paper: "#1C1511"
  ivory_cream_text: "#EFE5D4"
  tungsten_tube_amber: "#E88A38"
  antique_brushed_brass: "#CCA055"
  acoustic_crimson_velvet: "#8E3427"
typography:
  display_headings_studio_wordmark_and_vinyl_album_typography: { family: "Fraunces", weights: [500, 600, 700] }
  controls_treatment_descriptions_and_room_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  hz_frequency_scales_db_deltas_rt60_seconds_and_room_coordinates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "桌面端全视口工作室布局（100dvh 分栏：左侧约 66% 为交互式 3D 听音圣殿，右侧 430px 为深暗与暖纸结合的标签页声学控制轨；顶部 56px 精简影院栏；卡片内边距 16px-20px）。移动端（< 1024px）切换为清爽纵向堆叠：上方 54vh（最小 360px）3D 圣殿衔接下方声学控制台，触控目标不小于 44px 且零横向溢出。"
radius: "温润中古现代主义圆角：12px 外层声学仪表卡片、8px 切换卡片与羊皮纸表槽、9999px 胶囊式机位与播控按钮。"
---

# 3D 黑胶声学听音室模拟器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深夜胡桃曜黑** `#130F0C` — 主暗色影棚画布、顶部影院控制栏与听音室外框基色
- **烟熏雪松暗面** `#1E1814` — 底部悬浮播控栏、机位胶囊与深色控制台容器底色
- **暖羊皮纸米白** `#F2E9D8` — 标志性暖纸声学仪表卡片（实时参量 EQ 曲线图、模拟 VU 表盘、遥测悬浮卡与可打印测量报告）
- **纸面深焙墨黑** `#1C1511` — 暖纸羊皮模块上的高对比度正文、坐标轴刻字与网格标签
- **暖象牙乳白** `#EFE5D4` — 暗色胡桃表面上的清晰主标签与标题文字
- **电子管钨丝琥珀** `#E88A38` — 主发光强调色，用于电子管灯丝辉光、实时 EQ 响应曲线、声波传播环与播放主按钮
- **复古拉丝黄铜** `#CCA055` — 次级温润金属强调色，用于唱盘频闪外环、VU 表框、RT60 理想衰减带与激活面板标识
- **声学绯红丝绒** `#8E3427` — 浓郁古典次强调色，用于厚重丝绒窗帘、一次反射射线与未治理房间驻波峰高亮

## 字体排版
- **展示标题、工坊标识与黑胶唱片排版** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **交互控件、声学材料说明与房间控制项** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **Hz 频率刻度、dB 增益差值、RT60 秒数与房间坐标** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端全视口工作室布局（100dvh 分栏：左侧约 66% 为交互式 3D 听音圣殿，右侧 430px 为深暗与暖纸结合的标签页声学控制轨；顶部 56px 精简影院栏；卡片内边距 16px-20px）。移动端（< 1024px）切换为清爽纵向堆叠：上方 54vh（最小 360px）3D 圣殿衔接下方声学控制台，触控目标不小于 44px 且零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL Three.js 中古室内建筑与 Hi-Fi 器材几何体，搭配 HTML5 Canvas 动态生成的胡桃木、人字拼橡木、丝绒、马鞍皮、编织地毯、黑胶微纹与 VU 表盘 PBR 贴图，结合锐利 Lucide 图标与 SVG/Canvas 声学曲线。零外部图片、零外部音频、零 CDN HDRI、零第三方 3D 模型。

## 形状与圆角
- 圆角规范：温润中古现代主义圆角：12px 外层声学仪表卡片、8px 切换卡片与羊皮纸表槽、9999px 胶囊式机位与播控按钮。（规范档位：`full`）

## 动效语言
- 安全限位于 3D 听音室墙体与地面内部的平滑阻尼 OrbitControls，配合 0.08 系数平滑插值的电影感镜头切换，覆盖「皇帝位」「唱机与胆机」「号角舞台」与「俯视声学图」四大预设机位。
- 持续 60fps 音频响应 3D 动画：匀速旋转黑胶唱盘（33 1/3 或 45 RPM）、播放时机械臂平滑抬起并精准落针入槽、随低频 FFT 能量同步微振的纸盆低音单元、随音量起伏呼吸的电子管钨丝暖光、由双号角口向外扩散的半透明声波环，以及声学面板展开与听音椅滑移的平滑物理过渡。
- 实时 60fps 暖纸模拟 VU 表针弹道物理（快速起振、复古平滑回落）、叠加于光滑参量房间 EQ 曲线之下的实时 FFT 频谱柱，以及利落的 150ms 触感开关微交互。
- 完整遵循 prefers-reduced-motion：开启减少动态效果时暂停声波扩散环动画与待机镜头微晃，但完整保留手动环绕、声学面板部署、实时音频播放与遥测图表。

## 品牌语气
私密沉静的夜间中古黑胶听音圣殿，结合利落克制的暖纸声学实验室仪表——温润、具象、富有氛围且具备严谨声学说服力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-acoustic-vinyl-listening-room-sim · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
