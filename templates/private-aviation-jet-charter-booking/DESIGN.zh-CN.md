---
name: "私人航空公务机包机预订官网"
name_en: "Private Aviation Jet Charter Booking"
rounded: "sm"
colors:
  midnight_tarmac: "#07080B"
  hangar_charcoal: "#111318"
  cockpit_slate: "#181B23"
  fine_meridian_line: "#242834"
  highlighted_border: "#383F52"
  burnished_champagne_gold: "#D9B36C"
  stratosphere_azure: "#38BDF8"
  warm_ivory: "#F5F2EB"
  warm_pewter: "#9FA6B2"
  alert_amber: "#F59E0B"
typography:
  haute_editorial_serif_display_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  luxury_interface_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  icao_codes_mach_telemetry_charter_fares: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "宽裕的 1440px 最大宽度奢华编辑容器，桌面端水平内边距 28px（移动端 16px），1px #242834 纤细发丝带分隔各区块，桌面端 96px–120px 充沛纵向留白（移动端 60px），面板内填充 20px–28px。"
radius: "高定建筑级克制几何：卡片、按钮与地图控制台采用 2px–4px 精致微角；胶囊圆角仅谨慎用于紧凑 ICAO 航点标签与状态点。"
---

# 私人航空公务机包机预订官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜停机坪** `#07080B` — 全站暗黑曜石主背景
- **机库炭黑** `#111318` — 航线规划器、客舱平面图、空腿看板与抽屉浮起面板
- **驾驶舱岩灰** `#181B23` — 内凹仪表读数槽、输入控件与分区规格卡
- **经纬发丝线** `#242834` — 1px 编辑风细分隔线与建筑边框
- **激活边框线** `#383F52` — 悬停面板边框与高亮客舱蓝图轮廓
- **抛光香槟金** `#D9B36C` — 奢华编辑核心强调色、大圆航线弧线与主转化 CTA
- **平流层湛蓝** `#38BDF8` — 航电遥测次级色、直飞航程覆盖圈与轨道经纬点阵
- **暖象牙白** `#F5F2EB` — 高对比度展示衬线标题与等宽航电数值
- **暖锡灰** `#9FA6B2` — 克制优雅的正文文案与次级元数据（满足 WCAG AA）
- **告警琥珀** `#F59E0B` — 航线超出轻型机直飞航程时的技术经停提示色

## 字体排版
- **高定编辑衬线与展示标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **奢华界面与正文文案** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **ICAO 机场代码、马赫遥测与运价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：宽裕的 1440px 最大宽度奢华编辑容器，桌面端水平内边距 28px（移动端 16px），1px #242834 纤细发丝带分隔各区块，桌面端 96px–120px 充沛纵向留白（移动端 60px），面板内填充 20px–28px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制奢华航电视觉：首屏 HTML5 Canvas 2D 轨道经纬球仪、内联 SVG 点阵全球航程与航程圈地图、3 款原创虚构机型的建筑俯视 SVG 客舱座椅蓝图、极简 FBO 线稿与 Lucide 图标。零外部图片或真实机型轮廓。

## 形状与圆角
- 圆角规范：高定建筑级克制几何：卡片、按钮与地图控制台采用 2px–4px 精致微角；胶囊圆角仅谨慎用于紧凑 ICAO 航点标签与状态点。（规范档位：`sm`）

## 动效语言
- 首屏 HTML5 Canvas 以 60fps 沉稳渲染平流层湛蓝（#38BDF8）轨道经纬球仪，抛光香槟金（#D9B36C）大圆航线脉冲穿梭于私人 FBO 枢纽间。
- 航线规划器 SVG 在切换机场或机型时以 320ms cubic-bezier(0.22, 1, 0.36, 1) 平滑重绘大圆轨迹与直飞航程覆盖圈。
- 客舱座椅平面图在点击任意分区时以香槟金点亮轮廓并平滑切换规格档案。
- 所有区块默认可见、无 clip-path 隐藏陷阱，并在 prefers-reduced-motion 下提供清晰静态构图。

## 品牌语气
高定编辑质感、静谧权威、定制款待与航空工程精度并重；绝不喧哗浮夸，依托地道 ICAO 航空术语与严谨技术规格建立信赖。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/private-aviation-jet-charter-booking · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
