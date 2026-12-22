---
name: "家政服务报价落地页"
name_en: "Home Services Quote Landing Page"
colors:
  paper: "#FFFFFF"
  mist: "#F1F4F8"
  navy: "#13293F"
  navy_soft: "#1D3A57"
  ink: "#17222E"
  slate: "#5B6B7B"
  rule: "#DCE2EA"
  orange: "#E8622A"
  orange_deep: "#C94E1D"
  orange_pale: "#FBE3D6"
  good: "#2E7D5B"
typography:
  display_h1_h2_h3_service_names_price_figures_the_wordmark_phone_numbers_in_large_sizes: { family: "Barlow Condensed", weights: [600, 700] }
  text_and_ui_body_eyebrows_buttons_nav_form_fields_captions_numbers_font_variant_numeric_tabular_nums_for_prices_and_estimates: { family: "Barlow", weights: [400, 600] }
spacing: "8px 基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号规范：H1 clamp(46px, 7vw, 96px) Barlow Condensed 700、行高 0.98、大写、字距 0.005em；H2 clamp(34px, 4.4vw, 58px) Barlow Condensed 700 大写；H3 24px Barlow Condensed 700；导语 Barlow 400 18px/1.65；正文 Barlow 400 16px/1.7（最大宽度 64ch）；眉标 Barlow 600 12px 大写、字距 0.16em 岩灰蓝，前方配 24px × 2px 工程橙短线及 12px 间距；图注 Barlow 400 13px 岩灰蓝。按钮：高 54px、左右内边距 28px、Barlow 600 15px 大写、字距 0.08em；主按钮工程橙底配纸白字；次按钮 1px 墨色边框配墨色字（在深海蓝背景上为 1px 纸白边框配纸白字）；小按钮高 40px。输入框：高 52px、1px 细线灰边框、浅雾填充、16px Barlow，聚焦边框变工程橙。电话链接：Barlow Condensed 700 26px、tabular-nums。全局焦点环：2px 工程橙外轮廓加 3px 偏移。"
radius: "卡片、按钮、输入框、标签、照片与估价器面板统一 10px。仅药丸标签、徽章与脉动圆点使用 999px。"
---

# 家政服务报价落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FFFFFF` — 页面主背景、卡片与估价器面板。
- **浅雾** `#F1F4F8` — 交替区块背景（服务、流程）、输入框填充与选项标签。
- **深海蓝** `#13293F` — 首屏背景、顶栏表面、页脚、紧急条文字及照片叠加层（以 rgba(19,41,63,x) 使用）。
- **柔海蓝** `#1D3A57` — 深海蓝底色上的悬停面、估价器已选步骤填充与深色边框。
- **墨色** `#17222E` — 浅色背景上的标题、正文与图标颜色。
- **岩灰蓝** `#5B6B7B` — 次要文本、图注、眉标与禁用态（45% 不透明度）。
- **细线灰** `#DCE2EA` — 1px 细分割线、卡片边框、输入框边框与地图等高线。
- **工程橙** `#E8622A` — 唯一主点缀色：紧急顶条背景、主行动按钮、价格数字、选中标签、焦点轮廓与地图图钉。
- **深橙** `#C94E1D` — 主按钮悬停与按压态。
- **浅橙** `#FBE3D6` — 估价结果面板背景、徽章填充与服务卡片悬停着色。
- **确认绿** `#2E7D5B` — 成功状态：邮编覆盖打勾、表单已保存打勾与保障勾选标记。

