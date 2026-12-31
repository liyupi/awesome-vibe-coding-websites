---
name: "3D 复古咖啡赛车电动摩托定制工作室"
name_en: "3D Cafe Racer Electric Moto Studio"
rounded: "full"
colors:
  obsidian_studio_void: "#07080B"
  anodized_slate_glass: "#11141B"
  machined_graphite_hairline: "#1E2430"
  porcelain_chalk: "#F3F1EC"
  brushed_titanium: "#9BA3B4"
  anodized_billet_gold: "#D4A553"
  high_voltage_teal: "#38D4C7"
  thermal_brake_ember: "#E85D3F"
typography:
  display_headings_and_model_designation: { family: "Syne", weights: [600, 700, 800] }
  body_copy_ui_controls_and_specification_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  engineering_telemetry_rpm_torque_figures_and_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口锚定式建筑布局：顶部 56px 纤薄工坊导航栏，全屏交互式 3D 画布（桌面端 100vw × 100vh，右侧 372px 可折叠配置栏四周留白 16px，左下角悬浮遥测 HUD 距边缘 16px；移动端 < 768px 纵向堆叠，顶部 52vh 3D 视口、中间紧凑遥测条、下方标签配置区，内边距 16px 且触控目标 >= 44px）。"
radius: "精密数控几何圆角：外层停靠卡片 14px，控件分组与色板 10px，工程徽章与滑块 6px，相机视角胶囊 999px。"
---

# 3D 复古咖啡赛车电动摩托定制工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗房曜石底** `#07080B` — 主全屏视口背景与 WebGL 影棚弧形无影墙底色
- **阳极板岩玻璃** `#11141B` — 半透明配置停靠栏、遥测面板与悬浮工作室 HUD 表面
- **切削石墨细线** `#1E2430` — 1px 精密面板边框、图表网格线与克制的分隔细线
- **陶瓷白粉** `#F3F1EC` — 主展示标题、选中项文字与高对比度核心指标数值
- **拉丝钛灰** `#9BA3B4` — 次级标签、工程单位、图表坐标轴与规格说明文案
- **阳极铝坯金** `#D4A553` — 呼应倒置金色前叉的品牌金属主强调色、激活标签、功率曲线与主操作按钮
- **高压电光青** `#38D4C7` — X 光透视母排能量辉光、实时电芯遥测与平直电动扭矩曲线
- **制动热炽橙** `#E85D3F` — 高油门测功机红线提示、卡钳高亮与峰值动能回收指示

## 字体排版
- **展示标题与车型代号** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **正文、界面控件与规格说明** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **工程遥测、转速扭矩读数与报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口锚定式建筑布局：顶部 56px 纤薄工坊导航栏，全屏交互式 3D 画布（桌面端 100vw × 100vh，右侧 372px 可折叠配置栏四周留白 16px，左下角悬浮遥测 HUD 距边缘 16px；移动端 < 768px 纵向堆叠，顶部 52vh 3D 视口、中间紧凑遥测条、下方标签配置区，内边距 16px 且触控目标 >= 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化博物馆级 Three.js 3D 建筑感电动咖啡赛车雕塑与离屏 Canvas PBR 贴图，置于暗调画廊旋转展台之上：轴距约 1.44 单位，17 英寸 36 根交叉辐条轮毂与可换胎纹轮胎、低趴水滴油箱与单座尾驼峰、分离车把、倒置阳极金前叉与打孔刹车盘、CNC 铝合金管式编织车架、内含 4680 柱状电芯与高压母排的整体电池壳、同轴轴向磁通电机与碳纤维皮带、圆形 LED 环形大灯及双线缝合棱纹真皮鞍座。

## 形状与圆角
- 圆角规范：精密数控几何圆角：外层停靠卡片 14px，控件分组与色板 10px，工程徽章与滑块 6px，相机视角胶囊 999px。（规范档位：`full`）

## 动效语言
- 平滑阻尼 OrbitControls（enableDamping: true，dampingFactor: 0.06），点击相机预设（主视角 3/4、正侧面、动力透视、前灯特写、座舱视角、后驱细节）时执行 750ms 三次缓入缓出运镜。
- 连续 X 光透视渐变平滑插值外壳透明度（1.0 至 0.14 幽灵玻璃质感）、菲涅尔边缘轮廓与内部电芯/定子补光强度。
- 前后辐条轮毂、打孔制动盘、皮带轮及沿高压铜母排流动的发光电流脉冲珠实时动画，速度随油门测功机滑块（0–100%）动态联动。
- 可选缓慢影棚展台自转（0.12 rad/s，拖拽 OrbitControls 时自动暂停，prefers-reduced-motion 下自动禁用）。
- 漆面色板、标签胶囊与油门按钮配备 180ms cubic-bezier(0.22, 1, 0.36, 1) 边框微光触感反馈及可选 Web Audio 机械轻响。

## 品牌语气
建筑感、精密数控切削、克制的欧洲工业奢华风格——冷静精准的工程遥测与暗房画廊光影质感并重，杜绝浮夸营销陈词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-cafe-racer-electric-moto-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
