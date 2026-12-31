---
name: "3D 豪华双体帆船甲板配置器"
name_en: "3D Luxury Sailing Catamaran Configurator"
rounded: "full"
colors:
  pelagic_abyss: "#071422"
  deep_marina_slate: "#0D2134"
  aegean_horizon: "#12687C"
  champagne_brass: "#D4AF6A"
  alabaster_sail: "#F4F6F8"
  seafoam_mist: "#9BB6C4"
  teak_warmth: "#A67449"
typography:
  display_headings_shipyard_wordmark_vessel_designation_and_dossier_title: { family: "Cormorant Garamond", weights: [500, 600] }
  configurator_labels_tab_navigation_option_cards_and_body_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  maritime_telemetry_readouts_cruising_range_figures_kw_metrics_and_itemized_prices: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "满屏 100vw × 100dvh 交互式 3D 视口，悬浮建筑感玻璃浮层在桌面端内缩 20px（移动端 12px），右侧 356px 宽配置舱保留超过 70% 的无遮挡海景主舞台，卡片内部采用 12px/16px 节奏，移动端触控目标不小于 44px。"
radius: "利落的船舶建筑圆角：悬浮玻璃面板 16px，色板与套件卡片 12px，机位预设与氛围切换胶囊 999px。"
---

# 3D 豪华双体帆船甲板配置器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海渊蓝** `#071422` — 半透明暗夜玻璃 HUD 面板、顶部导航栏与规格书弹窗底层背景
- **深港岩蓝** `#0D2134` — 悬浮选项卡片、嵌套遥测胶囊与激活标签容器背景
- **爱琴海青** `#12687C` — 海洋次表面点缀、光伏自主续航遥测条填充与次级高亮
- **香槟黄铜** `#D4AF6A` — 核心奢华强调色，用于选中色块外环、总价高亮、机位指示与主 CTA 按钮
- **帆布雪白** `#F4F6F8` — 深海玻璃界面的高对比主文字与图标（WCAG AAA）
- **海雾银灰** `#9BB6C4` — 辅助说明标签、工程单位标注与发丝级分割线
- **暖柚木褐** `#A67449` — 甲板木质色块提示与内饰暖调点缀

## 字体排版
- **展示标题、船厂字标、船型代号与规格书主标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **配置器标签、分页导航、选项卡片与正文描述** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **航海遥测读数、续航里程数值、千瓦指标与分项价格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：满屏 100vw × 100dvh 交互式 3D 视口，悬浮建筑感玻璃浮层在桌面端内缩 20px（移动端 12px），右侧 356px 宽配置舱保留超过 70% 的无遮挡海景主舞台，卡片内部采用 12px/16px 节奏，移动端触控目标不小于 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 船舶建筑建模、自定义 GLSL 海洋与天空穹顶着色器、Canvas 合成的 PBR 材质贴图（柚木甲板条、帆布织纹、光伏电池阵列、船首编织网、橡木地板），搭配清晰的 Lucide 图标与内联 SVG 船厂罗盘徽章。零外部实拍图、零外部 HDRI/GLTF 文件、零第三方外链。

## 形状与圆角
- 圆角规范：利落的船舶建筑圆角：悬浮玻璃面板 16px，色板与套件卡片 12px，机位预设与氛围切换胶囊 999px。（规范档位：`full`）

## 动效语言
- 持续 60fps 的阳光海面 Gerstner 波浪着色器，驱动船体随海况产生柔和的物理阻尼垂荡、纵摇与横摇（切换至剖面沙龙视图或开启 prefers-reduced-motion 时平稳归正）。
- 主帆与前帆随表观风轻柔鼓胀与呼吸波动，并在全帆航行、缩帆巡航与锚泊收帆三种状态间平滑收放。
- 五个检视机位预设之间采用三次缓动轨道平滑飞行过渡，且在用户拖拽或滚轮缩放时立刻交还控制权。
- 剖面沙龙模式通过 520ms ease-out 的顶棚垂直升起与透明度渐隐动画，露出内部暖光照明的沙龙家具、厨房岛台、驾驶台与船体卧舱。
- 全面响应 prefers-reduced-motion，关闭持续海浪摇晃与帆面飘动，同时保留干脆即时的材质、机位与剖面状态切换。

## 品牌语气
建筑感海洋奢华风格：沉静、精准、有触感、兼具工程深度与阳光通透感，克制无浮夸，呈现扎实航海指标与透明造船定价。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-luxury-sailing-catamaran-deck-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