## 字体排版
- **展示字体：H1、H2、H3、服务名称、价格数字、文字标志、大号电话号码** — Barlow Condensed（OFL），字重 600/700。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、导航、表单字段、图注与数字（价格与估价启用 font-variant-numeric: tabular-nums）** — Barlow（OFL），字重 400/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号规范：H1 clamp(46px, 7vw, 96px) Barlow Condensed 700、行高 0.98、大写、字距 0.005em；H2 clamp(34px, 4.4vw, 58px) Barlow Condensed 700 大写；H3 24px Barlow Condensed 700；导语 Barlow 400 18px/1.65；正文 Barlow 400 16px/1.7（最大宽度 64ch）；眉标 Barlow 600 12px 大写、字距 0.16em 岩灰蓝，前方配 24px × 2px 工程橙短线及 12px 间距；图注 Barlow 400 13px 岩灰蓝。按钮：高 54px、左右内边距 28px、Barlow 600 15px 大写、字距 0.08em；主按钮工程橙底配纸白字；次按钮 1px 墨色边框配墨色字（在深海蓝背景上为 1px 纸白边框配纸白字）；小按钮高 40px。输入框：高 52px、1px 细线灰边框、浅雾填充、16px Barlow，聚焦边框变工程橙。电话链接：Barlow Condensed 700 26px、tabular-nums。全局焦点环：2px 工程橙外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签、照片与估价器面板统一 10px。仅药丸标签、徽章与脉动圆点使用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显隐与结果更新；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于手风琴与选择器切换。沉稳果断，不轻浮。
- 入场显隐：被 <Reveal> 包裹的区块初始状态为 opacity 0、translateY(16px)，进入视口 15% 时以 600ms --ease-out 归位（Motion whileInView，viewport once）。同级子元素错开 70ms（index 属性）。
- 紧急顶条：「24/7」旁配一枚工程橙脉动圆点（缩放 1 至 1.3，1400ms 循环，减弱动态下暂停）；顶条本体在加载 300ms 后向下 100% 滑入就位。
- 估价器：每次选择在 120ms 内填充标签，同时估价面板数字平滑过渡至新区间——价格在 500ms --ease-io 内于新旧值间计数变化，预计耗时徽章淡入淡出切换。切换步骤时面板内容水平滑动 16px，260ms --ease-io（AnimatePresence mode 'wait'）。
- 邮编查询器：提交后 CSS 绘制环形加载器旋转固定 700ms，随后结果卡片上移 12px——覆盖前缀显示确认绿打勾与「已覆盖 — 所属社区」，否则显示工程橙「请致电确认」卡片。
- 服务卡片：悬停上浮 4px，价格数字上跳 2px；工程橙「起步价」横线宽度由 0 伸展至 24px。
- 服务区域图：滚动进入视口时，半径圆圈在 900ms 内完成描边绘制（stroke-dashoffset 归零），随后服务车图钉以 100ms 间隔依次弹出，已覆盖邮编圆点淡入。
- 客户评价：卡片悬停上移 8px；星级行在首次进入视口时于 400ms 内从左至右点亮为工程橙。
- 顶栏：在深海蓝首屏上方背景透明配纸白字；滚动 40px 后转为 96% 不透明度纸白底色、墨色字、1px 细线灰底边框并显现小号工程橙「拨打电话」按钮，过渡 250ms。紧急顶条始终居其上方（两行吸顶堆叠）。
- 文字链接：.link-draw 在悬停与 focus-visible 时于 250ms --ease-out 内将 1px currentColor 下划线宽度由 0% 延展至 100%。
- prefers-reduced-motion: reduce — 禁用顶条滑入、脉动、数字计数、描边绘制、错峰图钉与布局动画（直接呈静止态），保留颜色与边框悬停变化。需在 index.css 中使用 @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
仅使用真实纪实风工地摄影，全部六张均为本模板统一风格拍摄：自然日光、深海蓝与白色主调搭配工程橙工具点缀、整洁的作业现场、细腻颗粒感。绝不出现人物、人脸或手部，仅拍摄服务车、工具、安装成品、管件与细节。车辆、工具及配件上不得出现可读文字、商标或品牌标识。所有照片均使用 object-fit cover 与素材中指定的 object-position，10px 圆角、无阴影；浅雾背景上的照片加 1px 细线灰描边。图注使用 Barlow 13px 岩灰蓝。代码绘制元素：网站图标、文字标志（纯排印）、虚构保障徽章（简约几何图形——盾牌、圆环、对勾、时钟，绝不仿造真实认证机构徽标）、区域地图、选项标签与估价器面板。图标仅使用 lucide-react，线宽 1.75。

## 品牌语气
朴实、干脆、坦诚，像一位靠谱的调度员。多用简短陈述句与具体数字（分钟、金额、年限），不用感叹号，不空喊缺乏细节的「家族经营」套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/home-services-quote-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
