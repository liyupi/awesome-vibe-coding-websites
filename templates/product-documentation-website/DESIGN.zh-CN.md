---
name: "产品文档网站"
name_en: "Product Documentation Website"
colors:
  paper_white: "#FFFFFF"
  soft_rail: "#F6F7FB"
  graphite_ink: "#1C1E26"
  deep_obsidian: "#12141B"
  ultraviolet_accent: "#6C4CFF"
  lime_highlight: "#C3F53C"
  amber_caution: "#F59E0B"
  crimson_alert: "#E5484D"
typography:
  headings_display: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  body_prose_ui: { family: "Inter", weights: [400, 500, 600] }
  code_endpoints_tables: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的编辑阅读栅格：桌面端（1440px）采用 60px 吸顶顶栏、260px 左侧导航栏、760px 最佳阅读行宽的居中正文栏与 220px 右侧「本页目录」；区块间距为 24px–32px。"
radius: "徽章、按钮与搜索输入框为 6px；深石墨代码块、提示框与交互式「在线试调」面板为 10px。"
---

# 产品文档网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FFFFFF` — 浅色模式主阅读画布与顶部导航栏背景
- **柔和导轨** `#F6F7FB` — 浅色模式下的侧边栏底色、表头与提示框填充色
- **石墨墨色** `#1C1E26` — 浅色模式主文字，以及深色代码块与深色模式的基础表面色
- **深邃黑曜** `#12141B` — 深色模式页面背景，搭配 #1C1E26 卡片与 #F2F4F8 前景文字
- **紫外强调色** `#6C4CFF` — 侧边栏当前激活项、目录滚动指示条、主按钮与交互链接（深色模式下提亮至 #9B85FF 以满足 AA 对比度标准）
- **酸橙高亮** `#C3F53C` — 代码语法高亮、深石墨代码块内的 HTTP 200 状态徽章，以及激活代码标签页下划线
- **琥珀警示** `#F59E0B` — 警告提示框与 v2 旧版弃用提示胶囊
- **绯红告警** `#E5484D` — 危险提示框与错误状态码

## 字体排版
- **标题与展示字** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **正文与界面文字** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码、接口端点与表格** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的编辑阅读栅格：桌面端（1440px）采用 60px 吸顶顶栏、260px 左侧导航栏、760px 最佳阅读行宽的居中正文栏与 220px 右侧「本页目录」；区块间距为 24px–32px。
- 圆角：徽章、按钮与搜索输入框为 6px；深石墨代码块、提示框与交互式「在线试调」面板为 10px。

## 动效语言
- 侧边栏链接、联动代码标签页与右侧目录高亮均具备 150ms 平滑滑动指示器过渡。
- 侧边栏分组展开/收起及 Cmd+K 搜索弹窗淡入淡出采用干脆的 160ms 过渡。
- 所有过渡效果与平滑滚动跳转均遵循 prefers-reduced-motion 偏好设置。

## 视觉与图像风格
纯代码绘制的技术图形：为 [BRAND] 打造的紫外/酸橙几何 SVG 品牌徽标、快速入门页的内联 SVG 请求流水线架构图、用于提示框与控件的精致 Lucide 图标，以及带酸橙高亮的高对比度深石墨代码块。不使用外部照片。

## 品牌语气
清晰直接、工程优先的技术写作风格，提供具体请求载荷与严谨的参数定义，零营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/product-documentation-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
