---
name: "3D 喷气发动机剖视涡轮物理"
name_en: "3D Jet Engine Cutaway Turbine Physics"
colors:
  test_cell_obsidian: "#080B11"
  ecam_slate: "#111622"
  intake_cyan: "#06B6D4"
  combustor_amber: "#F97316"
  afterburner_magenta: "#E879F9"
  titanium_alabaster: "#F1F5F9"
typography:
  aerospace_model_designations_section_callouts_and_studio_mark: { family: "Chakra Petch", weights: [500, 600, 700] }
  flight_regime_selectors_and_metallurgy_inspector_copy: { family: "Inter", weights: [400, 500, 600] }
  thrust_kn_n1_n2_egt_c_opr_mach_altitude_ft_and_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 1440x900 推进实验室：48px 顶部飞行工况/视角/爆炸/导出栏、248px 左侧 7 分段发动机结构树（点击检视冶金材质与温度）、中央主视区 Three.js 涡扇剖视视口、316px 右侧实时 ECAM 仪表与截面 1–9 压力/温度 SVG 图表，以及 96px 底部驾驶舱油门台 + 20 秒加速试车影片时间轴。390x844 移动端将发光剖视涡轮居中置顶，下方提供油门/ECAM/分段选项卡。"
radius: "航空航电锐利风格：3px ECAM 仪表与按钮、6px 控制台卡片、999px 飞行工况胶囊。"
---

# 3D 喷气发动机剖视涡轮物理 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **试车台黑曜石** `#080B11` — 主深色航空试车台背景
- **ECAM 岩灰** `#111622` — 推进遥测控制台、截面曲线图与油门甲板
- **进气青蓝** `#06B6D4` — 冷旁通气流、N1 仪表与激活态遥测
- **燃烧室琥珀** `#F97316` — 热力 EGT 曲线、燃烧室高亮与导出 WebM 主按钮
- **加力品紫** `#E879F9` — TOGA / 马赫激波菱形警戒区间
- **钛白** `#F1F5F9` — 锐利清晰的航空仪表排版文字

## 字体排版
- **航空型号标识、分段引线标注与实验室标志** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **飞行工况选择器与冶金检视说明文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **推力 kN、N1/N2 %、EGT °C、OPR、马赫数、高度 ft 与时间码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全视口 1440x900 推进实验室：48px 顶部飞行工况/视角/爆炸/导出栏、248px 左侧 7 分段发动机结构树（点击检视冶金材质与温度）、中央主视区 Three.js 涡扇剖视视口、316px 右侧实时 ECAM 仪表与截面 1–9 压力/温度 SVG 图表，以及 96px 底部驾驶舱油门台 + 20 秒加速试车影片时间轴。390x844 移动端将发光剖视涡轮居中置顶，下方提供油门/ECAM/分段选项卡。
- 圆角：航空航电锐利风格：3px ECAM 仪表与按钮、6px 控制台卡片、999px 飞行工况胶囊。

## 动效语言
- 同轴 N1 与 N2 叶片级以符合物理规律的不同转速与转子惯性独立旋转。
- 动态 GLSL 环形等离子燃烧室火焰与加力状态马赫激波菱形脉动。
- 分色 3D 气流粒子流带从青蓝进气口一路加速至炽热尾喷流。

## 视觉与图像风格
100% 实时 Three.js 大涵道比涡扇机械剖视、GLSL 等离子燃烧室、3D 流线与实时 ECAM 截面曲线图。

## 品牌语气
航空试车台权威质感：精密机加工钛金属光泽、发光热力仪表语言、零视觉冗余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-jet-engine-cutaway-turbine-physics · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
