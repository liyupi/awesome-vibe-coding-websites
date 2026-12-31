---
name: "3D 奢华私人公务机客舱定制工作室"
name_en: "3D Luxury Private Jet Cabin Configurator"
rounded: "full"
colors:
  hangar_obsidian: "#090B0E"
  smoked_carbon: "#12161D"
  charcoal_hairline: "#252C37"
  champagne_gold: "#D4AF6A"
  sunset_amber: "#E89D56"
  ivory_linen: "#F3EFE6"
  pewter_mist: "#9BA3B0"
  altitude_teal: "#4DA3B8"
typography:
  display_serif_headings_airframe_titles: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  primary_interface_controls_editorial_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  aeronautical_telemetry_dimensions_coordinates_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "桌面端全出血 3D 工作室首屏铺满视口（min-h-[820px] / 100svh，内部浮层限宽 max-w-[1600px]）；后续区块居中置于 max-w-[1380px] 容器中，移动端左右内边距 24px、桌面端 48px，区块间保留 88px–112px 舒展纵向节奏；检查器卡片内部采用 16px–20px 内边距与 12px 材质网格间距。"
radius: "利落的建筑切角奢华质感：技术明细卡片与蓝图框架采用 2px–4px 微圆角，材质色卡瓦片与检查器面板采用 8px 圆角，仅紧凑型悬浮视角预设与灯光开关采用 9999px 全胶囊圆角。"
---

# 3D 奢华私人公务机客舱定制工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机库黑曜** `#090B0E` — 页面主背景画布与深邃 3D 机库空间环绕底色
- **烟熏碳灰** `#12161D` — 浮层参数检查器面板、工程蓝图边框与航程图卡片底色
- **炭丝描边** `#252C37` — 1px 建筑感细线边框、材质色卡外框与遥测表格分隔线
- **香槟流金** `#D4AF6A` — 核心奢华主强调色，用于首屏标题亮点、激活态控件、金属饰件读数与大圆航线主弧
- **落日琥珀** `#E89D56` — 节律照明辅助暖光强调色，用于首屏氛围微光、落日场景高亮与选中目的地航标
- **象牙亚麻** `#F3EFE6` — 高对比度正文排版与关键技术参数（在黑曜背景上达到 WCAG AAA 级对比度）
- **锡雾灰银** `#9BA3B0` — 次级技术标签、图注与未激活选项卡文字（符合 WCAG AA 对比度标准）
- **高空苍青** `#4DA3B8` — 日光平流层天空指示、客舱增压遥测以及直飞可达航程包线着色

## 字体排版
- **展示衬线标题与机型铭牌** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **主界面、交互控件与编辑正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **航空遥测、几何尺寸、坐标与报价** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端全出血 3D 工作室首屏铺满视口（min-h-[820px] / 100svh，内部浮层限宽 max-w-[1600px]）；后续区块居中置于 max-w-[1380px] 容器中，移动端左右内边距 24px、桌面端 48px，区块间保留 88px–112px 舒展纵向节奏；检查器卡片内部采用 16px–20px 内边距与 12px 材质网格间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL Three.js 3D 建筑几何建模、确定性离屏 CanvasTexture PBR 材质贴图（缝线头层皮革纹理、对花木皮、丝毛手工地毯编织、拉丝阳极氧化金属与柔和舷窗天空穹顶）、高精度 SVG 建筑级客舱平面蓝图以及纯代码绘制的球面投影世界航程图。零外部位图、零图库摄影、零外部 HDRI。

## 形状与圆角
- 圆角规范：利落的建筑切角奢华质感：技术明细卡片与蓝图框架采用 2px–4px 微圆角，材质色卡瓦片与检查器面板采用 8px 圆角，仅紧凑型悬浮视角预设与灯光开关采用 9999px 全胶囊圆角。（规范档位：`full`）

## 动效语言
- 3D 客舱分区视角预设采用 900ms 三次缓入缓出平滑插值过渡，一旦用户拖拽或滚轮缩放即刻释放回手动 OrbitControls。
- 节律照明场景在 requestAnimationFrame 循环内以 700ms 逐帧平滑交叉淡入淡出太阳 DirectionalLight 方位角、色温、顶棚灯槽 PointLight 暖度以及舷窗外天空穹顶着色器颜色。
- 全景椭圆形舷窗电致变色调光实时平滑过渡玻璃透明度（从 0.14 晶透至 0.92 深邃蓝黑隐私模式），并按比例同步衰减穿透舷窗的室外主光照度。
- 材质色卡切换在不重建网格或造成掉帧的前提下，平滑插值漫反射基色并替换程序化 CanvasTexture 凹凸与粗糙度贴图。
- 大圆直飞航线以 60fps 沿球面航迹样条驱动一枚香槟金发光航标脉冲点；在 prefers-reduced-motion 模式下所有动效平稳暂停或瞬态切换。

## 品牌语气
建筑感、克制的高级定制航空工艺气质：冷静权威的工程精度、真实的航空几何尺寸与材质溯源、深邃黑曜石与香槟金交织的低调奢华，杜绝浮夸营销口号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-luxury-private-jet-cabin-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
