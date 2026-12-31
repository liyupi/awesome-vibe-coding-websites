---
name: "WebGL 弥散网格渐变着色器工作台"
name_en: "WebGL Mesh Gradient Shader Studio"
rounded: "full"
colors:
  deep_space_void: "#05070E"
  obsidian_glass: "#0B0F1A"
  glass_specular_edge: "#2A344B"
  aurora_teal: "#06D6A0"
  electric_cobalt: "#3B82F6"
  ultraviolet_orchid: "#A855F7"
  prism_coral: "#F43F5E"
  champagne_gold: "#F5D08A"
  pure_silk_ink: "#F8FAFC"
  frosted_silver_ink: "#94A3B8"
typography:
  studio_wordmark_display_overlays: { family: "Syne", weights: [600, 700] }
  frosted_glass_controls_preset_labels: { family: "Inter", weights: [400, 500, 600] }
  hex_values_coordinates_fps_glsl_css_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "画廊级呼吸感：通幅 100dvh WebGL 舞台叠加四周 14px 内边距悬浮磨砂玻璃 HUD、56px 顶部悬浮栏、桌面端 336px 右侧悬浮控制坞、12px/16px 面板内部栅格，移动端触摸目标 >= 44px。"
radius: "液态光学玻璃几何：悬浮控制面板与导出弹窗 16px、顶部玻璃栏 14px、预设卡片 10px、光学色彩节点与分段胶囊 9999px。"
---

# WebGL 弥散网格渐变着色器工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深空玄黑** `#05070E` — 实时 WebGL 着色器之下的画布基底层与深色弹窗遮罩
- **黑曜玻璃** `#0B0F1A` — 66%–76% 不透明度叠加 20px 背景模糊的半透磨砂 HUD 控制面板
- **镜面细棱** `#2A344B` — 1px 磨砂玻璃高光倒角边框、滑块轨道与分段控件外框
- **极光青翠** `#06D6A0` — 首屏着色器节点高光、实时 FPS 激活指示点及主莹润青翠强调色
- **电光钴蓝** `#3B82F6` — 首屏着色器核心节点色与激活状态滑块填充强调色
- **紫外兰紫** `#A855F7` — 首屏次核心色彩和谐节点与激活预设微光描边
- **棱镜珊瑚** `#F43F5E` — 默认午夜极光构图中的暖色对比张力节点
- **香槟流金** `#F5D08A` — 导出主操作按钮、暖调预设与对比度达标徽章的典雅点缀色
- **素丝纯白** `#F8FAFC` — 核心 HUD 排版文字、激活态按钮及界面叠层预览主标题
- **雾银次墨** `#94A3B8` — 滑块标签、坐标读数、辅助控件与未激活页签文字

## 字体排版
- **品牌标志与叠层展示标题** — Syne（OFL），字重 600/700。请自托管字体文件。
- **磨砂玻璃控件与预设标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **HEX 色值、坐标、FPS 与 GLSL/CSS 源码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：画廊级呼吸感：通幅 100dvh WebGL 舞台叠加四周 14px 内边距悬浮磨砂玻璃 HUD、56px 顶部悬浮栏、桌面端 336px 右侧悬浮控制坞、12px/16px 面板内部栅格，移动端触摸目标 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码实时生成的 WebGL GLSL 片元着色器艺术画面（附自动 Canvas 2D 径向网格降级），配合定制内联 SVG 棱镜工作台徽标与清晰 Lucide 图标，零外部图片或 CDN 资源。

## 形状与圆角
- 圆角规范：液态光学玻璃几何：悬浮控制面板与导出弹窗 16px、顶部玻璃栏 14px、预设卡片 10px、光学色彩节点与分段胶囊 9999px。（规范档位：`full`）

## 动效语言
- 连续 60fps 实时 WebGL 片元着色器计算，采用周期性三角函数域扭曲，令极光丝绸褶皱自然流动并在录制 WebM 视频时实现首尾无缝循环。
- 在 12 套精选预设间切换或点击随机配色时，对全部 6 个节点坐标、RGB 色彩与着色器 Uniform 执行 450ms cubic-bezier(0.22, 1, 0.36, 1) 液态平滑插值过渡。
- 6 枚光学色彩节点支持零延迟直接指针拖拽，激活与拖动时轻盈抬升至 1.14x 并泛起柔和色彩外晕。
- 玻璃面板折叠、移动端抽屉展开与弹窗淡入缩放均采用利落的 180ms 过渡，完整遵循 prefers-reduced-motion。

## 品牌语气
电影级磨砂玻璃创意工坊：画廊级色彩克制感、半透黑曜玻璃控件、精密触觉交互，零冗余干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-svg-mesh-gradient-shader-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
