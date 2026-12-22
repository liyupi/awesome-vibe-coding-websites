---
name: "家庭酒庄与葡萄园网站"
name_en: "Family Winery and Vineyard Website"
colors:
  parchment: "#F4EEE3"
  parchment_deep: "#EAE1D2"
  cream: "#FBF7F0"
  ink: "#2A211C"
  cellar: "#1E1714"
  cellar_soft: "#2E2420"
  muted: "#6E6258"
  rule: "#D8CCBA"
  oxblood: "#6B1F2A"
  oxblood_deep: "#521722"
  oxblood_light: "#C98B8F"
  olive: "#5E6340"
  oak: "#8C5E34"
  sage: "#9FAE9A"
typography:
  display_h1_h2_h3_wine_names_timeline_years_prices_in_large_sizes_tasting_note_descriptors_italic_the_wordmark: { family: "Cormorant Garamond", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_nav_form_fields_tables_captions_numbers_font_variant_numeric_tabular_nums_for_prices_and_hours: { family: "Hanken Grotesk", weights: [400, 500, 600] }
spacing: "8px 基准单位。内容容器最大宽度 1320px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 136px、1024px 以下 96px、640px 以下 80px。字号层级：H1 clamp(48px, 7vw, 112px) Cormorant Garamond 500，行高 0.98，字距 -0.01em；H2 clamp(38px, 4.6vw, 72px) Cormorant 500，行高 1.02；H3 28px Cormorant 600，行高 1.15；标题斜体短语用 Cormorant 500 italic（在 content.ts 中以 *星号* 标记并渲染为 <em>）；导语段落 Hanken 19px / 1.6，Ink 85% 不透明度；正文 Hanken 400 16px / 1.7（最大行宽 62ch）；眉标 Hanken 600 12px 大写、字距 0.18em、Muted，前配 24px × 1px Oak 细线与 12px 间距；图注 Hanken 13px Muted。按钮高 52px、内边距 0 28px、Hanken 600 14px 大写、字距 0.12em；小按钮高 40px、内边距 0 18px、12px 字号。输入框高 52px、1px Rule 边框、Cream 填充、16px Hanken、聚焦边框 Oxblood。全局焦点环：2px Oxblood 外轮廓加 3px 偏移（深色背景为 Oxblood Light）。"
radius: "卡片、按钮、输入框、筛选标签、照片与购物车抽屉边缘统一使用 2px——近乎方正。仅购物车数量徽标、当前营业状态圆点、酒类色点、数量步进按钮与地图停靠点标记使用 999px 全圆角。"
---

# 家庭酒庄与葡萄园网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **羊皮纸白 Parchment** `#F4EEE3` — 三个页面的主背景色、滚动后的顶部导航栏背景色、购物车抽屉背景色。
- **深羊皮纸色 Parchment Deep** `#EAE1D2` — 交替区块背景（时间轴、预约组件、精选组合箱）、酒款卡片图片底槽、输入框填充色、列表行与月份单元格悬停底色。
- **奶油白 Cream** `#FBF7F0` — 卡片表面（酒款卡片、体验卡片、预约摘要）、照片与深酒窖黑背景上的文字颜色。
- **墨褐 Ink** `#2A211C` — 浅色背景上的标题与正文、主描边按钮、图标颜色。
- **深酒窖黑 Cellar** `#1E1714` — 葡萄酒俱乐部区块、页脚、年龄验证门禁、移动端菜单、照片暗角遮罩（以 rgba(30,23,20,x) 使用）。
- **柔酒窖褐 Cellar Soft** `#2E2420` — 深酒窖黑背景上的会员档位卡片底色与细分隔线。
- **柔和灰褐 Muted** `#6E6258` — 次要文本、图注、眉标、禁用日历日期（45% 不透明度）。
- **细线米灰 Rule** `#D8CCBA` — 1px 细线、卡片边框、输入框边框、地图等高线、时间轴底线。
- **牛血红 Oxblood** `#6B1F2A` — 唯一强调色：主按钮、价格、购物车徽标、选中状态、时间轴进度线、焦点外框、地图品鉴室与步行路线、红葡萄酒色点。
- **深牛血红 Oxblood Deep** `#521722` — 主按钮悬停与按压状态。
- **浅牛血红 Oxblood Light** `#C98B8F` — 深酒窖黑背景上替代牛血红的文字与线条色（价格、高亮会员档位边框）。
- **橄榄绿 Olive** `#5E6340` — 克制的第二辅助色：采收年历中的生长期、地图上的葡萄园地块斜线填充、「有机种植」与「有货」标签、当前营业状态圆点。
- **橡木棕 Oak** `#8C5E34` — 时间轴年份、采收年历中的成熟期、地图上的橡树林、小号数字。严禁用于正文。
- **鼠尾草灰绿 Sage** `#9FAE9A` — 地图上的溪流线条与采收年历中的休眠期色条。

## 字体排版
- **展示字体：H1、H2、H3、酒款名称、时间轴年份、大号价格、风味描述（斜体）、品牌字标** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、导航、表单字段、表格、图注、数字（价格与营业时间启用 font-variant-numeric tabular-nums）** — Hanken Grotesk（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。内容容器最大宽度 1320px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 136px、1024px 以下 96px、640px 以下 80px。字号层级：H1 clamp(48px, 7vw, 112px) Cormorant Garamond 500，行高 0.98，字距 -0.01em；H2 clamp(38px, 4.6vw, 72px) Cormorant 500，行高 1.02；H3 28px Cormorant 600，行高 1.15；标题斜体短语用 Cormorant 500 italic（在 content.ts 中以 *星号* 标记并渲染为 <em>）；导语段落 Hanken 19px / 1.6，Ink 85% 不透明度；正文 Hanken 400 16px / 1.7（最大行宽 62ch）；眉标 Hanken 600 12px 大写、字距 0.18em、Muted，前配 24px × 1px Oak 细线与 12px 间距；图注 Hanken 13px Muted。按钮高 52px、内边距 0 28px、Hanken 600 14px 大写、字距 0.12em；小按钮高 40px、内边距 0 18px、12px 字号。输入框高 52px、1px Rule 边框、Cream 填充、16px Hanken、聚焦边框 Oxblood。全局焦点环：2px Oxblood 外轮廓加 3px 偏移（深色背景为 Oxblood Light）。
- 圆角：卡片、按钮、输入框、筛选标签、照片与购物车抽屉边缘统一使用 2px——近乎方正。仅购物车数量徽标、当前营业状态圆点、酒类色点、数量步进按钮与地图停靠点标记使用 999px 全圆角。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现与抽屉；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于手风琴、月份切换与预约步骤。无任何回弹效果。
- 显现（Reveal）：由 <Reveal> 包裹的区块从 opacity 0、translateY(20px) 起，进入视口 15% 时以 800ms --ease-out 过渡至静止位（Motion whileInView，viewport once）。列表同级元素错峰 80ms（index 属性）。
- 首屏照片（首页与到访页）：加载时 2400ms --ease-out 从 1.08 缩至 1.0；滚动离开首屏时图片下移 0 至 12% 高度（Motion useScroll 监听 hero，offset ['start start', 'end start']，useTransform），标题区同步淡出至 opacity 0.2 并上移 -40px。H1 各行于加载 200ms 后（或年龄门禁关闭后）从 translateY(30px) 与 opacity 0 以 120ms 错峰上浮。
- 影像带（首页 CellarBand、酒铺页刊头影像带）：视差滚动，overflow-hidden 画框内的图片随滚动进度在高度 -8% 至 8% 之间移动。
- 时间轴：覆盖在 1px Rule 底线上的 2px Oxblood 线随滚动向下生长（scaleY 0 → 1，transform-origin top，列表 useScroll offset ['start 70%', 'end 60%']）。线条触达每个条目时（视口 60% 处），对应年份圆点填满 Oxblood。
- 酒款卡片：悬停时酒瓶照 700ms --ease-out 放大至 1.04，卡片边框转为 Ink。点击「加入购物车」后按钮内容交叉淡化为 Check 图标与「已加入」保持 1400ms；顶栏购物车徽标 400ms 内缩放 1 → 1.35 → 1 并更新数字。
- 购物车抽屉：Cellar 遮罩 300ms 淡入至 55% 不透明度；抽屉 420ms --ease-out 自右侧滑入（x 100% → 0），关闭 320ms 反向退出。结账步骤以 16px 水平位移交叉淡化 260ms --ease-io（AnimatePresence mode 'wait'）。移除条目 240ms 折叠高度。
- 酒款网格筛选：卡片使用 Motion layout 与 AnimatePresence mode 'popLayout'；离场卡片 200ms 淡出并缩至 0.96，留场卡片 400ms --ease-io 滑入新位。
- 手风琴（品鉴笔记、常见问题）：高度 0 → auto、opacity 0 → 1，320ms --ease-io；Plus 图标旋转 45° 变为叉号。
- 采收年历：切换月份时详情面板以透明度与 12px 纵向位移 300ms --ease-io 交叉淡入；选中月份顶部的 2px Oxblood 指示条借 Motion layoutId 在单元格间滑移。
- 预约组件：选中体验、日期或时段时边框与填充 150ms 过渡；摘要总价 400ms 计数过渡至新金额；成功态淡入替换表单，并绘制 pathLength 0 → 1、600ms 的勾选圆环。
- 顶部导航栏：位于首屏照片上时透明底配 Cream 文字；滚动超 40px 后 250ms 过渡为 94% Parchment 底色、backdrop-filter blur(10px)、Ink 文字与 1px Rule 底边。wines.html 自初始即实底。
- 年龄验证门禁：首次加载遮罩 400ms 淡入；确认后卡片上移 16px 并淡出，遮罩 500ms 淡出，随后触发首屏动效。
- 庄园地图：进入视口时葡萄园地块 100ms 错峰淡入，随后步行路线显现，四个停靠点标记从 scale 0.6 弹至 1（错峰 120ms）。悬停或聚焦地块 150ms 内恢复完全不透明并显示 2px Ink 外框。
- 文字链接：.link-draw 在悬停与 focus-visible 时，以 300ms --ease-out 将 1px currentColor 下划线从 0% 延展至 100% 宽度。
- prefers-reduced-motion: reduce — 关闭首屏缩放与视差、影像带视差、H1 上浮、显现动画（直接静止呈现）、时间轴生长（直接显示全线）、网格布局动画、地图错峰、数字计数与抽屉滑动（0ms 显现）。保留颜色与边框悬停变化。通过 index.css 的 CSS @media 与组件内 Motion useReducedMotion 实现。

## 视觉与图像风格
仅使用自然温暖的实拍照片：七张 Wikimedia Commons CC0 照片与六张专为此模板拍摄的实拍图（三张石灰岩背景橡木板上的无标红/白/桃红酒瓶、橡木桶酒窖、谷仓品鉴室、露台品鉴酒组）。全程无人物面部，无可读酒标、Logo 或招牌。照片均用 object-fit cover 配合指定 object-position、2px 微方圆角、无阴影；Parchment 背景上的照片加 1px Rule 边框。图注用 Hanken 13px Muted 置于下方。承托文字的照片叠加 Cellar 渐变遮罩。代码绘制：favicon、纯排印字标、庄园地图、年历物候条、酒类色点、勾选圆环、分隔线。图标仅用 lucide-react，描边宽度 1.5。

## 品牌语气
温暖、踏实、精准，宛如酿酒师站在谷仓门口与你娓娓道来。多用具体数字（英亩数、产量箱数、橡木桶陈酿月数、价格、营业时间），用平实直白的词句描述风味笔记，略带一点冷幽默。不堆砌未经解释的品酒行话，不用浮夸营销词，不使用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/family-winery-and-vineyard-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
