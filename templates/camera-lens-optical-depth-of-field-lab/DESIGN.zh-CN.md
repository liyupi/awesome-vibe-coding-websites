---
name: "相机镜头景深光学实验室"
name_en: "Camera Lens Optical Depth-of-Field Lab"
colors:
  anodized_barrel_black: "#111316"
  knurled_gunmetal_housing: "#1B1E23"
  engraved_ivory: "#F2EFE9"
  aperture_signal_red: "#E53935"
  focus_scale_amber: "#E8B949"
  multi_coating_emerald: "#2DD4BF"
typography:
  engraved_lens_barrel_wordmark_optical_readout_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  sensor_labels_preset_tags_optical_guidance_notes: { family: "Inter", weights: [400, 500, 600, 700] }
  f_stop_mm_meters_feet_hyperfocal_circle_of_confusion_m: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端光学实验台在 1440x900 视口中均衡构图、零滚动裁切；390x844 移动端切换为利落的纵向触控镜环堆叠布局。"
radius: "精密铣削 10px 阳极氧化仪器机身、6px 光学读数槽，以及正圆形镜头前组视窗。"
---

# 相机镜头景深光学实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极氧化镜筒黑** `#111316` — 精密铣削金属主机身与光学暗房背景
- **滚花枪灰外壳** `#1B1E23` — 内凹光学实验台、镜环镌刻标尺与预设槽
- **镌刻象牙白** `#F2EFE9` — 清晰的距离刻度、焦距数字与焦平面标线
- **光圈信号红** `#E53935` — 中心菱形基准点、无穷远合焦锁定与当前景深范围标记
- **对焦标尺琥珀** `#E8B949` — 英尺距离刻字、超焦距弧线与暖色焦外高光
- **多层镀膜翡翠** `#2DD4BF` — 镜片抗反射镀膜微光、光锥边界与清晰合焦区间着色

## 字体排版
- **镜筒镌刻字标与光学读数标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **传感器标签、预设标识与光学说明提示** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **光圈 F 值、毫米、米/英尺、超焦距与弥散圆 µm 数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端光学实验台在 1440x900 视口中均衡构图、零滚动裁切；390x844 移动端切换为利落的纵向触控镜环堆叠布局。
- 圆角：精密铣削 10px 阳极氧化仪器机身、6px 光学读数槽，以及正圆形镜头前组视窗。

## 动效语言
- 在 `f/1.2 → f/16` 逐档拨动光圈时，每一片独立的机械光圈叶片 SVG 顺滑绕枢轴旋转开合
- 拖动光圈、对焦距离或光圈叶片数时，Canvas 高光散景光斑半径与多边形轮廓以 60fps 即时响应

## 视觉与图像风格
交互式多叶片 SVG 机械光圈、侧视光学光路追踪与景深区间 SVG 图解、镌刻旋转对焦距离刻度尺，以及实时 HTML5 Canvas 高光散景模拟器。

## 品牌语气
德系韦茨拉尔精密光学仪器美学——滚花哑光阳极氧化金属机身、清晰镌刻的乳白/琥珀/红色距离标尺、微妙的翠绿/品红镜片镀膜反光，以及严谨诚实的光学计算。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/camera-lens-optical-depth-of-field-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
