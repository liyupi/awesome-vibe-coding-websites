---
name: "移动端吸顶智能搜索与筛选标签栏"
name_en: "Mobile Smart Search Filter Chips Bar"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  pure_daylight_surface: "#FFFFFF"
  calm_frost_mist: "#EEF2F7"
  hairline_border: "#E2E8F0"
  daylight_cobalt: "#2563EB"
  emerald_calm: "#059669"
  terracotta_warm: "#D95D39"
  amber_rating_star: "#F59E0B"
  slate_carbon_ink: "#0F172A"
  calm_graphite_meta: "#64748B"
typography:
  card_micro_header_result_item_titles_drawer_headings: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  search_input_filter_chips_material_notes_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  active_count_badge_prices_ratings_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中移动端卡片容器限宽 w-full max-w-[392px]、限高 max-h-[640px]（矮屏自动适配 calc(100dvh - 88px)），由顶部吸顶搜索与标签头（16px 内边距、10px 纵向韵律）与下方内部可滚动实时结果列表（12px 内边距、8px 行间距）构成。"
radius: "外层移动端卡片容器 26px（rounded-[26px]），聚焦形变搜索栏平时为全胶囊（9999px）并在聚焦时细腻收紧至 18px，筛选标签与计数/重置胶囊全胶囊（9999px），结果行卡片 16px（rounded-2xl），SVG 缩略图槽位 12px（rounded-xl），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端吸顶智能搜索与筛选标签栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室白瓷** `#F5F7FA` — 纯净明亮的零装饰陈列舞台画布，托衬居中悬浮的移动端组件卡片
- **纯净日光白** `#FFFFFF` — 利落移动端卡片容器表面、结果行卡片以及抬升吸顶磨砂顶栏底面
- **静谧霜雾灰** `#EEF2F7` — 搜索栏未聚焦态填充、未选中筛选胶囊以及柔和 SVG 缩略图底座
- **极细分割线** `#E2E8F0` — 勾勒移动端卡片、筛选标签、吸顶顶栏分割线与结果行的 1px 精密描边
- **日光钴蓝** `#2563EB` — 默认 [ACCENT_HEX] 选中筛选标签高亮、聚焦形变搜索光环与生效计数徽章色
- **沉静翡翠** `#059669` — 可选工作室强调色预设以及现货/疾速发货微指示点色
- **暖陶赤褐** `#D95D39` — 可选暖调工作室强调色预设以及陶器与灯具几何图标点缀色
- **琥珀星标** `#F59E0B` — 评分筛选标签与结果行评分徽章中的锐利星形图标色
- **深岩墨黑** `#0F172A` — 高对比度器物标题、键入搜索文本、价格数字与主标题文字色
- **静谧石墨灰** `#64748B` — 次级材质说明、未选中标签文案、占位符与匹配数量文本色

## 字体排版
- **卡片微标头、结果条目名称与抽屉标题** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **搜索输入框、筛选标签、材质说明与控制面板文案** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **生效计数徽章、价格、评分与代码片段** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中移动端卡片容器限宽 w-full max-w-[392px]、限高 max-h-[640px]（矮屏自动适配 calc(100dvh - 88px)），由顶部吸顶搜索与标签头（16px 内边距、10px 纵向韵律）与下方内部可滚动实时结果列表（12px 内边距、8px 行间距）构成。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的磨砂日光界面，配多色调极简几何 SVG 工作室器物缩略图（建筑感台灯、桌面声学音箱、竖纹陶瓷花器、旋钮微距键盘、羊毛毡声学桌垫）与 Lucide React 图标。零位图、零外部链接。

## 形状与圆角
- 圆角规范：外层移动端卡片容器 26px（rounded-[26px]），聚焦形变搜索栏平时为全胶囊（9999px）并在聚焦时细腻收紧至 18px，筛选标签与计数/重置胶囊全胶囊（9999px），结果行卡片 16px（rounded-2xl），SVG 缩略图槽位 12px（rounded-xl），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 聚焦形变搜索栏在获得焦点时执行 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡：背景由静谧霜雾 #EEF2F7 转为纯净白 #FFFFFF 并浮现 2px [ACCENT_HEX] 聚焦环、柔和外投影与图标变色，输入非空时以弹簧弹出清空（「×」）胶囊
- 筛选标签具备清脆弹簧按压阻尼（whileTap scale 0.95，stiffness 520、damping 28）、切换时的填充与文字色平滑过渡，以及数字生效筛选计数徽章与一键重置按钮的弹性弹出/收起动效
- 实时筛选结果行借助 Motion AnimatePresence 与 layout 弹簧布局过渡（stiffness 420、damping 34），在切换标签或输入关键词时顺滑完成条目进出与重排
- 当内部结果列表滚动超过 4px 时，吸顶搜索与标签托盘顶栏动态抬升并呈现磨砂玻璃虚化（backdrop-blur-md bg-white/90）与细腻底部分隔投影
- 全部弹簧过渡、标签弹动与列表重排严格遵循 prefers-reduced-motion，在减弱动效偏好下自动切换为干脆无弹跳的即时透明度切换

## 品牌语气
磨砂日光质感、沉静极简工作空间工艺、利落建筑级可读性，触感轻盈而克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-smart-search-filter-chips-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
