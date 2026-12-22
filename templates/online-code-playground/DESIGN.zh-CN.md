---
name: "在线代码演练场"
name_en: "Online Code Playground"
colors:
  editor_dark: "#111318"
  panel_slate: "#181C24"
  deep_well: "#0C0E12"
  tangerine_run: "#FF7A1A"
  mint_success: "#3DDC97"
  signal_rose: "#FF5C72"
  chalk_text: "#E9EDF5"
  steel_muted: "#8B95A7"
typography:
  workspace_brand_gallery_headings: { family: "Space Grotesk", weights: [600, 700] }
  controls_labels: { family: "Inter", weights: [400, 500, 600] }
  code_editors_line_numbers_console: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 IDE 工作台布局：52px 顶部命令栏、36px 面板标题栏、6px 可拖拽分栏手柄，以及可折叠的 180px 控制台抽屉。"
radius: "利落的 8px 编辑器卡片圆角、6px 工具栏按钮圆角、999px 状态与标签胶囊圆角。"
---

# 在线代码演练场 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗夜编辑底色** `#111318` — 应用主框架与代码编辑区画布底色
- **面板深岩灰** `#181C24` — 工具栏、标签栏、控制台顶栏与画廊卡片背景
- **幽深槽底** `#0C0E12` — 代码编辑器行号槽与实时控制台视口背景
- **柑橘运行橙** `#FF7A1A` — 主运行按钮、拖拽分栏激活态与强调徽章
- **薄荷成功绿** `#3DDC97` — 自动保存指示灯、执行成功徽章与日志高亮
- **信号玫红** `#FF5C72` — 运行时控制台错误与警告提示
- **粉笔亮白** `#E9EDF5` — 高对比度主界面文字与代码正文
- **钢灰静谧** `#8B95A7` — 行号、次级标签与元数据信息

## 字体排版
- **工作台品牌标识与画廊标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **控件与界面标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码编辑器、行号与控制台** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全视口 IDE 工作台布局：52px 顶部命令栏、36px 面板标题栏、6px 可拖拽分栏手柄，以及可折叠的 180px 控制台抽屉。
- 圆角：利落的 8px 编辑器卡片圆角、6px 工具栏按钮圆角、999px 状态与标签胶囊圆角。

## 动效语言
- 工具栏按钮与布局切换胶囊具备流畅的 150ms 悬停高亮反馈
- 代码变更自动持久化至 localStorage 时，自动保存圆点呈现细腻的薄荷绿脉冲闪烁
- 实时 iframe 即时重渲染，并以毫秒为单位显示执行耗时读数
- 所有过渡动效与画廊卡片悬停状态均尊重 prefers-reduced-motion 偏好设置

## 视觉与图像风格
纯代码绘制的 IDE 界面：沙箱 iframe 内部承载实时动态 HTML/Canvas/Three.js 预览，并为全部 12 个预置画廊作品提供清晰的几何 SVG/CSS 实时风格微缩预览图。

## 品牌语气
精密暗色工作室 IDE 风格：利落的语法高亮配色、纤细精准的分隔线、醒目的柑橘橙运行操作，以及薄荷绿实时执行状态遥测。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/online-code-playground · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
