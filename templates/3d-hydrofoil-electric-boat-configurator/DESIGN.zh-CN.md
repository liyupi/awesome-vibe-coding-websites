---
name: "3D 水翼电动游艇配置器"
name_en: "3D Hydrofoil Electric Boat Configurator"
rounded: "full"
colors:
  abyssal_marine_midnight: "#06111B"
  hull_carbon_slate: "#0E1D2C"
  warm_sailcloth_ivory: "#F3EEE5"
  sunlit_teak_brass: "#C99A5B"
  hydrofoil_seafoam_cyan: "#2DD4BF"
  cavitation_coral: "#EA7652"
  mist_horizon_slate: "#8FA6BC"
typography:
  display_serif_headings_vessel_designation_luxury_commissioning_sheet_title: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  primary_ui_navigation_configurator_controls_editorial_engineering_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  knot_readouts_drag_kn_telemetry_kwh_nm_figures_ride_height_gauges_itemized_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "顶部全幅工作室视口（100svh，桌面端最小高度 760px，外围 HUD 留白 20px），衔接 1280px 最大宽度工程内容区块，桌面端上下内边距 96px，移动端 56px。"
radius: "精密航海几何圆角：技术徽章与图表采用 2px–4px 微倒角，悬浮工作室 HUD 面板与色板控件采用 10px–12px，机位预设与节流阀档位采用 999px 胶囊圆角。"
---

# 3D 水翼电动游艇配置器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深渊海夜蓝** `#06111B` — 主页面底色、深海画布背景与暗色工程展示区块
- **碳纤船壳岩灰** `#0E1D2C` — 悬浮遥测面板、配置坞站表面与细线卡片填充
- **暖帆象牙白** `#F3EEE5` — 主展示标题、高对比度界面文字与清晰仪表数字
- **晴日柚木黄铜** `#C99A5B` — 奢华金属点缀、选中配置高亮与暖调航海边框
- **水翼海沫青** `#2DD4BF` — 实时水翼起飞激活状态、能效遥测曲线与起飞徽章
- **空化警戒珊瑚** `#EA7652` — 16 节起飞阈值标线、排水阻力警示曲线与峰值提示
- **雾海天际灰蓝** `#8FA6BC` — 次级工程标注、坐标轴刻度、细边框与元数据

## 字体排版
- **展示衬线标题、船型名称与定制建造单抬头** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **主界面导航、配置器控件与工程说明正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **航速节数、阻力 kN 遥测、kWh/nm 耗电、离水高度与分项报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：顶部全幅工作室视口（100svh，桌面端最小高度 760px，外围 HUD 留白 20px），衔接 1280px 最大宽度工程内容区块，桌面端上下内边距 96px，移动端 56px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 航海器几何建模 + CanvasTexture PBR 贴图 + 精密 SVG 水动力图表与船舶蓝图，零外部图片或 CDN 资源。精雕放样双折角船体、带黑缝柚木前甲板、无框环抱挡风玻璃、双驾驶靠枕座与 U 型船尾日光浴软垫、碳纤维驾驶台、水下前后碳纤维 T 型水翼与直驱电动轮缘吊舱推进器、三态碳纤维遮阳棚，以及 16 节起飞后骤减的 V 形尾流与船首浪花。

## 形状与圆角
- 圆角规范：精密航海几何圆角：技术徽章与图表采用 2px–4px 微倒角，悬浮工作室 HUD 面板与色板控件采用 10px–12px，机位预设与节流阀档位采用 999px 胶囊圆角。（规范档位：`full`）

## 动效语言
- 持续 60fps 运行的程序化海浪网格，融合多向 Gerstner 风格波浪叠加、金色日照高光闪烁与流动水下青蓝透光渐变。
- 由 0–32 节节流阀驱动的物理姿态包线：0–11 节轻缓浮力摇曳，12–15.5 节船首渐仰（+5.5°）伴尾流积聚，超过 16 节沿水下碳纤维 T 型水翼平稳抬升至 +0.78 m 离水高度，纵倾回稳至 +0.8°，尾流泡沫收缩 80% 且襟翼可见偏转。
- 四个机位预设（侧后追拍、水下水翼视角、驾驶甲板、顶视俯瞰）采用 0.85s 阻尼三次贝塞尔平滑插值，并与拖拽环绕及滚轮缩放自然衔接。
- 严格遵循 prefers-reduced-motion：默认定格涌浪波纹（保留静态晴日海面与拖动节流阀即时离水高度响应），并提供显眼的「海浪动/静」切换开关。

## 品牌语气
建筑感、精密航海工程与沉静地中海奢华——克制扎实的工程表达，零浮夸套话，零公历日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-hydrofoil-electric-boat-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
