---
name: "粒子形变 3D 落地页"
name_en: "Particle Morph 3D Landing Page"
colors:
  deep_space: "#07071A"
  obsidian_glass: "#10122D"
  aurora_teal: "#4EF2C3"
  ion_violet: "#8C5CFF"
  warm_white: "#F6F3EC"
typography:
  display_headlines_product_wordmark: { family: "Syne", weights: [700, 800] }
  body_copy_reviews_controls: { family: "Inter", weights: [400, 500, 600] }
  acoustic_telemetry_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "固定全视口 3D 粒子画布位于 1240px 滚动内容栏背后；64px 吸顶磨砂顶栏；充裕的 96px 区块留白节奏，确保每个 3D 粒子轮廓均无遮挡地熠熠呈现。"
radius: "磨砂声学玻璃面板与预订卡片 14px；按钮与形态章节指示器采用全胶囊圆角。"
---

# 粒子形变 3D 落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深空幽蓝** `#07071A` — 主全屏宇宙画布背景
- **黑曜玻璃** `#10122D` — 半透明编辑卡片、参数表、FAQ 手风琴与预订抽屉
- **极光青绿** `#4EF2C3` — 主发光粒子色、当前形变指示器与核心 CTA 按钮
- **离子紫罗兰** `#8C5CFF` — 辅助粒子渐变、声波高光与选中色卡
- **暖星白** `#F6F3EC` — 高对比度展示大标题与星光粒子核心

## 字体排版
- **展示大标题与产品字标** — Syne（OFL），字重 700/800。请自托管字体文件。
- **正文、用户评价与界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **声学遥测指标与技术参数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：固定全视口 3D 粒子画布位于 1240px 滚动内容栏背后；64px 吸顶磨砂顶栏；充裕的 96px 区块留白节奏，确保每个 3D 粒子轮廓均无遮挡地熠熠呈现。
- 圆角：磨砂声学玻璃面板与预订卡片 14px；按钮与形态章节指示器采用全胶囊圆角。

## 动效语言
- 随页面滚动连续驱动 GLSL 在五大 3D 形态间形变：01 星云 → 02 空间耳机 → 03 声波 → 04 聆听者星图 → 05 品牌徽章。
- 顺滑的指针/触控粒子排斥场，将附近粒子径向推开并附弹性回弹。
- 右下角紧凑章节停靠栏提供实时交互式形变跳转胶囊，访客既可自然滚动，也可直接点击预览 5 种形态中的任意一种。
- 定价区实时配色选择器（极光青、离子紫、炽阳琥珀、极地珍珠）即刻为 3D GPU 粒子云重新着色。
- 在 prefers-reduced-motion 偏好下，每个区块锁定至洁净的静态目标形态，零持续形变抖动。

## 视觉与图像风格
完全由程序化代码构建的 3D 几何采样而成的实时 Three.js 自定义 GLSL GPU 粒子云——零外部模型文件或图库照片。

## 品牌语气
精密声学工程与深邃空间静谧感交融——克制、雕塑感且富有触感温度。

---
灵感来源：Particle Morph 3D Product Showcase（作者 @bruno_simon） — https://threejs-journey.com/
— VibeFather 原创提示词 · https://vibefather.ai/t/particle-morph-3d-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
