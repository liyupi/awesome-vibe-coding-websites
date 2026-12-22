---
name: "生成艺术工作室网站"
name_en: "Generative Art Studio Website"
colors:
  ink_violet: "#160A33"
  deep_violet: "#2A1A5E"
  hot_coral: "#FF4D3D"
  acid_yellow: "#E6FF2E"
  electric_teal: "#14E0C8"
  ultramarine: "#1B10A8"
  moon: "#F4EFFF"
  lilac: "#C4B9E6"
  panel: "rgba(22, 10, 51, 0.88)"
typography:
  display_h1_h2_wordmark_prices_in_the_configurator_css_family_syne_variable_h1_clamp_44px_7_4vw_112px_line_height_0_98_letter_spacing_0_02em_h2_clamp_32px_4_4vw_64px_line_height_1_02: { family: "Syne", weights: [700, 800] }
  text_paragraphs_buttons_faq_css_family_instrument_sans_variable_body_17px_line_height_1_55_16px_on_phones_buttons_15px_weight_600: { family: "Instrument Sans", weights: [400, 500, 600] }
  mono_instrument_panels_seeds_parameter_tables_captions_nav_css_family_martian_mono_variable_11px_on_desktop_12px_on_phones_uppercase_labels_with_letter_spacing_0_08em_line_height_1_5: { family: "Martian Mono", weights: [300, 400, 500] }
spacing: "8 px 基础单位。12 列网格，最大宽度 1360 px，列间距 24 px，手机端侧边距 16 px。桌面端各区块最小高度 100svh，手机端高度自适应并配 72 px 上下内边距。面板内边距 24 px（手机端 16 px）。生成艺术画布始终铺满出血至视口边缘，仅文字与交互内容落在网格内。"
radius: "艺术画布、画框、卡片与面板均为 0。按钮、输入框与标签为 2 px。面板带 1 px rgba(244, 239, 255, 0.22) 边框。UI 界面无阴影；仅墙面上的装裱版画投下柔和阴影。"
---

# 生成艺术工作室网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨紫黑** `#160A33` — 站点基底色、面板衬底、高饱和按钮上的文字色与页脚底色
- **深紫** `#2A1A5E` — 抬升表面、输入框底色、筛选标签背景与默认墙面颜色
- **炽珊瑚** `#FF4D3D` — 次按钮（配墨紫黑文字）、大号展示点缀与购物车数量徽标。切勿在面板上用作小字文本色
- **酸性黄** `#E6FF2E` — 主按钮（配墨紫黑文字）、H1 高亮行、焦点环、激活状态与绘制进度条
- **电光青** `#14E0C8` — 仪表盘等宽数据值、链接与选中筛选标签描边
- **群青蓝** `#1B10A8` — 画廊大图弹窗与购物车抽屉顶栏的交替抬升表面
- **月白** `#F4EFFF` — 紫底上的主文字色与画框卡纸色
- **丁香浅紫** `#C4B9E6` — 紫底上的次要文字与等宽标签色
- **面板衬底** `rgba(22, 10, 51, 0.88)` — 覆盖于生成艺术画布之上的所有文字面板衬底，配合 backdrop-filter: blur(14px)。首屏主标题各行则使用实色 #160A33

## 字体排版
- **展示体：H1、H2、字标与配置器价格。CSS 字体族 'Syne Variable'。H1 clamp(44px, 7.4vw, 112px) 行高 0.98 字距 -0.02em；H2 clamp(32px, 4.4vw, 64px) 行高 1.02** — Syne（OFL），字重 700/800。请自托管字体文件。
- **正文体：段落、按钮与 FAQ。CSS 字体族 'Instrument Sans Variable'。正文 17px 行高 1.55，手机端 16px。按钮 15px 字重 600** — Instrument Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽体：仪表盘、种子编号、参数表、图注与导航。CSS 字体族 'Martian Mono Variable'。桌面端 11px、手机端 12px，大写标签配 0.08em 字距、行高 1.5** — Martian Mono（OFL），字重 300/400/500。请自托管字体文件。

## 间距与圆角
- 间距：8 px 基础单位。12 列网格，最大宽度 1360 px，列间距 24 px，手机端侧边距 16 px。桌面端各区块最小高度 100svh，手机端高度自适应并配 72 px 上下内边距。面板内边距 24 px（手机端 16 px）。生成艺术画布始终铺满出血至视口边缘，仅文字与交互内容落在网格内。
- 圆角：艺术画布、画框、卡片与面板均为 0。按钮、输入框与标签为 2 px。面板带 1 px rgba(244, 239, 255, 0.22) 边框。UI 界面无阴影；仅墙面上的装裱版画投下柔和阴影。

## 动效语言
- 生成艺术绘制本身即是核心动效。在首屏加载、点击「重新生成」及滚动入屏时，每块画布先铺上配色底色再渐进绘制：首屏约 2.4 s 完成，其余区块约 2–3 s。
- 点击「重新生成」时仪表盘参数数值即时刷新。绘制百分比递增跳动，2 px 酸性黄进度条同步推进，完成后显示以 ms 计的渲染耗时。
- 文字面板进入视口时向上 16 px 渐显，时长 400 ms ease-out，交错间隔 80 ms。路由加载 2500 ms 后强制全部面板可见，避免任何内容滞留隐藏。
- 路由切换为主内容区 180 ms 不透明度淡入。购物车抽屉滑入耗时 260 ms。作品大图弹窗淡入耗时 200 ms。
- 版画商店中，切换尺寸时装裱版画宽度以 320 ms ease-in-out 平滑缩放；切换画框时框体样式以 200 ms 交叉淡变。
- 每次按下「重新生成」，按钮图标旋转一周（500 ms）。按钮悬停时上移 1 px。画廊卡片在悬停与键盘聚焦时显现 2 px 酸性黄外框。
- prefers-reduced-motion：所有画布改以 final 模式渲染，跳过逐笔过程直接一次性绘制完成画面。禁用面板上浮、路由淡入、图标旋转与画框过渡动画。「重新生成」功能照常工作。

## 视觉与图像风格
全部艺术作品皆由本站代码在 Canvas 上实时绘制，不存放任何静态艺术成品图。六组艺术配色板严格按以下顺序排列（首位为背景色，后四位为墨色）：0 熔炉（Furnace）：#2A0636、#FF2E63、#FFB800、#FF7A1A、#FFF1D6。1 墨潮（Ink Riot）：#160A33、#FF4D3D、#E6FF2E、#14E0C8、#F4EFFF。2 深礁（Deep Reef）：#03203A、#14E0C8、#2E7BFF、#E6FF2E、#FF6FB5。3 酸花（Acid Bloom）：#0B2A16、#C8FF00、#00E58A、#FF4D9D、#F6F7D8。4 极光蓝（Ultra）：#1B10A8、#FF5A36、#FFE500、#39F3D0、#F2F0FF。5 炽纸（Hot Paper）：#FF4D3D、#160A33、#E6FF2E、#1B10A8、#FFF4E8。全站仅有的摄影素材是三张生成的纪实风格照片，表现虚构艺术家与其工坊，均饰以 1 px 酸性黄细框。墙面场景与 favicon 均采用 SVG 绘制。

## 品牌语气
冷峻、精确、略带幽默。像一间勤于记录实验笔记的工坊。短句为主，用真实数字说话，不讲玄虚艺术黑话，不谈“魔法”。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/generative-art-studio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
