---
name: "滑雪场网站"
name_en: "Ski Resort Website"
colors:
  snow: "#F4F7F5"
  card: "#FFFFFF"
  frost: "#E6EFED"
  spruce: "#102E2D"
  pine: "#1D4842"
  slate: "#5E7272"
  ice: "#B9E2E5"
  sky: "#67B8C5"
  sun: "#E8AD54"
  beginner: "#2E7656"
  intermediate: "#286F9D"
  advanced: "#20292D"
  closed: "#A34F45"
  rule: "#D2DEDA"
typography:
  display_h1_h2_large_prices_room_names_and_the_text_wordmark: { family: "Bricolage Grotesque", weights: [500, 600, 700] }
  text_and_ui_body_navigation_buttons_form_labels_table_cells_and_captions: { family: "Inter", weights: [400, 500, 600] }
  technical_data_condition_values_trail_metadata_coordinates_badges_and_small_numeric_labels: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "采用 8px 基准单位。12 列居中容器最大宽度 1360px，桌面端左右内边距 40px，平板端 28px，640px 以下 18px；网格间距 24px。区块上下内边距桌面端 104px，平板端 80px，移动端 64px。H1：Bricolage Grotesque 600，clamp(48px,6.4vw,88px)，行高 0.98，字距 -0.045em。内页 H1：clamp(42px,5vw,68px)，行高 1.02。H2：clamp(32px,3.6vw,52px)，行高 1.06，字距 -0.035em。H3：24px/1.2，字重 600。导语：Inter 18px/1.65，最大宽度 58ch。正文：Inter 16px/1.65。眉标：IBM Plex Mono 500 11px 大写，字距 0.15em。按钮：最小高度 48px，水平内边距 22px，Inter 600 14px。输入框：高度 52px，16px 字号。所有价格与雪况数据均使用等宽数字。focus-visible 使用 2px 晴空蓝（Sky）外轮廓，偏移 3px。"
radius: "大型摄影画框与主面板 18px，卡片与输入框 12px，小型控件 8px，999px 仅用于标签芯片、难度圆点与步进器按钮。优先使用 1px 细线灰（Rule）边框而非厚重卡片阴影；仅悬浮页眉与移动端菜单可使用柔和阴影 0 16px 40px rgba(16,46,45,0.12)。"
---

# 滑雪场网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **霜雪白（Snow）** `#F4F7F5` — 页面主背景以及深色摄影画面上的浅色文字。
- **卡片白（Card）** `#FFFFFF` — 费用估算器、雪道详情面板、价格卡片、表单与手风琴折叠面板。
- **冰霜浅灰（Frost）** `#E6EFED` — 交替区块背景、地图陆地底色、柔和选中背景与禁用状态。
- **云杉深青（Spruce）** `#102E2D` — 标题与正文墨色、页脚背景、主按钮与深色渐变遮罩。
- **青松绿（Pine）** `#1D4842` — 次级深色表面、悬停填充色与插画林木形状。
- **板岩灰（Slate）** `#5E7272` — 次要文案、图注及非激活标签；切勿在对比度不达标的小号文字中使用。
- **冰川蓝（Ice）** `#B9E2E5` — 选中控件、焦点细节、数据高亮与地图面板的主强调色。
- **晴空蓝（Sky）** `#67B8C5` — 深色背景上的链接、激活态数据强调与微妙图标填充。
- **晨阳金（Sun）** `#E8AD54` — 克制的暖色点缀，用于天气、日出标记与示例数据徽章。
- **初级绿（Beginner）** `#2E7656` — 仅用于初级雪道线条、圆点与标签。
- **中级蓝（Intermediate）** `#286F9D` — 仅用于中级雪道线条、圆点与标签。
- **高级墨（Advanced）** `#20292D` — 仅用于高级雪道线条、菱形标记与标签。
- **关闭红（Closed）** `#A34F45` — 已关闭状态文字与虚线雪道状态；切勿作为唯一的状态视觉提示。
- **细线灰（Rule）** `#D2DEDA` — 1px 边框、表格分割线、输入框边框与分隔线。

