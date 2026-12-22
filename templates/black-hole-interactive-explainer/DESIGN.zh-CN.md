---
name: "黑洞交互式科普"
name_en: "Black Hole Interactive Explainer"
colors:
  deep_space: "#050508"
  obsidian_instrument: "#0E1019"
  hot_disk_orange: "#FF8A2A"
  incandescent_gold: "#FFD27A"
  cool_starlight_blue: "#9DB8FF"
typography:
  display_title_chapter_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  explanatory_prose: { family: "Inter", weights: [400, 500, 600] }
  equations_clocks_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血实时光线步进 WebGL 首屏搭配停靠式毛玻璃 HUD，下方衔接最大宽度 1152px 的居中交替式章节区块，保持宽裕的纵向呼吸节奏。"
radius: "16px 精密黑曜石仪器面板，搭配 1px 星光色微边框。"
---

# 黑洞交互式科普 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深空宇宙黑** `#050508` — 主背景画布
- **黑曜石仪器灰** `#0E1019` — 实验卡片与遥测面板
- **炽热吸积盘橙** `#FF8A2A` — 吸积等离子体与主交互强调色
- **白炽光环金** `#FFD27A` — 最内稳定轨道光子环高光
- **冷冽星光蓝** `#9DB8FF` — 相对论多普勒蓝移与数据指标

## 字体排版
- **大展示标题与章节标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **科普正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **物理公式、时钟与遥测读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全出血实时光线步进 WebGL 首屏搭配停靠式毛玻璃 HUD，下方衔接最大宽度 1152px 的居中交替式章节区块，保持宽裕的纵向呼吸节奏。
- 圆角：16px 精密黑曜石仪器面板，搭配 1px 星光色微边框。

## 动效语言
- 持续实时光线步进旋转吸积等离子体与相对论多普勒辉光，支持 360° 拖拽环绕观测。
- 由引力时间膨胀公式 sqrt(1 - rs/r) 实时驱动的双时钟滴答走时。
- 用于光线瞄准参数、坠落潮汐梯度、VLBI 望远镜阵元开关与宇宙质量尺度的顺滑交互滑块。
- 遵循 prefers-reduced-motion，在减少动态偏好下暂停自动轨道旋转，同时保持拖拽环绕与所有实验滑块完全响应。

## 视觉与图像风格
100% 程序化 GLSL 片元着色器黑洞、星空背景，以及代码绘制的交互式 SVG/Canvas 物理仪器。

## 品牌语气
令人敬畏的科学清晰感——精密天文台仪器界面搭配通俗晓畅的科普阐释。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/black-hole-interactive-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
