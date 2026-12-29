---
name: "3D 电动水翼冲浪板发布与定制"
name_en: "3D Electric Hydrofoil Surfboard Launch"
rounded: "full"
colors:
  frosted_daylight_alabaster: "#F2F4F7"
  pure_studio_glass: "#FFFFFF"
  anodized_silver_mist: "#E4E8EE"
  carbon_graphite_ink: "#111418"
  technical_titanium_slate: "#535C68"
  signal_aviation_orange: "#F04E23"
  pelagic_caustic_teal: "#0B7490"
  stark_grid_rule: "#CDD4DE"
typography:
  industrial_product_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_configurator_labels: { family: "Inter", weights: [400, 500, 600] }
  speed_range_wing_telemetry_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大宽度 1380px 的居中极简网格产品页，移动端 20px / 桌面端 40px 外边距，模块间以锐利 1px #CDD4DE 建筑细线分隔，并在 1440x900 首屏即刻完整装框呈现 3D 水翼板配置器。"
radius: "精密硬件几何语言：配置卡、遥测仪表与参数框采用 4px 圆角；磨砂玻璃 HUD 徽章与按钮采用 6px 圆角；9999px 全圆仅用于紧凑型舞台视角胶囊与状态指示点。"
---

# 3D 电动水翼冲浪板发布与定制 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂日光雪花白** `#F2F4F7` — 主日光画布、新品发布图页与通透留白基底
- **纯净玻璃白** `#FFFFFF` — 半透明磨砂 HUD 遥测浮层（配背景模糊）与参数规格卡片
- **阳极银雾灰** `#E4E8EE` — 次级工程面板、分段开关轨道与蓝图画框底色
- **碳石墨深黑** `#111418` — 主文字排印、深色推进系统工程展带与碳纤编织高对比底色
- **工程钛岩灰** `#535C68` — 次级说明文字、水动力学坐标轴刻度与单位标注
- **信号航空橙** `#F04E23` — 工业主行动按钮、激活极速/水翼遥测高亮与高可视度装饰边线
- **远洋焦散青** `#0B7490` — 水面焦散折射光泽、电池续航遥测仪表环与升力曲线强调色
- **极简细线灰** `#CDD4DE` — 1px 结构网格边框，界定模块、参数表与磨砂 HUD 边缘

## 字体排版
- **工业产品展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与配置器标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **极速、续航、翼展遥测与报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大宽度 1380px 的居中极简网格产品页，移动端 20px / 桌面端 40px 外边距，模块间以锐利 1px #CDD4DE 建筑细线分隔，并在 1440x900 首屏即刻完整装框呈现 3D 水翼板配置器。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码原生绘制的工业视觉：基于 Three.js 实时渲染悬浮于程序化焦散水波上的 3D 碳纤维电动水翼板（配 CanvasTexture 3K 碳纤编织 PBR 贴图），结合精密内联 SVG 水动力剖面图、升阻极曲线图、代码绘制无线 OLED 油门手柄模拟器与 Lucide 图标，零外部位图。

## 形状与圆角
- 圆角规范：精密硬件几何语言：配置卡、遥测仪表与参数框采用 4px 圆角；磨砂玻璃 HUD 徽章与按钮采用 6px 圆角；9999px 全圆仅用于紧凑型舞台视角胶囊与状态指示点。（规范档位：`full`）

## 动效语言
- Three.js 焦散水波平面保持持续起伏形变，在静态浮水模式下呈现拟真浮力轻晃；切换至水翼飞航模式时以 650ms 三次缓出平稳抬升至离水飞行高度并驱动涵道叶轮高速旋转。
- Three.js 视角预设采用 600ms 平滑插值切换，内置专属「水下水翼视角」，可优雅潜入半透明水面之下近距离检视后掠碳纤维主翼。
- 每当切换板体容积、水翼翼展或电池容量时，SVG 遥测仪表弧线与 tabular-nums 等宽读数在 240ms 内平滑插值刷新。
- 无线手控油门模拟器的 OLED 屏幕随扳机拖动瞬时响应刷新；在 prefers-reduced-motion 下优雅降级为静止水面与瞬时状态切换。

## 品牌语气
精密海洋工程感、清澈日光通透度、富有触感的工业笃定感，以及扎实的水动力学实测数字，拒绝浮夸修辞。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-electric-hydrofoil-surfboard-launch · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