## 字体排版
- **展示字体：H1、H2、大号价格、房型名称与文字标识** — Bricolage Grotesque（OFL），字重 500/600/700。请自托管字体文件。
- **正文与界面字体：正文、导航、按钮、表单标签、表格单元格与图注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **技术数据字体：雪况数值、雪道元数据、坐标、徽章与小号数字标签** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基准单位。12 列居中容器最大宽度 1360px，桌面端左右内边距 40px，平板端 28px，640px 以下 18px；网格间距 24px。区块上下内边距桌面端 104px，平板端 80px，移动端 64px。H1：Bricolage Grotesque 600，clamp(48px,6.4vw,88px)，行高 0.98，字距 -0.045em。内页 H1：clamp(42px,5vw,68px)，行高 1.02。H2：clamp(32px,3.6vw,52px)，行高 1.06，字距 -0.035em。H3：24px/1.2，字重 600。导语：Inter 18px/1.65，最大宽度 58ch。正文：Inter 16px/1.65。眉标：IBM Plex Mono 500 11px 大写，字距 0.15em。按钮：最小高度 48px，水平内边距 22px，Inter 600 14px。输入框：高度 52px，16px 字号。所有价格与雪况数据均使用等宽数字。focus-visible 使用 2px 晴空蓝（Sky）外轮廓，偏移 3px。
- 圆角：大型摄影画框与主面板 18px，卡片与输入框 12px，小型控件 8px，999px 仅用于标签芯片、难度圆点与步进器按钮。优先使用 1px 细线灰（Rule）边框而非厚重卡片阴影；仅悬浮页眉与移动端菜单可使用柔和阴影 0 16px 40px rgba(16,46,45,0.12)。

## 动效语言
- 定义 --ease-out cubic-bezier(0.22,0.61,0.36,1)。主要区块使用 Motion whileInView 触发单次入场动效：从 opacity 0 与 translateY(20px) 过渡至静止状态，时长 600ms，同级元素交错延迟 70ms，触发阈值 0.12。当 JavaScript 或动效不可用时绝不隐藏内容。
- 首屏主图以 scale 1.035 加载，并在 1100ms 内平稳回落至 1；眉标、H1、导语和 CTA 按钮以 70ms 交错延迟向上浮现 18px。禁止添加视差滚动或自动轮播。
- 首页页眉在首屏上方为透明底配霜雪白（Snow）文字，页面向下滚动超过 32px 后切换为 96% 不透明度的霜雪白背景、云杉深青（Spruce）文字与细线灰（Rule）底边框；内页初始即为实心浅色状态。移动端菜单在 180ms 内淡入并向下滑动 10px。
- 雪道难度筛选在 180ms 内平滑过渡雪道透明度；选中雪道获得 3px 霜雪白（Snow）底边描边与 160ms 透明度微脉冲，详情行在 200ms 内上移 8px 显现。关闭雪道保持虚线样式并附清晰文字标签。
- 估算器总价使用克制的 220ms 透明度与 translateY(4px) 切换动画，绝不使用老虎机式数字滚屏计数。步进器、标签页、手风琴面板和选中卡片动画时长 160–220ms，且无布局跳动。
- 摄影画框悬停时图片在 450ms 内轻微缩放，从 1 放大至 1.025；图注与箭头保持静止。文字链接在 220ms 内从左向右展开 1px 下划线。
- 在 prefers-reduced-motion: reduce 模式下，禁用所有入场浮现、图片缩放、滑入淡出过渡、雪道脉冲与平滑滚动；内容直接呈现，仅保留即时的颜色或边框反馈。

## 视觉与图像风格
使用「素材」中列出的六张风格统一的写实编辑级摄影图片，具备清冷的冬季蓝调阴影、柔和的清晨暖光高光、自然雪面纹理与细腻胶片颗粒。首页首屏为开阔的高山雪场景观，非人物肖像。人物仅可作为远景滑雪者或佩戴头盔的背影学员出现；不得出现清晰正脸或可识别个人。生成照片中不得包含任何文字、标识牌、Logo、品牌雪具或可识别地标。统一使用 object-fit: cover：hero 50% 48%、skiing 50% 45%、lesson 50% 50%、lodge 50% 55%、room 50% 52%、rentals 50% 50%。原创雪道图、等高线、缆车线、难度符号、favicon 和雪村平面图均通过手写代码 SVG 绘制，绝不临摹真实雪场。界面图标统一使用 lucide-react，描边宽度 1.6px、尺寸 18–22px，不得用 emoji 替代。

## 品牌语气
清晰、干练且温和从容，宛如一位经验丰富的雪山向导。提供精确的地形数据、时间、包含项与价格。避免奢华套话、夸张的粉雪宣传、虚假紧迫感以及感叹号。全站文案使用自然地道的简体中文。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ski-resort-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
