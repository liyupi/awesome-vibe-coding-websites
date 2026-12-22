---
name: "开发者实用工具箱"
name_en: "Developer Utilities Toolbox"
colors:
  paper_white: "#FBFBF9"
  sheet_white: "#FFFFFF"
  ink_black: "#15171A"
  slate_muted: "#59606B"
  electric_lime: "#A3E635"
  deep_moss: "#3F6212"
  obsidian_dark: "#101215"
  graphite_panel: "#171B20"
typography:
  display_tool_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_body_labels: { family: "Inter", weights: [400, 500, 600] }
  code_payloads_tabular_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧凑工程网格：桌面端 264px 固定侧边栏，主工作区内边距 24px–32px，面板间距 16px，内部工具栏节奏 12px。"
radius: "利落 8px 容器、6px 输入框与按钮、999px 状态胶囊。"
---

# 开发者实用工具箱 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FBFBF9` — 浅色模式主画布背景
- **稿纸白** `#FFFFFF` — 浅色模式浮层工作台面板与卡片
- **墨黑** `#15171A` — 主文本、激活态胶囊与锐利结构边框
- **岩灰** `#59606B` — 次级标签、说明文字与行号（符合 WCAG AA）
- **电光青柠** `#A3E635` — 激活路由指示条、主操作高亮与本地安全脉动点
- **深苔绿** `#3F6212` — 浅青柠底面上的高对比度强调文字
- **黑曜暗** `#101215` — 深色模式主画布背景
- **石墨面板** `#171B20` — 深色模式浮层卡片与编辑器凹槽

## 字体排版
- **展示与工具标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面正文与标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码、载荷与等宽指标** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：紧凑工程网格：桌面端 264px 固定侧边栏，主工作区内边距 24px–32px，面板间距 16px，内部工具栏节奏 12px。
- 圆角：利落 8px 容器、6px 输入框与按钮、999px 状态胶囊。

## 动效语言
- 侧边栏条目采用 140ms ease-out 悬停高亮与青柠激活导轨滑动
- Cmd+K 命令面板模态框采用 160ms 缩放淡入入场
- 复制按钮触发 1.2s 青柠色勾选确认状态
- 遵循 prefers-reduced-motion，关闭位移变换与过渡动画

## 视觉与图像风格
纯代码绘制的技术界面：利落的 Lucide 图标、精密 SVG 对比度仪表、用于图片转 Data URI 的内联几何示例 SVG，以及空态/总览头部的细腻点阵纸纹。

## 品牌语气
技术文具美学：利落的极细边框、充裕的呼吸留白、精准的等宽表格读数、醒目的电光青柠高亮，零营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/developer-utilities-toolbox · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
