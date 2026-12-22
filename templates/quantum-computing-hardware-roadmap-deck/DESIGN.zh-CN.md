---
name: "量子计算硬件路线图演示文稿"
name_en: "Quantum Computing Hardware Roadmap Deck"
colors:
  cryo_obsidian: "#08070F"
  chamber_slate: "#111020"
  gold_stage: "#D4A359"
  spectral_violet: "#A78BFA"
  cryo_cyan: "#38BDF8"
  starlight_ink: "#F8FAFC"
typography:
  monumental_slide_titles_qpu_designation: { family: "Space Grotesk", weights: [600, 700] }
  physics_briefs_error_correction_narrative_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_01_10_mk_temperatures_t1_t2_microseconds_fidelities: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端呈现居中利落的 16:9 宽屏演示舞台且零纵向裁切，390x844 移动端转为流畅的纵向幻灯片阅读视图，并支持 @media print 横向每页一帧输出。"
radius: "腔体与矩阵卡片采用 4px 精密实验室仪器边角，悬浮演示者 HUD 采用 8px 圆角。"
---

# 量子计算硬件路线图演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **极低温黑曜石** `#08070F` — 深邃的 15mK 极低温暗色幻灯片画布
- **真空腔板岩深灰** `#111020` — 抬升的仪器遥测面板与晶格腔体
- **镀金冷级铜** `#D4A359` — 镀金无氧高导铜稀释制冷机强调色与激活温级
- **光谱紫罗兰** `#A78BFA` — X-稳定子高亮、逻辑错误率曲线与进度条
- **极寒青蓝** `#38BDF8` — Z-稳定子高亮与微波读出轨迹
- **星光墨白** `#F8FAFC` — 利落的主展示排版与实测数据读数

## 字体排版
- **宏阔的幻灯片主标题与量子处理器型号** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **物理简报、量子纠错论述与演讲者备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引（01 / 10）、mK 温区数值、T1/T2 微秒数与保真度** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端呈现居中利落的 16:9 宽屏演示舞台且零纵向裁切，390x844 移动端转为流畅的纵向幻灯片阅读视图，并支持 @media print 横向每页一帧输出。
- 圆角：腔体与矩阵卡片采用 4px 精密实验室仪器边角，悬浮演示者 HUD 采用 8px 圆角。

## 动效语言
- 利落的 280ms 幻灯片淡入淡出切换，并遵循 prefers-reduced-motion
- 第 04 页 SVG 量子比特晶格密度平滑重构（17 -> 49 -> 97 量子比特），第 05 页制冷机镀金冷级盘面柔光高亮切换

## 视觉与图像风格
100% 锐利的代码绘制物理与极低温工程示意图：封面几何 2D 量子比特耦合器芯片原理图、交互式 SVG 旋转表面码晶格、分层镀金铜稀释制冷机剖面图，以及对数坐标逻辑错误率扩展曲线。零外部照片。

## 品牌语气
严谨的实验物理气质——冷静、精确，在极低温深邃黑曜石底色上折射克制辉光，摒弃浮夸科幻噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/quantum-computing-hardware-roadmap-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
