---
name: "产品路线图演示文稿"
name_en: "Product Roadmap Presentation Deck"
colors:
  deep_graphite: "#0F1117"
  card_surface: "#171B26"
  crisp_white: "#F8FAFC"
  electric_blue: "#3B82F6"
  signal_lime: "#A3E635"
  slate_muted: "#94A3B8"
typography:
  display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_and_body: { family: "Inter", weights: [400, 500, 600, 700] }
  tracks_milestones_and_slide_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端在 56px 底部演示控制栏上方居中呈现 16:9 暗色舞台（最大宽度 1320px，44px 内边距）。移动端（<768px）自适应为单列卡片布局，交互控件不小于 44px 且零横向溢出。"
radius: "UI 原型与路线图卡片使用 12px，筛选按钮使用 8px，业务条线徽章使用 999px。"
---

# 产品路线图演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深石墨黑** `#0F1117` — 主暗色演示文稿画布
- **卡片深灰** `#171B26` — 悬浮路线图卡片、UI 原型与图表面板
- **纯净霜白** `#F8FAFC` — 主展示标题与正文文字
- **电光蓝** `#3B82F6` — 工程研发条线、主交互筛选器与首屏视觉焦点
- **信号酸橙** `#A3E635` — 交付速率、内测提升增量、当前里程碑与高对比度强调胶囊（须搭配 #0F1117 深色文字）
- **静谧板岩灰** `#94A3B8` — 次级标签、说明文字与图表坐标轴

## 字体排版
- **展示型标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与正文** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **业务条线、里程碑与幻灯片页码计数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端在 56px 底部演示控制栏上方居中呈现 16:9 暗色舞台（最大宽度 1320px，44px 内边距）。移动端（<768px）自适应为单列卡片布局，交互控件不小于 44px 且零横向溢出。
- 圆角：UI 原型与路线图卡片使用 12px，筛选按钮使用 8px，业务条线徽章使用 999px。

## 动效语言
- 平滑的 200ms 方向性翻页过渡，遵循 prefers-reduced-motion。
- 「现在 / 下一步 / 未来」路线图看板支持实时交互筛选过渡。
- 3 个代码渲染的 UI 功能原型内部均支持真实可点击的交互开关。
- 所有内容立即可见，杜绝滚动裁切式的隐藏显现陷阱。

## 视觉与图像风格
100% 代码渲染的产品 UI 原型、SVG 反馈柱状图、依赖关系甘特图、内测留存曲线与 Lucide 图标。零外部照片。

## 品牌语气
清晰果断、观点鲜明、以用户实证为驱动、专注产品工艺打磨。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/product-roadmap-presentation-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
