---
name: "3D 海上风机气动物理模拟"
name_en: "3D Offshore Wind Turbine Aero Physics"
colors:
  north_sea_slate: "#0A121D"
  bridge_navy: "#121D2D"
  safety_ochre: "#EAB308"
  vortex_cyan: "#22D3EE"
  clean_emerald: "#10B981"
  composite_white: "#F4F7FA"
typography:
  clean_nordic_industrial_headers_and_turbine_model_codes: { family: "Space Grotesk", weights: [500, 600, 700] }
  scada_controls_regime_switches_and_impact_metrics: { family: "Inter", weights: [400, 500, 600, 700] }
  15_0_mw_11_5_m_s_cp_0_48_tsr_7_8_blade_pitch_deg_and_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏满幅 1440x900 海上 SCADA 工程工作站：顶部 48px 风况/剖视/尾流/导出控制栏，居中占据主视觉的 Three.js 海上风电三维视口（带悬浮功率/Cp/TSR 遥测胶囊），右侧 324px BEM 气动物理与实时 SVG 功率曲线检视面板，底部 92px 20 秒风速爬坡演示时间轴。390x844 移动端将旋转风机完整框取于上方，下方切换风况/SCADA/剖视标签页。"
radius: "斯堪的纳维亚工程纪律：SCADA 卡片 4px，控制元件 6px，风况切换胶囊 999px。"
---

# 3D 海上风机气动物理模拟 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **北海深板岩** `#0A121D` — 海上 SCADA 工作站主外框
- **舰桥深海蓝** `#121D2D` — SCADA 功率曲线、气动检视面板与风速时间轴
- **海工安全赭黄** `#EAB308` — 海上过渡段平台高亮与风暴告警
- **涡流青蓝** `#22D3EE` — 3D 螺旋尾流流线、TSR 遥测与来流风矢量
- **清洁祖母绿** `#10B981` — 实时发电 MW 功率、Cp 曲线与导出 WebM 主按钮
- **复合冰白** `#F4F7FA` — 利落的斯堪的纳维亚主字体

## 字体排版
- **利落北欧工业标题与风机型号代码** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **SCADA 控件、工况切换与环保效益指标** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **15.0 MW、11.5 m/s、Cp 0.48、TSR 7.8、叶片桨距角与时间码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全屏满幅 1440x900 海上 SCADA 工程工作站：顶部 48px 风况/剖视/尾流/导出控制栏，居中占据主视觉的 Three.js 海上风电三维视口（带悬浮功率/Cp/TSR 遥测胶囊），右侧 324px BEM 气动物理与实时 SVG 功率曲线检视面板，底部 92px 20 秒风速爬坡演示时间轴。390x844 移动端将旋转风机完整框取于上方，下方切换风况/SCADA/剖视标签页。
- 圆角：斯堪的纳维亚工程纪律：SCADA 卡片 4px，控制元件 6px，风况切换胶囊 999px。

## 动效语言
- 真实物理变桨的 115 米雕琢叶片按风驱 RPM 平稳旋转，下风向拖曳 3D 螺旋叶尖涡流带。
- 机舱随风向变化平滑偏航对风，漂浮平台随 GLSL 北海涌浪呈现柔和升沉纵摇。
- 实时工况亮点在 SCADA 功率与贝茨 Cp 曲线 SVG 图表上流畅滑行。

## 视觉与图像风格
100% 实时 Three.js 15MW 漂浮式海上风电机组、直驱机舱透视剖面、3D 螺旋叶尖涡尾流带与动态北海波浪。

## 品牌语气
北欧清洁能源精密美学：利落的斯堪的纳维亚钢材与复合白、通透发光的气动流线、权威精准的 SCADA 工业仪表。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-offshore-wind-turbine-aero-physics · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
