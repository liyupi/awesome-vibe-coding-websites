---
name: "深红天鹅绒私人爵士沙龙官网"
name_en: "Velvet Luxury Private Club Site"
rounded: "full"
colors:
  deep_cabernet_velvet: "#140A0E"
  plush_plum_velvet: "#231118"
  burnished_rose_brass: "#D6A77A"
  warm_silk_ivory: "#F6EFEA"
  crushed_wine_sheen: "#3A1B27"
  antique_blush_linen: "#C9B3BA"
  muted_champagne_border: "#4A2833"
  deep_oxblood_inset: "#1B0D13"
typography:
  high_contrast_parlor_display_serif: { family: "Playfair Display", weights: [400, 500, 600, 700] }
  italic_sleeve_notes_salon_subheads: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  concierge_ui_acoustic_telemetry: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 居中容器内铺展从容私人会所节律，配丰沛深暗留白、28px–40px 绒感卡片内边距、利落 1px 幽暗香槟边框以及 80px–104px 桌面端纵向节律（390px 移动端 48px）。"
radius: "克制考究的软包裁制语言：利落 4px 黄铜饰角沙龙铭牌、柔润 14px 天鹅绒雅室面板、9999px 正圆黑胶唱片与黄铜声学徽章。"
---

# 深红天鹅绒私人爵士沙龙官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深赤霞珠天鹅绒** `#140A0E` — 主夜间暗调揉绒画布，奠定丰腴私密氛围与深邃空间质感
- **绒感深梅紫** `#231118` — 抬升软包沙龙面板、唱盘展柜底座、座次预订工作台与页脚底面
- **做旧玫瑰黄铜** `#D6A77A` — 标志性奢华极细框线、唱盘金属部件、激活卡座描边与主行动按钮填充（配 #140A0E 深字达 WCAG AAA 对比）
- **暖丝象牙白** `#F6EFEA` — 温润高对比衬线展示标题、核心正文与声学读数（在 #140A0E 与 #231118 上达 WCAG AAA）
- **揉绒酒红柔光** `#3A1B27` — 随指针轻移的定向天鹅绒绒面光晕渐变与卡片悬停柔和光泽
- **复古蔷薇亚麻** `#C9B3BA` — 清晰易读的次级策展正文、黑胶封套手记与座次说明（在 #140A0E 与 #231118 上达 WCAG AA+）
- **幽暗香槟细线** `#4A2833` — 精致沙龙护墙板细线、平面图分隔线与克制表单描边
- **深牛血凹槽** `#1B0D13` — 下沉声学平面图画台、试听音轨托盘与唱臂底座凹槽

## 字体排版
- **高对比沙龙展示衬线体** — Playfair Display（OFL），字重 400/500/600/700。请自托管字体文件。
- **黑胶手记与沙龙斜体衬线体** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **礼宾界面与声学遥测体** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器内铺展从容私人会所节律，配丰沛深暗留白、28px–40px 绒感卡片内边距、利落 1px 幽暗香槟边框以及 80px–104px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的天鹅绒奢华艺术视觉：带指针定向光晕的揉绒微颗粒 CSS/SVG 材质面、配可摆动玫瑰黄铜唱臂的定制内联 SVG 模拟黑胶唱盘、含 6 处声学卡座的交互式建筑 SVG 沙龙平面图、4 幅私密雅室 SVG 空间小品与 3 幅天鹅绒设计语法图解——零外部照片或付费位图生成。

## 形状与圆角
- 圆角规范：克制考究的软包裁制语言：利落 4px 黄铜饰角沙龙铭牌、柔润 14px 天鹅绒雅室面板、9999px 正圆黑胶唱片与黄铜声学徽章。（规范档位：`full`）

## 动效语言
- 丝滑的指针追踪天鹅绒绒面径向柔光，在首屏与沙龙卡片上平滑插值（lerp）游移，在 prefers-reduced-motion 下静谧收敛为柔和定向氛围光。
- 内联 SVG 黑胶唱片沉稳呈现 33⅓ RPM 旋转柔光，试听和弦时伴随 500ms 唱臂平滑落针与细腻谐波 VU 律动。
- 每当访客开启沙龙音频或试听夜间黑胶压片时，通过 Web Audio API 奏响醇厚温润的爵士七/九和弦（低通滤波绒感电钢音色）。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并优雅尊重 prefers-reduced-motion。

## 品牌语气
静谧、丰腴、富有绒面触感且从容不迫——立足模拟黑胶温润声底、天鹅绒声学吸音、玫瑰黄铜工艺与烛光待客之道，严禁出现任何公历年份或带日期的活动排期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/velvet-luxury-private-club-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
