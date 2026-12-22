---
name: "3D 双耳空间音频 HRTF 舞台"
name_en: "3D Binaural Spatial Audio HRTF Stage"
colors:
  anechoic_charcoal: "#0C0F14"
  acoustic_slate: "#151A22"
  azimuth_teal: "#2DD4BF"
  source_amber: "#F59E0B"
  chime_violet: "#A78BFA"
  sub_rose: "#FB7185"
typography:
  clean_acoustic_chamber_headings_scene_chips_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  azimuth_deg_distance_meters_elevation_l_r_ear_db: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "均衡的 2 列空间音频工作站（7 列圆形极坐标雷达 Canvas + 5 列分轨与声室控制台），在 1440x900 桌面端完整适配；在 390x844 移动端转为清爽的上下堆叠触控 Canvas 布局。"
radius: "利落的 10px 声室模块卡片与 999px 正圆发光可拖拽声源球。"
---

# 3D 双耳空间音频 HRTF 舞台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **消声室炭黑** `#0C0F14` — 深色声学空间主背景
- **声学板岩灰** `#151A22` — 极坐标声场卡片、分轨检查器机架与电平表托盘
- **方位青绿** `#2DD4BF` — 竖琴分轨光球、极坐标方位标线与激活播放按钮
- **声源琥珀** `#F59E0B` — 大提琴持续音光球、仰角指示环与温暖波前脉冲
- **风铃紫罗兰** `#A78BFA` — 雨声风铃分轨光球与房间混响衰减辉光
- **低频玫瑰红** `#FB7185` — 模拟低频脉冲光球与独奏（Solo）指示灯

## 字体排版
- **简洁声学空间标题、场景胶囊与控件标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **方位角度 deg°、距离米数、仰角 ° 与左右耳 dB 电平读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：均衡的 2 列空间音频工作站（7 列圆形极坐标雷达 Canvas + 5 列分轨与声室控制台），在 1440x900 桌面端完整适配；在 390x844 移动端转为清爽的上下堆叠触控 Canvas 布局。
- 圆角：利落的 10px 声室模块卡片与 999px 正圆发光可拖拽声源球。

## 动效语言
- 每个发声的声源光球均以 60fps 在 Canvas 上辐射同心声学波前涟漪，强度随音量与距离动态变化
- 开启「自动环绕」后，各声源沿平滑轨道绕听者公转，轻松呈现双耳耳机空间演示效果

## 视觉与图像风格
纯粹的交互式极坐标声学 Canvas，中央绘制俯视听者头部示意图（鼻尖朝向箭头 + 左右耳标示）、同心距离环（`1m / 3m / 6m`）及方向方位刻度线。

## 品牌语气
精密消声室声学工作室——沉静的曜石暗室、锐利的极坐标角度标线、温润发光的声源光球，以及即拖即响的直观愉悦感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-binaural-spatial-audio-hrtf-stage · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
