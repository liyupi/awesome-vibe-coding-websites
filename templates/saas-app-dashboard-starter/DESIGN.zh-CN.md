---
name: "SaaS 应用仪表盘起步模板"
name_en: "SaaS App Dashboard Starter"
colors:
  white_surface: "#FFFFFF"
  slate_canvas: "#F4F7FB"
  slate_ink: "#172338"
  slate_muted: "#52627A"
  slate_line: "#E2E8F0"
  confident_cobalt: "#2F5BFF"
  signal_orange: "#FF7A1A"
  cobalt_tint: "#EDF2FF"
  orange_tint: "#FFF0E4"
  dark_canvas: "#0D1422"
  dark_surface: "#151F31"
  dark_raised: "#1E2B42"
  dark_primary_text: "#F2F6FC"
  dark_secondary_text: "#A8B6CC"
  dark_line: "#2C3B53"
  error: "#B42318"
typography:
  brand_page_headings_and_kpi_values: { family: "Manrope", weights: [600, 700] }
  ui_text_labels_tables_and_body: { family: "Inter", weights: [400, 500, 600] }
spacing: "采用 4px 基准单位。桌面端主内容区内边距 28px，面板内边距 20–24px，网格间距 16–20px，标签到输入框间距 8px，表单组间距 18px。正文 14px/1.5，紧凑标签 12px/1.4，页面标题 30px/1.2，指标大字 30px/1.15。手机端页面内边距 16px，所有可交互触控目标不小于 44px。概览上方禁止添加营销落地页首屏或大片装饰留白。"
radius: "卡片 14px，弹窗 16px，输入框与按钮 8px，小芯片 6px，状态胶囊 999px。浅色面板阴影仅限 0 2px 12px rgba(23,35,56,0.025)；浮层可使用 0 20px 60px rgba(13,20,34,0.20)。保持利落清晰边框，避免玻璃拟态或厚重渐变。"
---

# SaaS 应用仪表盘起步模板 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯白表面（White surface）** `#FFFFFF` — 浅色模式卡片、侧边栏、表单面板与顶栏。
- **板岩画布（Slate canvas）** `#F4F7FB` — 浅色模式主画布与柔和次级区域。
- **深岩墨色（Slate ink）** `#172338` — 浅色模式主文字及橙色填充上的文字。
- **岩灰次文（Slate muted）** `#52627A` — 符合 AA 对比度的浅色模式次要文字。
- **岩灰细线（Slate line）** `#E2E8F0` — 浅色边框、图表网格线与分隔线。
- **沉稳钴蓝（Confident cobalt）** `#2F5BFF` — 主按钮、激活导航、首屏大号 KPI 主题卡片与主图表曲线；配白色标签。
- **信号橙（Signal orange）** `#FF7A1A` — 对比曲线、增购迷你柱图、来源点缀与暖色信号提示带；切勿在白底上使用小号橙色文字。
- **钴蓝浅 tint（Cobalt tint）** `#EDF2FF` — 浅色模式选中行与柔和强调底色，配深钴蓝文字。
- **暖橙浅 tint（Orange tint）** `#FFF0E4` — 增购信号提示块与警告背景，配深色墨字。
- **深色画布（Dark canvas）** `#0D1422` — 深色模式主背景与认证页视觉面板。
- **深色表面（Dark surface）** `#151F31` — 深色模式卡片、导航、输入框与弹窗。
- **深色抬升面（Dark raised）** `#1E2B42` — 深色悬停面与交替界面强调层。
- **深色主文字（Dark primary text）** `#F2F6FC` — 深色模式主要文字。
- **深色次文字（Dark secondary text）** `#A8B6CC` — 符合 AA 对比度的深色模式次要文字。
- **深色细线（Dark line）** `#2C3B53` — 深色边框与图表网格线。
- **错误红（Error）** `#B42318` — 浅色行内错误文字与图标；深色模式错误提示使用 #FFB4AB。

## 字体排版
- **品牌标识、页面标题与 KPI 数值** — Manrope（OFL），字重 600/700。请自托管字体文件。
- **界面文案、标签、表格与正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：采用 4px 基准单位。桌面端主内容区内边距 28px，面板内边距 20–24px，网格间距 16–20px，标签到输入框间距 8px，表单组间距 18px。正文 14px/1.5，紧凑标签 12px/1.4，页面标题 30px/1.2，指标大字 30px/1.15。手机端页面内边距 16px，所有可交互触控目标不小于 44px。概览上方禁止添加营销落地页首屏或大片装饰留白。
- 圆角：卡片 14px，弹窗 16px，输入框与按钮 8px，小芯片 6px，状态胶囊 999px。浅色面板阴影仅限 0 2px 12px rgba(23,35,56,0.025)；浮层可使用 0 20px 60px rgba(13,20,34,0.20)。保持利落清晰边框，避免玻璃拟态或厚重渐变。

## 动效语言
- 所有预置首屏内容打开即刻完整可见。禁止开屏加载器、等待虚假网络请求的骨架屏或延迟入场动画。
- 颜色、焦点与浮层过渡时长控制在 120–180ms，采用 ease-out。普通 Toast 向上滑入 6px 并停留约 4 秒；带「撤销」操作的可交互 Toast 停留约 8 秒，悬停或聚焦时暂停倒计时。
- 减弱动态效果模式下移除位移、描边绘制与宽度过渡动画，同时保留所有状态反馈与键盘焦点样式。
- focus-visible 呈现 2px 钴蓝外轮廓并留足偏移量。纯图标控件须具无障碍名称。悬停绝不可是操作控件的唯一方式。

## 视觉与图像风格
全部图形均以原创 SVG/CSS 实现：简洁的错位双方形产品标识、活跃曲线与迷你趋势图、分段环形图、通用数据集成几何符号、线框空状态插画以及认证页几何构图。不使用任何外部位图、AI 生成图片、图库照片、人像、真实 Logo 或可识别的真实产品 UI。数据充实的概览工作台本身即是首屏视觉焦点，醒目的钴蓝主题卡片与信号橙对比曲线构成极具辨识度的产品气质。

## 品牌语气
清晰、精准且沉稳自信。采用凝练的产品级简体中文文案、在服务边界处保持诚实的演示说明并使用具象的虚构记录；杜绝空洞营销最高级。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/saas-app-dashboard-starter · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
