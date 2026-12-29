---
name: "个人阅读与书摘高亮追踪器"
name_en: "Personal Reading Book Highlights Tracker"
rounded: "full"
colors:
  archival_cotton_paper: "#F6F0E4"
  press_vellum_card: "#FFFDF7"
  library_forest_emerald: "#14453D"
  bookbinder_vermilion: "#C84B31"
  ochre_highlighter_gold: "#D89B28"
  prussian_margin_blue: "#2B5876"
  charcoal_letterpress_ink: "#1F1C18"
  warm_umber_muted: "#635A4E"
typography:
  editorial_headings_literary_quotes: { family: "Newsreader", weights: [400, 500, 600, 700] }
  app_navigation_controls_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  page_counters_wpm_markdown_preview: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "8px 移动优先节奏：移动端（<768px）外边距 16px，底部为固定标签栏预留 84px 安全底距；桌面端工作区内边距 32px、网格间距 24px，左侧配 256px 导航轨（768–1023px 平板端自动收窄为 80px 图标导航轨）。"
radius: "焦点横幅与弹窗 16px，编辑式卡片 12px，移动端上拉抽屉顶部圆角 20px，图书封面 8px 并保留 2px 锐利左侧书脊边线，标签与状态胶囊使用全圆角。"
---

# 个人阅读与书摘高亮追踪器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **典藏棉纸白** `#F6F0E4` — 应用主画布底色，融入细腻细纸肌理与温润护眼的阅读质感
- **压印羊皮纸卡** `#FFFDF7` — 抬升的书摘金句卡、书籍详情面板、间隔复习卡与抽屉底色，配 #DFD4BE 亚麻细边
- **图书馆深森绿** `#14453D` — 醒目的主结构锚点色，用于桌面端左侧导航轨、首屏「正在阅读」焦点横幅、激活标签胶囊与主按钮（悬停态 #1B5B50）
- **装帧朱砂陶红** `#C84B31` — 首屏即亮相的强识别第二强调色，用于连续阅读火焰徽章、待复习数量胶囊、朱砂色书摘标记与「+ 摘录」主操作
- **赭金荧光黄** `#D89B28` — 暖金书摘荧光条、阅读进度估算填充与星标收藏指示色
- **普鲁士页边蓝** `#2B5876` — 沉静典雅的冷调典藏墨色，用于「工艺与系统」类书摘标签及次级书籍封面主题
- **铅字炭墨黑** `#1F1C18` — 浅纸表面主标题与正文用墨（对比度超过 12:1）
- **暖赭灰次墨** `#635A4E` — 作者署名、章节页码索引、未激活标签文字与辅助说明（满足 WCAG AA 对比度）

## 字体排版
- **文学标题与书摘引文** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **应用导航、控件与批注** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **页码计数、WPM 与 Markdown 预览** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：8px 移动优先节奏：移动端（<768px）外边距 16px，底部为固定标签栏预留 84px 安全底距；桌面端工作区内边距 32px、网格间距 24px，左侧配 256px 导航轨（768–1023px 平板端自动收窄为 80px 图标导航轨）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制 SVG 与 Canvas 视觉：六套原创几何与植物主题 SVG 书封（含亚麻书脊折痕）、环形进度条、周阅读律动圆点、Canvas 渲染金句海报以及 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：焦点横幅与弹窗 16px，编辑式卡片 12px，移动端上拉抽屉顶部圆角 20px，图书封面 8px 并保留 2px 锐利左侧书脊边线，标签与状态胶囊使用全圆角。（规范档位：`full`）

## 动效语言
- 在书架、书摘库、间隔复习与海报工坊间切换时提供 220ms 顺滑视图过渡，绝不用滚动 clip-path 隐藏内容。
- 书架卡片悬停时书封微幅上扬并加深暖纸投影（translateY -3px，180ms ease-out）。
- 移动端（<768px）摘录与调页采用弹簧缓动上拉底部抽屉，桌面端（>=768px）切换为右侧滑入检视抽屉。
- 间隔复习卡片翻转展开来源与批注，并在选择「再看一次」「保持复习」或「已掌握」时以 240ms 弹簧曲线沿方向滑出切换。
- 全面遵循 prefers-reduced-motion，将位移与翻转降级为干脆利落的瞬时透明度切换。

## 品牌语气
温暖的典藏书店与精致文学出版质感：亚麻棉纸肌理、深森林墨绿精装封面、隽永衬线书摘排版、沉静专注且毫无负担的每日阅读仪式感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/personal-reading-book-highlights-tracker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
