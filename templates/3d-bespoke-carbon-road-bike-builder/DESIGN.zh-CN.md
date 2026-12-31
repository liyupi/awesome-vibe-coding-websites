---
name: "3D 定制碳纤维公路车工坊"
name_en: "3D Bespoke Carbon Road Bike Builder"
rounded: "full"
colors:
  void_obsidian: "#07080B"
  brushed_carbon_slate: "#111319"
  machined_titanium: "#232734"
  alpine_crimson: "#D9382E"
  champagne_titanium: "#C8A878"
  chameleon_pearl_mist: "#7BA8B8"
  ceramic_ivory: "#F4F2ED"
  graphite_ash: "#9CA3B2"
typography:
  display_headings_studio_wordmark_and_hero_weight_figure: { family: "Syne", weights: [600, 700, 800] }
  ui_controls_component_descriptions_and_configuration_tabs: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_engineering_metrics_gram_weights_cda_prices_and_geometry_mm_values: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端采用全视口 100dvh 工坊舞台，右侧固定 410px 工程配置轨道（内部留白 20px、卡片间距 12px、1px 钛灰细线分割），画布悬浮胶囊距离边缘留白 20px。移动端（<1024px）采用纵向分层结构，上方 50dvh 为可交互 3D 舞台，下方为流畅可滚配置面板，两侧边距 16px 且所有触控目标 >=44px。"
radius: "精密倒角工业质感：规格徽章与输入框 4px，配件卡片与遥测图表 10px，画布悬浮镜头预设与音效按钮采用 999px 全圆胶囊。"
---

# 3D 定制碳纤维公路车工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空曜石** `#07080B` — 主 3D 展示舞台底色与整体应用背景
- **拉丝碳灰** `#111319` — 右侧配置轨道表面、工程遥测卡片与悬浮镜头停靠栏
- **精加工钛框** `#232734` — 1px 极细分割线、未激活选项描边与网格基准线
- **阿尔卑斯绯红** `#D9382E` — 意式赛级工坊主强调色，用于主 CTA 按钮、风洞收益曲线、卡钳活塞高亮及激活状态指示
- **香槟钛金** `#C8A878` — 奢华金属辅强调色，用于 UCI 限重标线、当前标签下划线、工坊遥测标注与几何拟合目标点
- **幻彩珠光雾** `#7BA8B8` — 舞台轮廓反射冷光点缀与风洞基准对照曲线
- **陶瓷象牙白** `#F4F2ED` — 主展示标题、核心重量/报价数字与激活态文字（高对比度）
- **石墨冷灰** `#9CA3B2` — 次级工程标签、图表刻度与配件参数说明（符合 WCAG AA 对比度）

## 字体排版
- **展示标题、工坊标识与核心克重数字** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **界面控件、配件说明与配置标签页** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽工程指标、克重、CdA 风阻面积、售价与几何毫米数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端采用全视口 100dvh 工坊舞台，右侧固定 410px 工程配置轨道（内部留白 20px、卡片间距 12px、1px 钛灰细线分割），画布悬浮胶囊距离边缘留白 20px。移动端（<1024px）采用纵向分层结构，上方 50dvh 为可交互 3D 舞台，下方为流畅可滚配置面板，两侧边距 16px 且所有触控目标 >=44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 机械几何体、高分辨率程序化 CanvasTexture PBR 贴图（UD/1K 编织碳纹、珠光变色清漆微闪、拉丝钛金属、打孔把带、胎面橡胶纹理、精车不锈钢碟片与径向暗影展示地板）、精密参数化 2D SVG 几何蓝图与风洞图表，以及 Lucide 矢量图标。零外部图片、零远程 HDRI。

## 形状与圆角
- 圆角规范：精密倒角工业质感：规格徽章与输入框 4px，配件卡片与遥测图表 10px，画布悬浮镜头预设与音效按钮采用 999px 全圆胶囊。（规范档位：`full`）

## 动效语言
- 切换「三维主视」「传动侧视」「一体把组」「精密传动」与「爆炸拆解」5 个镜头预设时，以 0.85s 三次缓动平滑插值相机坐标与 OrbitControls 焦点
- 支持连续平滑的爆炸装配视图插值，沿真实机械装配轴线将前后轮组、碟刹盘片、一体把组、座管坐垫、曲柄牙盘与飞轮同步外移，并联动显示无遮挡的 3D 投影规格标牌
- 真实后轮空转物理衰减动画，同步驱动飞轮与链条传动，并耦合 Web Audio 54 响棘轮花鼓咔嗒声频
- 切换硬件选项时，整车克重、风洞省瓦值与分项总价采用流畅的等宽数字过渡
- 完整响应 prefers-reduced-motion，关闭闲置镜头微漂移并将镜头/爆炸切换缩短为利落直达状态

## 品牌语气
建筑感、精密工程、克制奢华——将意式工坊手工质感与风洞遥测工程美学融为一体，杜绝浮夸营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-bespoke-carbon-road-bike-builder · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
