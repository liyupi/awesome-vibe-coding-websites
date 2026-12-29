---
name: "小程序胶囊导航栏组件"
name_en: "Mobile Miniapp Capsule Nav Header"
rounded: "full"
colors:
  cool_daylight_stage: "#F5F7FA"
  porcelain_surface: "#FFFFFF"
  mist_hairline: "#E2E8F0"
  slate_obsidian: "#0F172A"
  cool_slate: "#64748B"
  cobalt_frost: "#2563EB"
  glacier_sky_wash: "#E0F2FE"
  mint_glass_wash: "#DCFCE7"
  midnight_immersion: "#1E293B"
  emerald_verified: "#10B981"
typography:
  navigation_titles_headings: { family: "Plus Jakarta Sans", weights: [600, 700] }
  ui_controls_body_copy: { family: "Inter", weights: [400, 500, 600] }
  pass_ids_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "居中展台移动端 16px / 桌面端 24px 外边距；独立外框最大宽度 404px（390px 零横向溢出），吸顶导航栏高 56px 且左右对称 88px 槽位保证标题居中，导航与磁贴触控区均 >= 44px。"
radius: "独立组件外框 28px 圆角，双功能胶囊与返回/首页胶囊 9999px 全圆角，上滑磨砂操作抽屉顶部 24px 圆角，磁贴与预览卡片 18px 圆角。"
---

# 小程序胶囊导航栏组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷调日光展台** `#F5F7FA` — 独立组件卡片外围的纯净统一画布底色。
- **瓷白视口面** `#FFFFFF` — 小程序主视口底面、卡片背景与浅色磨砂导航基底色。
- **雾灰细描边** `#E2E8F0` — 1px 外框描边、卡片细分割线与胶囊外圈描边色。
- **深岩曜黑** `#0F172A` — 高对比度导航标题、浅色模式下胶囊图标与主文字色。
- **冷岩次灰** `#64748B` — 次级元信息、路由路径与操作抽屉磁贴说明文字色。
- **钴蓝清霜** `#2563EB` — 主交互强调色、当前路由徽章与聚焦态描边色。
- **冰川天青晕** `#E0F2FE` — 置于磨砂导航栏背面的柔和半透明氛围渐层。
- **薄荷琉璃晕** `#DCFCE7` — 与冰川天青搭配的第二层柔和渐层，凸显毛玻璃折射层次。
- **午夜沉浸底** `#1E293B` — 深色磨砂沉浸式路由头图基底，用于展示胶囊高对比反色自适应。
- **翡翠确认绿** `#10B981` — 已置顶状态指示点、轻提示成功徽章与权限开关激活色。

## 字体排版
- **导航标题与区块标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **界面控件与正文文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **通票编号与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：居中展台移动端 16px / 桌面端 24px 外边距；独立外框最大宽度 404px（390px 零横向溢出），吸顶导航栏高 56px 且左右对称 88px 槽位保证标题居中，导航与磁贴触控区均 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯 CSS 磨砂玻璃渐层、原创几何 SVG 胶囊符号、Lucide 图标与柔美氛围网格；零外部照片与零网络请求。

## 形状与圆角
- 圆角规范：独立组件外框 28px 圆角，双功能胶囊与返回/首页胶囊 9999px 全圆角，上滑磨砂操作抽屉顶部 24px 圆角，磁贴与预览卡片 18px 圆角。（规范档位：`full`）

## 动效语言
- 路由切换采用横向轻滑过渡（24px 位移 + 淡入淡出，stiffness 380, damping 32），同时顶部标题纵向蒙版淡切。
- 滚动内部视口时，导航栏磨砂透明度（0.45 -> 0.86）、模糊深度与底部细描边以 60fps 平滑插值。
- 点击三点胶囊按钮从卡片底缘弹簧升起磨砂操作抽屉，功能磁贴按 20ms 间隔错峰呈现。
- 点击同心圆关闭图标将卡片流畅缩放收纳为居中恢复胶囊或浮窗气泡，点击即弹性复原。
- 全部动效在 prefers-reduced-motion 下优雅降级为即时利落的透明度切换。

## 品牌语气
沉静、通透、精准且视觉均衡——依靠柔和磨砂玻璃、1px 细描边与自然弹簧物理动效传递质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-miniapp-capsule-nav-header · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
