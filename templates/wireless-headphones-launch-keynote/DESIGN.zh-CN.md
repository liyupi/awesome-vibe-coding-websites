---
name: "无线耳机发布主题演讲"
name_en: "Wireless Headphones Launch Keynote"
colors:
  anodized_obsidian: "#090B0E"
  machined_graphite: "#12161D"
  brushed_titanium: "#EBF0F5"
  acoustic_steel: "#8E99A8"
  signal_vermilion: "#FF4D2E"
  warm_harmonic_amber: "#FFB347"
  precision_hairline: "#232A35"
typography:
  display_headlines_monumental_kpis: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_slide_body_callouts: { family: "Inter", weights: [400, 500, 600] }
  acoustic_telemetry_slide_counters_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "16:9 影院级舞台容器（1440x900 桌面端完整适配，零内部滚动条、零裁切；桌面端外围舞台留白 64px，移动端堆叠布局 20px），严谨的 12 列建筑网格配极细分隔线与充足负空间。"
radius: "利落的机加工倒角：卡片 12px，交互控件 8px，精密指示胶囊 999px。"
---

# 无线耳机发布主题演讲 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极氧化曜石黑** `#090B0E` — 主全幅发布舞台画布
- **机加工石墨灰** `#12161D` — 浮层建筑感卡片、遥测信息条与弹窗表面
- **拉丝钛白** `#EBF0F5` — 主展示标题与高对比度数字指标
- **声学钢灰** `#8E99A8` — 次要正文、坐标轴标签与技术图注
- **信号朱红** `#FF4D2E` — 首屏轮廓光、激活频响曲线、关键指标与核心高亮
- **暖谐琥珀** `#FFB347` — 辅助声波渐变、降噪衰减光晕与金属质感点缀
- **精密细线灰** `#232A35` — 细腻 1px 建筑网格线、技术分隔线与控件边框

## 字体排版
- **展示标题与巨幅核心指标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **利落幻灯片正文与标注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **声学遥测数据、页码计数与参数规格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：16:9 影院级舞台容器（1440x900 桌面端完整适配，零内部滚动条、零裁切；桌面端外围舞台留白 64px，移动端堆叠布局 20px），严谨的 12 列建筑网格配极细分隔线与充足负空间。
- 圆角：利落的机加工倒角：卡片 12px，交互控件 8px，精密指示胶囊 999px。

## 动效语言
- 精心编排的翻页转场，使用干脆利落的 cubic-bezier(0.22, 1, 0.36, 1) 方向性显现（280ms），眉标、主标题与遥测数据错峰入场。
- 第 1 页 Three.js 雕塑感耳机与同心声波波前环持续缓慢陀螺旋转，并随指针产生视差微倾。
- 第 5 页驱动单元爆炸剖面图采用顺滑弹簧缓动分层展开（0–100%），第 7 页 ANC 曲线实验室支持实时路径插值动画。
- 完整遵循 prefers-reduced-motion，关闭持续轨道旋转并将翻页转场简化为干脆淡变。

## 视觉与图像风格
第 1 页采用 100% 代码程序化生成的 Three.js 金属 PBR 硬件雕塑；第 2 至 12 页搭配手术刀般精准的矢量技术剖面图、动态声学频响曲线、极坐标指向性图与富有触感的工业工程蓝图。

## 品牌语气
精密工程感、建筑秩序感、克制、笃定且富有触感——零空洞营销辞藻，每一项宣称皆锚定真实声学测量指标。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/wireless-headphones-launch-keynote · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
