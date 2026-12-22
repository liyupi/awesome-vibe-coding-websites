---
name: "服务状态页"
name_en: "Service Status Page"
colors:
  canvas: "#F3F6F2"
  surface: "#FFFFFF"
  ink: "#13241D"
  muted: "#63736B"
  line: "#D8E1DA"
  operational: "#16865A"
  operational_soft: "#E3F4E9"
  degraded: "#C48618"
  outage: "#D6574B"
  panel: "#10291F"
  panel_text: "#F2FAF5"
  panel_muted: "#A8BDB1"
  panel_bar: "#48D28D"
typography:
  display_and_section_headings: { family: "Manrope Variable", weights: [500, 600, 700] }
  body_navigation_controls_and_operational_copy: { family: "Inter Variable", weights: [400, 500, 600] }
  uptime_values_timestamps_chart_labels_and_compact_metadata: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "采用 8 px 基础节奏。内容容器最大宽度 1180 px，桌面端左右留白 32 px，移动端 20 px。页头高度 72 px。首屏内边距桌面端上 72 px / 下 80 px，移动端上 40 px / 下 56 px。主要区块上下内边距桌面端 88 px、移动端 60 px。卡片内边距桌面端 28 px、移动端 20 px；组件行垂直间距 22 px。正文行宽控制在 64 字符以内。"
radius: "聚合图表与订阅面板 20 px，组件卡片与事件卡片 14 px，输入框与按钮 10 px，可用率柱条 3 px，状态胶囊为全圆角。边框统一保持 1 px；仅在首屏图表与可见提示浮层上使用 0 18 px 50 px rgba(19,36,29,0.10) 阴影。"
---

# 服务状态页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画布灰绿 Canvas** `#F3F6F2` — 页面背景色，叠加 3% 墨色透明度的 32 px 淡雅 CSS 网格。
- **卡片白 Surface** `#FFFFFF` — 组件表格、事件卡片、表单输入框与提示浮层背景。
- **深松墨 Ink** `#13241D` — 主标题、正文强调与深色文字。
- **静谧灰 Muted** `#63736B` — 辅助文案、时间戳、标签及图表坐标轴文字。
- **细线灰 Line** `#D8E1DA` — 细边框、行分割线与未激活轨道。
- **正常绿 Operational** `#16865A` — 健康状态文字、图标及浅色界面上的可用率柱条。
- **柔绿底 Operational Soft** `#E3F4E9` — 全局状态徽章与健康胶囊标签背景。
- **降级琥珀 Degraded** `#C48618` — 性能降级柱条与琥珀色状态指示器。
- **中断红 Outage** `#D6574B` — 服务中断柱条与错误指示器；务必配合文字或图标共同呈现。
- **深绿面板 Panel** `#10291F` — 首屏聚合健康度图表与订阅面板深色背景。
- **面板亮字 Panel Text** `#F2FAF5` — 深色面板上的主要文字。
- **面板辅字 Panel Muted** `#A8BDB1` — 深色面板上的次要文字与标签。
- **面板亮绿柱 Panel Bar** `#48D28D` — 深色聚合图表上的健康状态柱条。

## 字体排版
- **展示标题与区块标题** — Manrope Variable（OFL），字重 500/600/700。请自托管字体文件。
- **正文、导航、控件与运维说明文案** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **可用率数值、时间戳、图表标签与紧凑元数据** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：采用 8 px 基础节奏。内容容器最大宽度 1180 px，桌面端左右留白 32 px，移动端 20 px。页头高度 72 px。首屏内边距桌面端上 72 px / 下 80 px，移动端上 40 px / 下 56 px。主要区块上下内边距桌面端 88 px、移动端 60 px。卡片内边距桌面端 28 px、移动端 20 px；组件行垂直间距 22 px。正文行宽控制在 64 字符以内。
- 圆角：聚合图表与订阅面板 20 px，组件卡片与事件卡片 14 px，输入框与按钮 10 px，可用率柱条 3 px，状态胶囊为全圆角。边框统一保持 1 px；仅在首屏图表与可见提示浮层上使用 0 18 px 50 px rgba(19,36,29,0.10) 阴影。

## 动效语言
- 首次加载时，首屏文案与图表在 420 ms 内向上平移 12 px 并淡入，两者错峰 80 ms；切勿在等待动画期间隐藏核心状态信息。
- 健康柱条在 320 ms 内由 65% 高度平滑生长至完整高度，分组延迟上限控制在 360 ms；降级与中断柱条直接呈现，不加弹跳效果。
- 展开与收起事件更新记录时，使用 180 ms 的透明度与网格行过渡，同时箭头图标旋转 180 度；保持键盘焦点与 aria-expanded 属性同步。
- 图表查验提示浮层以 120 ms 淡入并上移 4 px，自动裁切或翻转方向，确保绝不触发水平溢出。
- 按钮、导航锚点、筛选状态与表单焦点环采用 160 ms 色彩过渡；仅在未开启减弱动效时启用锚点平滑滚动。
- 在 prefers-reduced-motion 下，移除入场位移、柱条错峰生长、平滑滚动与手风琴动画，确保所有状态立即清晰可见且可用。

## 视觉与图像风格
不使用任何摄影图片、生成位图、人物肖像或装饰性图库插画。首屏视觉锚点为一块纯代码构建的 90 天聚合健康度面板，包含 90 根独立柱条、精确指标、图例、网格线与查验提示浮层。用三条简洁的 CSS 状态条绘制原创 [BRAND] 品牌图形徽标，其余位置使用 currentColor 的 Lucide 图标。

## 品牌语气
沉着、精准、负责且克制笃定。使用平实的运维工程语言、清晰的时间戳和直截了当的说明；绝不把状态页写成营销宣传页，也绝不人为制造焦虑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/service-status-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
