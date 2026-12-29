---
name: "3D 奢华双体帆船甲板探索与包船官网"
name_en: "3D Luxury Yacht Charter Deck Explorer"
rounded: "full"
colors:
  riviera_porcelain_mist: "#F6F7F9"
  aegean_cerulean_sea: "#0B6E99"
  shallow_turquoise_reef: "#22B8CF"
  sunlit_teak_gold: "#C4924A"
  golden_hour_apricot: "#F08A4B"
  abyssal_navy_ink: "#0F1E2E"
  frosted_glass_veil: "#FFFFFF"
  limestone_slate: "#55677B"
typography:
  runway_editorial_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  navigation_cards_charter_configurator_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  naval_dimensions_coordinates_rates_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全宽无缝 3D 双体帆船探索首屏（桌面端 92vh 且最小高度 680px；移动端 78vh 且最小高度 560px），平滑过渡至 1280px 最大宽度编辑版块，桌面端 96px–128px 纵向留白、移动端 48px–64px 间距，磨砂卡片内边距 24px–32px。"
radius: "9999px 磨砂悬浮控制胶囊、热点标点与主行动按钮；20px–24px 半透明磨砂日光玻璃档案卡与费用账单；12px 蓝图房间标签与配置器选项块。"
---

# 3D 奢华双体帆船甲板探索与包船官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **里维埃拉瓷雾** `#F6F7F9` — 主体磨砂日光编辑页面底色，营造通透画廊呼吸空间
- **爱琴海蔚蓝** `#0B6E99` — 深邃阳光地中海海浪波谷、航海轨迹线与核心品牌锚点色
- **浅礁松石青** `#22B8CF` — 日光浅海散射光晕、激活态 3D 热点光环与交互 SVG 甲板平面高亮色
- **暖日柚木金** `#C4924A` — 温润航海柚木甲板铺装、香槟黄铜五金与编辑级发丝装饰线
- **黄金日落杏** `#F08A4B` — 日落天穹地平线辉光、暖色斜射夕阳光照与光照切换强调色
- **深渊海军墨** `#0F1E2E` — 雕塑感 Cormorant Garamond 编辑标题、船体水线饰条、蓝图线条与主按钮底色
- **磨砂玻璃纱** `#FFFFFF` — 78%–86% 不透明度叠加背景模糊的半透明 HUD 玻璃面板、洁白玻璃钢双体船壳与鼓风白帆
- **石灰岩板灰** `#55677B` — 克制编辑正文、船舶建筑参数标注与辅助经纬度坐标文字

## 字体排版
- **高定画册展示衬线** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **导航、卡片与包船配置无衬线** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **船体尺寸、经纬坐标与费率等宽字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全宽无缝 3D 双体帆船探索首屏（桌面端 92vh 且最小高度 680px；移动端 78vh 且最小高度 560px），平滑过渡至 1280px 最大宽度编辑版块，桌面端 96px–128px 纵向留白、移动端 48px–64px 间距，磨砂卡片内边距 24px–32px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创浏览器本地图形：程序化 Three.js 多体帆船几何、自定义 CanvasTexture 柚木甲板与编织蹦床网、程序化 PMREM 天海反射、GLSL 蔚蓝海浪与天穹着色器、精密内联 SVG 侧视剖面与三层甲板平面蓝图，以及动态 SVG 地中海海岸航线图谱；零外部素材下载。

## 形状与圆角
- 圆角规范：9999px 磨砂悬浮控制胶囊、热点标点与主行动按钮；20px–24px 半透明磨砂日光玻璃档案卡与费用账单；12px 蓝图房间标签与配置器选项块。（规范档位：`full`）

## 动效语言
- 持续 60fps Three.js GLSL 地中海海浪模拟，耦合柔和双体船体浮力纵摇/横摇与碳纤帆骨风帆织物微幅起伏（遵循 prefers-reduced-motion）。
- 点击 4 个 3D 甲板热点（飞桥甲板、主卧套房、船尾客厅、接驳艇舱）或由 2D 蓝图跳转时，执行 850ms 三次方阻尼镜头飞掠，并同步降下船尾液压亲水平台。
- 900ms 连续环境光照渐变，在地中海正午与黄金日落模式间丝滑切换并自动点亮船舱与飞桥暖琥珀建筑灯带。
- 甲板蓝图切换 260ms 柔和磨砂过渡，航线切换触发 SVG stroke-dashoffset 轨迹绘制，配置器控件带细腻微按压反馈。

## 品牌语气
阳光里维埃拉编辑克制美学：清澈瓷白空气感、澄澈爱琴海蔚蓝水面、温润柚木与香槟黄铜点缀、高定衬线排版与从容笃定的私人礼宾待客之道。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
