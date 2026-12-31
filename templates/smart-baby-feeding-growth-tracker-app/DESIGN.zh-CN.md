---
name: "智能宝宝喂养与成长曲线追踪应用"
name_en: "Baby Feeding & Growth Tracker App"
rounded: "full"
colors:
  oatmeal_cotton_paper: "#FBF8F3"
  tactile_cream_surface: "#FFFFFF"
  warm_biscuit_well: "#F2ECE1"
  espresso_bark_ink: "#251E1A"
  warm_walnut_muted: "#6B5E55"
  honey_apricot_amber: "#D97736"
  twilight_slate_indigo: "#3D527A"
  meadow_sage_green: "#4A8268"
  soft_parchment_border: "#E6DDD0"
typography:
  warm_journal_display_view_headings: { family: "Lora", weights: [500, 600] }
  app_controls_cards_parent_notes: { family: "DM Sans", weights: [400, 500, 600, 700] }
  live_timers_clock_numerals_volumes_growth_measurements: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "三断点真响应式移动优先工作区，零假手机框：移动端（<768px）16px 边距、12px-16px 卡片间距使一键计时坞与 24 小时节律环同屏可见，>=48px 触控热区配底部 88px 留白；平板端（768px-1199px）自适应左栏配 24px 边距；桌面端（>=1200px）固定 252px 左侧导航栏加居中 max-w-6xl 12 栏 Bento 工作区。"
radius: "柔和有机手账圆角体系：主时钟/成长图卡与移动端抽屉 24px（rounded-3xl），一键触感计时磁贴与指标卡 18px（rounded-2xl），分段控件与输入框 12px（rounded-xl），筛选胶囊、时钟圆弧端帽与状态徽章 9999px（rounded-full）。"
---

# 智能宝宝喂养与成长曲线追踪应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **燕麦棉纸底** `#FBF8F3` — 铺满视口的主画布背景，具备如细腻棉质信纸般的温和低眩光阅读质感。
- **触感奶油纸卡** `#FFFFFF` — 带有 1px 羊皮纸描边与细腻 2px 底部纸卡压唇阴影的立体卡片表面。
- **暖饼浅槽** `#F2ECE1` — 内凹计时器槽位、24 小时节律表盘轨道底环、分段切换托盘与轻量表头衬底。
- **浓缩咖啡墨** `#251E1A` — 主衬线展示标题、实时计时器数字与核心正文（WCAG AAA 级对比度）。
- **暖胡桃灰** `#6B5E55` — 次级标签、时钟整点数字、成长曲线坐标轴与温和辅助说明（WCAG AA 达标）。
- **蜂蜜杏仁橙** `#D97736` — 主暖色标志强调色，代表 24 小时节律环上的亲喂/瓶喂弧段与喂养计时按钮。
- **暮色静谧靛** `#3D527A` — 首屏第二标志强色，代表 24 小时节律环上的夜间睡眠/日间小睡弧段与睡眠计时器。
- **牧草鼠尾草绿** `#4A8268` — 生命力强调色，代表尿布标记点、SVG 婴幼儿成长百分位曲线与健康周增重提示。
- **柔羊皮纸细边** `#E6DDD0` — 精细卡片描边、触感按钮边界与图表参考网格线。

## 字体排版
- **温润手账展示与视图主标题** — Lora（OFL），字重 500/600。请自托管字体文件。
- **应用控件、卡片与育儿备注** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **实时计时器、时钟刻度、奶量与成长数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：三断点真响应式移动优先工作区，零假手机框：移动端（<768px）16px 边距、12px-16px 卡片间距使一键计时坞与 24 小时节律环同屏可见，>=48px 触控热区配底部 88px 留白；平板端（768px-1199px）自适应左栏配 24px 边距；桌面端（>=1200px）固定 252px 左侧导航栏加居中 max-w-6xl 12 栏 Bento 工作区。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 锐利代码绘制 SVG 可视化与 Lucide 图标，零外部位图：核心为交互式 24 小时环形 SVG 每日节律表盘（>=12px 整点刻度、睡眠/喂养/尿布三轨与中心读数），辅以 15th/50th/85th 柔和区间 SVG 婴幼儿成长百分位曲线图与极简新月嫩叶品牌徽标。

## 形状与圆角
- 圆角规范：柔和有机手账圆角体系：主时钟/成长图卡与移动端抽屉 24px（rounded-3xl），一键触感计时磁贴与指标卡 18px（rounded-2xl），分段控件与输入框 12px（rounded-xl），筛选胶囊、时钟圆弧端帽与状态徽章 9999px（rounded-full）。（规范档位：`full`）

## 动效语言
- 物理按压触感回弹：一键计时磁贴与分段按钮按下时以 110ms ease-out 下压 1.5px 并收拢 2px 底阴影唇，配可选轻柔 Web Audio 触感音。
- 24 小时节律时钟环：筛选图例或新增记录时，弧段透明度与聚焦高亮环以 280ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑过渡。
- 实时计时呼吸光晕：亲喂（#D97736）或小睡（#3D527A）运行中同心光环以 2.2s 轻缓呼吸，MM:SS 等宽读数按秒递进。
- SVG 成长曲线切换：在体重、身长与头围指标间切换时，数据节点与聚焦读数以 260ms ease-out 平滑过渡。
- 减弱动效兼容：全部呼吸光晕、抽屉上滑与曲线过渡均包裹 @media (prefers-reduced-motion: reduce)，零眩晕即时切换。

## 品牌语气
温润、舒缓、富有触感、温柔安心且一目了然——宛如一本精细印制的棉麻育儿手账，融入安静克制的现代数据可视化。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/smart-baby-feeding-growth-tracker-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
