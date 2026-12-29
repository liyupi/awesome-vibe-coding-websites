---
name: "定制电动帆船游艇建造器"
name_en: "Bespoke Electric Sailboat Yacht Builder"
rounded: "full"
colors:
  sea_mist_alabaster: "#EFF4F7"
  optical_frost: "#FFFFFF"
  deep_fjord_navy: "#0C2233"
  maritime_teal: "#0E7C86"
  solar_amber: "#E08E26"
  driftwood_mist: "#D7E2E8"
  slate_harbor: "#425A6B"
typography:
  architectural_naval_display_section_headings: { family: "Outfit", weights: [400, 500, 600, 700] }
  configurator_controls_prose_navigation: { family: "Inter", weights: [400, 500, 600, 700] }
  knots_kwh_telemetry_dimensions_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的航海蓝图 8px 基准网格：内容容器最大宽度 1360px，移动端水平边距 20px、桌面端 48px；首屏下方各区块保持 92px 垂直间距；纤薄半透明 HUD 面板紧贴视口外缘，让 3D 游艇与动态海面享有最大无遮挡画面。"
radius: "流畅船体整流圆角：悬浮光学磨砂配置面板与蓝图卡 18px，漆面色卡与参数卡 12px，视角预设、海况光照与主 CTA 采用 9999px 全圆胶囊。"
---

# 定制电动帆船游艇建造器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **海雾雪花白** `#EFF4F7` — 清澈海岸磨砂日光页面画布与浅色内容区块底色
- **光学磨砂白** `#FFFFFF` — 半透明玻璃态配置器 HUD 卡片（76% 不透明度，18px 背景模糊）与蓝图容器
- **深峡湾海军蓝** `#0C2233` — 主展示标题、高对比电驱遥测工程区块底色与深海墨色文字
- **航海青碧** `#0E7C86` — 主交互 CTA、激活视角/漆面胶囊、水动力回收遥测与水线高光
- **光伏琥珀金** `#E08E26` — 光伏硬顶发电功率读数、海岸落日光照徽章与洁净能源曲线强调色
- **浮木浅雾灰** `#D7E2E8` — 建筑级细描边、蓝图底格线与卡片框架
- **港湾板岩灰** `#425A6B` — 正文、船舶参数标注与次级单位标签（满足 WCAG AA 对比度）

## 字体排版
- **建筑海事主标与区块标题** — Outfit（OFL），字重 400/500/600/700。请自托管字体文件。
- **配置器控件、正文与导航** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **航速节数、kWh 遥测、尺寸与报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：利落的航海蓝图 8px 基准网格：内容容器最大宽度 1360px，移动端水平边距 20px、桌面端 48px；首屏下方各区块保持 92px 垂直间距；纤薄半透明 HUD 面板紧贴视口外缘，让 3D 游艇与动态海面享有最大无遮挡画面。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创程序化 Three.js 船舶放样建模、自定义 GLSL Gerstner 海洋着色器、CanvasTexture 甲板铺木（柚木、漂白白蜡木、石墨海事软木）与单晶硅光伏棚格纹、程序化北欧木作沙龙内饰、RoomEnvironment 海岸环境反射及内联 SVG 船舶工程线图。零外部照片与零 CDN 链接。

## 形状与圆角
- 圆角规范：流畅船体整流圆角：悬浮光学磨砂配置面板与蓝图卡 18px，漆面色卡与参数卡 12px，视角预设、海况光照与主 CTA 采用 9999px 全圆胶囊。（规范档位：`full`）

## 动效语言
- 持续 60fps GLSL Gerstner 海浪位移与菲涅尔波光反射，同步驱动柔和真实的浮力纵摇与横摇（0.28 Hz 垂荡 + 0.19 Hz 横摇）。
- 650ms cubic-out 相机平滑飞行过渡，在全景环绕、舵台甲板、船舱剖视与水下龙骨吊舱四大视角间自然切换，并支持完整指针/触控 OrbitControls 交互。
- 动态 3D 船舱剖视展开（550ms ease-out）：流线船舱顶盖与前甲板舱口平滑上浮 +1.9m 并柔和淡化为半透线框虚影，完整露出白蜡木沙龙、餐桌、船首 V 型卧铺、发光舱底 LiFePO4 电池组与水下电驱吊舱。
- 顺滑的船帆状态切换（满帆鼓风曲面 vs 锚泊卷帆）、光伏硬顶棚显隐，以及 450ms 光照切换（北欧正午、黄金海岸落日、港湾静谧暮光——同步点亮暖光驾驶舱礼宾灯与红绿航行灯）。
- 全面遵守 prefers-reduced-motion：暂停持续海浪漂移与船体摇摆至宁静镜面海景定格，同时完整保留即时视角预设、船舱剖视切换与材质定制。

## 品牌语气
斯堪的纳维亚海事工程美学——宁静、精准、沐光、适航可靠，以真实船舶数据立信，摒弃浮夸奢华套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bespoke-electric-sailboat-yacht-builder · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
