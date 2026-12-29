---
name: "移动端横向吸附轮播推广卡片组件"
name_en: "Mobile Horizontal Snap Promo Carousel"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  frosted_card_glass: "#FFFFFF"
  slate_ink: "#0F172A"
  cobalt_sky: "#2563EB"
  coral_tangerine: "#FF6B4A"
  emerald_mint: "#059669"
  royal_iris: "#6D28D9"
  mist_muted: "#64748B"
typography:
  card_display_titles_and_feature_headings: { family: "Outfit", weights: [500, 600, 700] }
  card_subtitles_action_pills_and_controls_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  slide_index_badges_prop_values_and_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "纯净居中单屏展台（h-[100dvh] w-full flex items-center justify-center overflow-hidden），轮播周围留白舒展；桌面端轮播轨道最大宽度 max-w-[820px]（390x844 移动端 100% 宽度且页面 0px 水平溢出），卡片宽度桌面端 336px / 移动端 300px、卡片间距 20px、轨道与变形分页栏间距 24px。"
radius: "推广特性卡片 28px 配 1px white/30 内镜面细边；卡片行动胶囊、分页胶囊与悬浮 Controls/Code 胶囊 999px；Controls 与 Code 抽屉 20px。"
---

# 移动端横向吸附轮播推广卡片组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **棚拍瓷白** `#F5F7FA` — 纯净零干扰浅色棚拍画布背景
- **磨砂玻璃白** `#FFFFFF` — 悬浮 Controls/Code 胶囊、内嵌徽章表面与色调卡片高对比前景字
- **石板墨黑** `#0F172A` — 激活分页胶囊、代码抽屉标题与高对比按钮文字
- **钴蓝晴空** `#2563EB` — 第 2 张默认居中卡片色调渐变主锚色（#2563EB -> #38BDF8）
- **珊瑚柑橘** `#FF6B4A` — 第 1 张卡片色调渐变主锚色（#FF6B4A -> #FF9A62）
- **翡翠薄荷** `#059669` — 第 3 张卡片色调渐变主锚色（#059669 -> #34D399）
- **皇家鸢尾** `#6D28D9` — 第 4 张卡片色调渐变主锚色（#6D28D9 -> #A855F7）
- **薄雾灰蓝** `#64748B` — 未激活分页圆点与 Controls 抽屉次级标签

## 字体排版
- **卡片展示标题与特性主标题** — Outfit（OFL），字重 500/600/700。请自托管字体文件。
- **卡片副标题、行动胶囊与 Controls 界面** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **序号徽章、属性数值与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：纯净居中单屏展台（h-[100dvh] w-full flex items-center justify-center overflow-hidden），轮播周围留白舒展；桌面端轮播轨道最大宽度 max-w-[820px]（390x844 移动端 100% 宽度且页面 0px 水平溢出），卡片宽度桌面端 336px / 移动端 300px、卡片间距 20px、轨道与变形分页栏间距 24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：5 张色调推广卡片均内置 100% 原创代码绘制的多层 SVG 特性插画（声波磁带卷轴、发光轨道专注棱镜、包豪斯悬浮灵感板图块、贝塞尔弹簧张力曲线、等距玻璃保险库棱镜），叠加磨砂镜面高光，零外部图片。

## 形状与圆角
- 圆角规范：推广特性卡片 28px 配 1px white/30 内镜面细边；卡片行动胶囊、分页胶囊与悬浮 Controls/Code 胶囊 999px；Controls 与 Code 抽屉 20px。（规范档位：`full`）

## 动效语言
- 以持续 requestAnimationFrame 计算滚动进度，平滑驱动卡片缩放（两侧 0.90 -> 中心 1.00）、透明度（0.68 -> 1.00）、柔和悬浮投影，以及每张卡片内部矢量插画 +-16px 的反向水平视差位移
- 融合鼠标点击拖拽惯性与原生 CSS scroll-snap-type: x mandatory，松手即干脆居中吸附（在 prefers-reduced-motion 下优雅降级为利落即时切换）
- 变形分页胶囊在激活时以 320ms cubic-bezier(0.22, 1, 0.36, 1) 从 8px 圆点流畅舒展为 32px 胶囊，自动轮播期间内部同步推进线性进度填充条
- 右下角 Controls 与 Code 弹出抽屉采用 180ms 弹性缩放淡入动效

## 品牌语气
表现力色调日光棚拍明净感——轻盈、雕塑感、弹性吸附且极简克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-horizontal-snap-promo-carousel · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
