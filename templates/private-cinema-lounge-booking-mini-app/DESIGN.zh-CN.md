---
name: "私人影院包间预订小程序"
name_en: "Private Cinema Lounge Booking Mini-App"
rounded: "full"
colors:
  obsidian_auditorium: "#0B090A"
  smoked_walnut: "#151214"
  velvet_slate: "#1E191C"
  oxblood_velvet: "#6B1D2F"
  warm_brass_amber: "#D9A15B"
  burnished_gold: "#E8B878"
  ivory_silk: "#F5EFE6"
  muted_linen: "#A69B95"
  emerald_ready: "#4F9D76"
  hairline_umber: "#2E262A"
typography:
  display_headings_suite_names_film_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  body_copy_navigation_tabs_interactive_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  time_slots_prices_acoustic_specs_ticket_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口响应外壳，零假手机边框。移动端（<768px）：16px 水平边距、12px 卡片间距、72px 底部留白避让固定底栏，所有按钮与时段胶囊不小于 44px 触控热区。平板与桌面端（>=768px）：240px 固定左侧导航栏（768px–1023px 收拢为 80px 窄栏）、24px–32px 流式主工作区留白，>=1120px 时右侧设 340px 吸顶实时预订与餐吧汇总栏。"
radius: "包间建筑卡片、首屏视觉框与电子入场券采用 16px 圆角；时段按钮、影片海报框与餐吧卡片采用 12px 圆角；筛选胶囊、状态徽章与抽屉抓手条采用 9999px 全圆角。"
---

# 私人影院包间预订小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石影厅黑** `#0B090A` — 全屏主画布背景与深邃暗部基调
- **烟熏胡桃面** `#151214` — 主卡片表面、桌面左侧导航栏与移动端上滑抽屉画布
- **丝绒板岩灰** `#1E191C` — 嵌套控件表面、未选中时段胶囊与餐吧数量步进器底色
- **牛血丝绒红** `#6B1D2F` — 珠宝感辅助强调色，用于首屏眉标、声学标签与策展片单徽章
- **暖铜琥珀金** `#D9A15B` — 主转化 CTA 按钮、导航激活态、选中时段描边与电子票高光
- **鎏金悬停亮** `#E8B878` — 暖铜按钮悬停/按下高亮与选中平面图元素描边
- **象牙真丝白** `#F5EFE6` — 高对比度主标题与正文文本色
- **柔雾亚麻灰** `#A69B95` — 辅助标签、片长规格、包间容纳说明与票务元数据
- **翡翠可约绿** `#4F9D76` — 实时空闲时段状态提示与已确认预约状态徽章
- **暗棕细描边** `#2E262A` — 1px 细腻结构分割线、卡片边框与电子票撕口虚线

## 字体排版
- **展示标题、包间名与影片标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **正文文案、导航标签与交互控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **时段网格、价格、声学规格与核销码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口响应外壳，零假手机边框。移动端（<768px）：16px 水平边距、12px 卡片间距、72px 底部留白避让固定底栏，所有按钮与时段胶囊不小于 44px 触控热区。平板与桌面端（>=768px）：240px 固定左侧导航栏（768px–1023px 收拢为 80px 窄栏）、24px–32px 流式主工作区留白，>=1120px 时右侧设 340px 吸顶实时预订与餐吧汇总栏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张统一 2400K 暖琥珀暗调建筑实景摄影图（public/images/suite-atelier.webp、public/images/suite-salon.webp、public/images/suite-concessions.webp），配 85% 不透明度 #0B090A 底部渐变暗角保障象牙白排版清晰度。片库卡片使用纯代码绘制原创几何电影海报 SVG，包间详情内置矢量声学平面图，电子入场券渲染确定性 21x21 SVG 二维码矩阵。

## 形状与圆角
- 圆角规范：包间建筑卡片、首屏视觉框与电子入场券采用 16px 圆角；时段按钮、影片海报框与餐吧卡片采用 12px 圆角；筛选胶囊、状态徽章与抽屉抓手条采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 包间、片库、餐吧与票券视图切换采用 180ms 透明度加 6px 纵向落位过渡，绝不依赖滚动监听隐藏内容。
- 时段胶囊、包间卡片、数量步进器与主暖铜按钮配备 120ms cubic-bezier(0.22, 1, 0.36, 1) 的 scale 0.98 按压回弹触感。
- 移动端预订汇总与包间平面图抽屉从底部滑入，叠加 240ms 磨砂遮罩淡入，支持 Escape 键与点击遮罩关闭。
- 当前选中包间与时段以暖琥珀细边微光（box-shadow 0 0 0 1px #D9A15B, 0 8px 24px rgba(217,161,91,0.14)）高亮呈现。
- 全部过渡与微弱脉冲均严格遵循 @media (prefers-reduced-motion: reduce)，自动降级为瞬时状态切换。

## 品牌语气
私密、具触感、克制奢华的精品礼宾体验——影厅声学与餐酒描述凝练准确，拒绝喧闹促销口吻。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/private-cinema-lounge-booking-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
