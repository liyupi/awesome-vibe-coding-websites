---
name: "基于节点的 WebGL 着色器图实验室"
name_en: "Node-Based WebGL Shader Graph Lab"
colors:
  optical_void: "#0B0D12"
  node_slate: "#151923"
  port_hairline: "#272F40"
  studio_ink: "#F1F5F9"
  float_cyan: "#38BDF8"
  color_magenta: "#F472B6"
typography:
  studio_brand_mark_preset_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  node_controls_palette_inspector_ui: { family: "Inter", weights: [400, 500, 600] }
  generated_glsl_code_uniform_values_fps_node_counts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全幅 1440x900 深色 IDE 布局：顶部 48px 指令栏、左侧 220px 可折叠节点库面板、中央 55% 交互式贝塞尔节点图画布，以及右侧 45% 上下分栏栈（上方：醒目的 Three.js 3D 实时材质预览窗配网格/灯光胶囊；下方：选中节点检查器与标签式生成 GLSL 代码视图）。移动端 390x844 上方堆叠醒目 44vh 实时 3D 着色器预览，下方以标签页切换节点图 / 节点库 / GLSL 代码面板。"
radius: "精密节点 IDE 规范：节点卡片 6px、代码块与滑块 4px、端口插槽与网格切换胶囊 999px。"
---

# 基于节点的 WebGL 着色器图实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **光学虚空** `#0B0D12` — 节点图画布与 3D 着色器视口背景
- **节点板岩** `#151923` — 着色器节点卡片主体、侧边栏与 GLSL 代码抽屉
- **端口细线** `#272F40` — 1px 节点边框、画布点阵与面板分隔线
- **暗房亮墨** `#F1F5F9` — 节点标题、代码词元与高对比标签
- **浮点青蓝** `#38BDF8` — 标量端口连线、当前选中态与编译通过强调色
- **色彩品红** `#F472B6` — Vec3/Color 端口与梯度色带高亮

## 字体排版
- **工作室品牌标识与预设标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **节点控件、节点库与检查器界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **生成 GLSL 代码、uniform 数值、FPS 与节点计数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全幅 1440x900 深色 IDE 布局：顶部 48px 指令栏、左侧 220px 可折叠节点库面板、中央 55% 交互式贝塞尔节点图画布，以及右侧 45% 上下分栏栈（上方：醒目的 Three.js 3D 实时材质预览窗配网格/灯光胶囊；下方：选中节点检查器与标签式生成 GLSL 代码视图）。移动端 390x844 上方堆叠醒目 44vh 实时 3D 着色器预览，下方以标签页切换节点图 / 节点库 / GLSL 代码面板。
- 圆角：精密节点 IDE 规范：节点卡片 6px、代码块与滑块 4px、端口插槽与网格切换胶囊 999px。

## 动效语言
- 持续 60fps 程序化着色器动画与平滑阻尼 3D 环绕旋转（在 prefers-reduced-motion 下默认暂停）。
- 随节点拖拽实时弯折的弹性贝塞尔线缆与磁吸端口吸附辉光。
- 拖动滑块时实现零闪烁实时 uniform 更新。

## 视觉与图像风格
100% 实时编译 WebGL2 程序化 3D 着色器与锐利 SVG 贝塞尔节点连线。

## 品牌语气
光学暗房级精密感、硬核技术匠艺、流光溢彩的程序化 3D 呈现、零冗余装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/node-based-webgl-shader-graph-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
