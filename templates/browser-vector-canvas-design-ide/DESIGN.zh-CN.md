---
name: "浏览器矢量画布设计 IDE"
name_en: "Browser Vector Canvas Design IDE"
colors:
  canvas_obsidian: "#1E1E22"
  panel_charcoal: "#26262B"
  hairline_graphite: "#34343B"
  ui_crisp_white: "#F3F4F6"
  vector_selection_blue: "#0D99FF"
  redline_measure: "#FF4D6D"
typography:
  ide_chrome_layer_tree_inspector_controls_artboard_text: { family: "Inter", weights: [400, 500, 600, 700] }
  coordinates_x_y_w_h_hex_tokens_zoom_dev_mode_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 1440x900 原生 IDE 壳层：44px 顶部工具栏、248px 左侧图层/令牌栏、自适应居中的无限 SVG 画布、272px 右侧设计/开发代码面板，以及 26px 精简状态条（`缩放`、`坐标`、`吸附`、`快捷键提示`）。移动端 390x844 展示全宽支持触控缩放的画布，并通过底部上滑抽屉承载图层与属性面板。"
radius: "紧凑精密的 IDE 几何语言：6px 工具按钮、5px 数值拖拽输入框、2px 缩放控制柄。"
---

# 浏览器矢量画布设计 IDE — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画布曜石黑** `#1E1E22` — 无限工作区视口背景
- **面板炭灰** `#26262B` — 顶部工具栏、左侧图层树与右侧属性面板
- **细线石墨** `#34343B` — 锐利的 1px IDE 面板分隔线与输入框边框
- **界面纯白** `#F3F4F6` — 主标签、图标与激活标签页文字
- **矢量选框蓝** `#0D99FF` — 选中包围盒、缩放控制柄与激活工具胶囊
- **红线标注粉** `#FF4D6D` — 智能对齐辅助线与间距数值徽章

## 字体排版
- **IDE 框架界面、图层树、属性控件与画板正文** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **坐标数值（X/Y/W/H）、HEX 令牌、缩放百分比与开发模式代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全视口 1440x900 原生 IDE 壳层：44px 顶部工具栏、248px 左侧图层/令牌栏、自适应居中的无限 SVG 画布、272px 右侧设计/开发代码面板，以及 26px 精简状态条（`缩放`、`坐标`、`吸附`、`快捷键提示`）。移动端 390x844 展示全宽支持触控缩放的画布，并通过底部上滑抽屉承载图层与属性面板。
- 圆角：紧凑精密的 IDE 几何语言：6px 工具按钮、5px 数值拖拽输入框、2px 缩放控制柄。

## 动效语言
- 零延迟 60fps SVG 平移、缩放、拖拽与 8 手柄角点缩放，附带吸附红线提示。
- 在令牌面板调整任意颜色或圆角令牌时，画布即时实时换肤重绘。
- 丝滑的原型弹窗转场，流畅预览已关联画板界面之间的跳转。

## 视觉与图像风格
100% 实时矢量 SVG 画板、图标与锐利几何设计组件。

## 品牌语气
专业深色 CAD/UI 编辑器工艺感：像素级锐利 1px 细线、`#0D99FF` 矢量控制柄、零视觉冗余，以及丝滑的 60fps 画布操控体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-vector-canvas-design-ide · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
