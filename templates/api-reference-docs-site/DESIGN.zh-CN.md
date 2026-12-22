---
name: "API 参考文档站"
name_en: "API Reference Docs Site"
colors:
  paper: "#FAFAF8"
  panel: "#FFFFFF"
  line: "#E4E2DC"
  ink: "#1B1F24"
  soft_ink: "#61666D"
  signal_blue: "#2E5BFF"
  blue_deep: "#1F41C4"
  blue_mist: "#EDF1FF"
  get: "#157F4C"
  post: "#2E5BFF"
  patch: "#8A5CF6"
  delete: "#C24040"
  code_bg: "#14171C"
  code_text: "#E8EAF0"
  code_string: "#9DCE8C"
  code_key: "#8FB5FF"
  code_comment: "#6B7280"
typography:
  text_and_display_h1_h2_nav_body_tables_ibm_plex_sans_neutral_with_personality_at_600: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  mono_paths_code_json_params_chips_ibm_plex_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "以 8px 为基础单位。页面采用 1440px 容器并切分为三栏——左侧导航 264px、中间阅读栏最大 760px、右侧导轨 200px，栏间距 40px；1100px 以下隐藏右侧导轨；900px 以下左侧导航折叠为顶部抽屉（顶栏显示汉堡菜单按钮），阅读栏占满全宽并配 24px 侧边内边距。接口区块之间垂直间距 56px。字阶规范：H1（快速开始标题）36px IBM Plex Sans 600；分组标题 22px 600 配等宽分组标识；接口标题 26px 600；正文 15.5px / 1.7；说明文字 15px / 1.65 柔墨灰；眉标 12px 600 大写、字距 0.14em 柔墨灰；代码与路径 13.5px / 1.65 IBM Plex Mono；表格文字 14px。按钮与输入框高 40px，搜索框撑满导航栏宽度。全局聚焦样式：2px 信号蓝外框，偏移 3px。"
radius: "代码面板、表格、标签、搜索框与按钮为 8px；请求方法标签与状态码标签为 6px（配 2px 字距、10.5px 标签文字）。"
---

# API 参考文档站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FAFAF8` — 全局页面背景色。
- **纯白面板** `#FFFFFF` — 表格、导航、代码块承载于纸白之上；同时用于悬停面板与搜索框底色。
- **细线灰** `#E4E2DC` — 1px 极细分割线：栏间分隔线、表格行线、边框与粘性顶栏底边。
- **深墨黑** `#1B1F24` — 标题、正文与接口路径文字。
- **柔墨灰** `#61666D` — 说明文字、图注、表格默认值与眉标。
- **信号蓝** `#2E5BFF` — 唯一强调色：链接、当前激活导航项、聚焦光环、必填星号与版本标签边框。
- **深信号蓝** `#1F41C4` — 链接的悬停与按压态。
- **淡雾蓝** `#EDF1FF` — 激活态导航底色、选中标签下划线淡染与导航内搜索高亮。
- **GET 绿** `#157F4C` — GET 请求方法标签底色及其 PathLine 方法标识。
- **POST 蓝** `#2E5BFF` — POST 请求方法标签底色。
- **PATCH 紫** `#8A5CF6` — PATCH 请求方法标签底色。
- **DELETE 红** `#C24040` — DELETE 请求方法标签底色及错误状态码标签。
- **代码深底** `#14171C` — 代码块与 JSON 面板背景色。
- **代码正文** `#E8EAF0` — 默认代码文字颜色。
- **代码字符串** `#9DCE8C` — 代码中的字符串与 URL。
- **代码键名** `#8FB5FF` — 代码中的 JSON 键名与命令行参数标志。
- **代码注释** `#6B7280` — 代码中的注释与示例值提示。

## 字体排版
- **正文与展示：H1、H2、导航、正文、表格 —— IBM Plex Sans，中性克制并在 600 字重下极具辨识度** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：接口路径、代码、JSON、参数名、标签芯片 —— IBM Plex Mono** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。页面采用 1440px 容器并切分为三栏——左侧导航 264px、中间阅读栏最大 760px、右侧导轨 200px，栏间距 40px；1100px 以下隐藏右侧导轨；900px 以下左侧导航折叠为顶部抽屉（顶栏显示汉堡菜单按钮），阅读栏占满全宽并配 24px 侧边内边距。接口区块之间垂直间距 56px。字阶规范：H1（快速开始标题）36px IBM Plex Sans 600；分组标题 22px 600 配等宽分组标识；接口标题 26px 600；正文 15.5px / 1.7；说明文字 15px / 1.65 柔墨灰；眉标 12px 600 大写、字距 0.14em 柔墨灰；代码与路径 13.5px / 1.65 IBM Plex Mono；表格文字 14px。按钮与输入框高 40px，搜索框撑满导航栏宽度。全局聚焦样式：2px 信号蓝外框，偏移 3px。
- 圆角：代码面板、表格、标签、搜索框与按钮为 8px；请求方法标签与状态码标签为 6px（配 2px 字距、10.5px 标签文字）。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。技术文档应有纸张般的沉稳质感，绝非花哨轮播。
- 显现：接口区块进入视口时轻微上移 8px 并在 400ms 内落位（Motion whileInView 单次触发），区块间无需交错延迟。
- 标签切换：160ms 交叉淡入淡出；激活标签下方的 2px 信号蓝底线平滑滑动（布局动画，200ms）。
- CopyButton：图标在 FileCopy→Check 之间伴随 140ms 缩放弹跳切换，1.2s 后自动恢复。
- JsonView 折叠：max-height 在 240ms 内平滑过渡；箭头图标旋转 180deg。
- 搜索：导航项在 180ms 内淡化下沉；结果计数条下移 8px 滑入就位；匹配的导航文字获得淡雾蓝高亮并在查询有效期间保持。
- 激活导航追踪：当前项的左侧 2px 导轨与淡雾蓝底色紧随滚动更新（动画延迟不超过 100ms）。
- OnThisPage 导轨：当前锚点前的信号蓝圆点在各行之间平滑滑动（200ms）。
- prefers-reduced-motion: reduce — 关闭显现位移、下划线滑动（改为直接切换）与圆点滑动；所有内容保持静止且功能完好。结合 index.css 的 @media 与 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
无照片、无插画、无标志：整页完全由排版、表格与代码面板构成——版式设计本身即是工艺品。请求方法标签、状态码标签、版本标签与站点图标均由代码绘制。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
技术文档式的平实准确：简短陈述句、零营销腔调，仅在错误码区块保留一句克制的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/api-reference-docs-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
