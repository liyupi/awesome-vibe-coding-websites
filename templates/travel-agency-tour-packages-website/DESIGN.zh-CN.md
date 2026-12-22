---
name: "旅行社旅游套餐网站"
name_en: "Travel Agency Tour Packages Website"
colors:
  paper: "#F6F2E9"
  vellum: "#EFE9DC"
  card: "#FCFAF4"
  navy: "#163A4A"
  navy_soft: "#215063"
  slate_blue: "#5C7385"
  coral: "#D96A4B"
  coral_deep: "#BC5539"
  sand: "#C9A227"
  rule: "#DDD5C4"
typography:
  display_h1_h2_h3_tour_names_day_titles_prices_in_large_sizes_the_wordmark: { family: "Lora", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_nav_form_fields_itinerary_body_numbers_font_variant_numeric_tabular_nums_for_prices_and_days: { family: "Public Sans", weights: [400, 600, 700] }
spacing: "8px 基准单位。容器最大宽度 1240px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号阶梯：H1 为 clamp(46px, 6.8vw, 92px) Lora 500，行高 1.04；H2 为 clamp(32px, 4.2vw, 56px) Lora 500，行高 1.08；H3 为 24px Lora 600；标题中斜体短语用 Lora 500 italic（在 content.ts 中以 *星号* 标记并渲染为 <em>）；导语 Public Sans 400 18px / 1.7（深海蓝 88%）；正文 Public Sans 400 16px / 1.7（最大宽度 64ch）；眉标 Public Sans 700 12px 大写、字距 0.18em、板岩蓝，前方配 24px × 2px 珊瑚橙横线与 12px 间距；图注 Public Sans 400 13px 板岩蓝。按钮：高 50px，左右内边距 26px，Public Sans 700 14px 字距 0.04em；主按钮珊瑚橙底配卡片白字，次按钮 1px 深海蓝描边配深海蓝字；小按钮高 38px。输入框：高 50px，1px 细线灰边框，卡片白底，16px Public Sans，聚焦边框珊瑚橙。全局焦点环：2px 珊瑚橙外框配 3px 偏移。"
radius: "卡片、按钮、输入框、筛选胶囊、照片、手风琴与表单面板均为 10px。仅难度/天数胶囊、步进器按钮与地图站点圆点使用 999px 全圆。"
---

# 旅行社旅游套餐网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白 Paper** `#F6F2E9` — 所有页面的主背景色。
- **羊皮米 Vellum** `#EFE9DC` — 交替区块背景（筛选栏、行程区）、悬停填充与图片槽底色。
- **卡片白 Card** `#FCFAF4` — 卡片表面（路线卡、手风琴面板、表单面板）与输入框填充色。
- **深海蓝 Navy** `#163A4A` — 标题与正文主色、页脚背景、首屏照片遮罩（以 rgba(22,58,74,x) 使用）及已选筛选标签。
- **柔海蓝 Navy Soft** `#215063` — 深海蓝上的悬停面、手风琴展开态底色及地图水域填充。
- **板岩蓝 Slate Blue** `#5C7385` — 次要文字、图注、眉标与禁用态筛选项（45% 不透明度）。
- **珊瑚橙 Coral** `#D96A4B` — 唯一强调色：主按钮、价格、邮戳、已选团期、焦点环及地图上的路线线条。
- **深珊瑚 Coral Deep** `#BC5539` — 主按钮悬停与按下状态。
- **沙金 Sand** `#C9A227` — 低调的辅助色：评价星级、地图指南针高光与「下期发团」标记，绝不用于正文。
- **细线灰 Rule** `#DDD5C4` — 1px 分隔细线、卡片边框、输入框边框与地图等高线。

## 字体排版
- **展示字体：H1、H2、H3、路线名称、每日标题、大号价格与文字标** — Lora（OFL），字重 500/600。请自托管字体文件。
- **正文与界面文字：正文、眉标、按钮、导航、表单字段、行程正文与数字（价格和天数使用 font-variant-numeric tabular-nums）** — Public Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1240px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号阶梯：H1 为 clamp(46px, 6.8vw, 92px) Lora 500，行高 1.04；H2 为 clamp(32px, 4.2vw, 56px) Lora 500，行高 1.08；H3 为 24px Lora 600；标题中斜体短语用 Lora 500 italic（在 content.ts 中以 *星号* 标记并渲染为 <em>）；导语 Public Sans 400 18px / 1.7（深海蓝 88%）；正文 Public Sans 400 16px / 1.7（最大宽度 64ch）；眉标 Public Sans 700 12px 大写、字距 0.18em、板岩蓝，前方配 24px × 2px 珊瑚橙横线与 12px 间距；图注 Public Sans 400 13px 板岩蓝。按钮：高 50px，左右内边距 26px，Public Sans 700 14px 字距 0.04em；主按钮珊瑚橙底配卡片白字，次按钮 1px 深海蓝描边配深海蓝字；小按钮高 38px。输入框：高 50px，1px 细线灰边框，卡片白底，16px Public Sans，聚焦边框珊瑚橙。全局焦点环：2px 珊瑚橙外框配 3px 偏移。
- 圆角：卡片、按钮、输入框、筛选胶囊、照片、手风琴与表单面板均为 10px。仅难度/天数胶囊、步进器按钮与地图站点圆点使用 999px 全圆。

## 动效语言
- 缓动曲线：入场与网格动画使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；手风琴、筛选与预订切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。不使用任何回弹效果。
- 滚动显影（Reveal）：被 <Reveal> 包裹的模块起始为 opacity 0、translateY(18px)，进入视口 15% 时在 800ms 内按 --ease-out 过渡到静止态（Motion whileInView，viewport once）。同级元素按 index 属性错开 80ms。
- 首屏照片：加载时在 2600ms 内按 --ease-out 从 1.06 缩放至 1.0；滚动时位移 0 至 10%（Motion useScroll，offset ['start start', 'end start']），同时标题淡出至 0.3。H1 逐行自 translateY(24px) 升起，错开 140ms；邮戳徽章自 -12deg 旋入并在 300ms 内落稳。
- 路线卡片：悬停时上浮 4px，照片放大至 1.03，价格微升 2px，底部的「查看行程」提示淡入显现。
- 列表筛选：卡片采用 Motion layout 与 AnimatePresence mode 'popLayout'；离开的卡片在 200ms 内淡出并缩至 0.97，留存卡片在 400ms 内按 --ease-io 顺滑补位；数量计数交叉淡换；零结果时淡入空状态提示（「暂无匹配路线——放宽一两个条件试试。」）与重置链接。
- 筛选栏：胶囊在 150ms 内填充深海蓝并切换卡片白文字；各分组标题（「地区」、「天数」、「价格」、「风格」）下方保留随当前激活组滑动的珊瑚橙短线（Motion layoutId）。
- 行程手风琴：单日行展开时高度由 0 过渡至 auto、不透明度由 0 至 1，耗时 340ms --ease-io；展开态日期胶囊填充珊瑚橙；Plus 图标旋转 45 度变为 X；单开模式，展开一项关闭其余项。
- 路线地图：进入视口时路线轨迹在 1200ms 内完成描边绘制（stroke-dashoffset 至 0），随后站点圆点以 120ms 错峰弹出并淡入地名标签，最后旋入邮戳。
- 预订表单：团期胶囊在 150ms 内完成选中切换；人数步进器数字微搏动；提交后表单滑出、RequestCard 上浮 16px 滑入（320ms --ease-io，AnimatePresence mode 'wait'）；预订编号（brandInitials + '-' + 四位数字）在 700ms 内逐字键入显现。
- 页眉：在首页首屏照片上方保持透明并配卡片白文字；滚动超过 40px 后在 250ms 内过渡为 94% 不透明暖纸白、backdrop-filter blur(10px)、深海蓝文字与 1px 细线灰底边。在 tours.html 与 tour.html 上从顶部起即保持实底状态。
- 文字链接：.link-draw 在悬停与 focus-visible 时，300ms 内自 0% 向 100% 展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 关闭首屏缩放与视差、邮戳旋转、描边绘制、数字跳动、逐字键入与布局重排动画（直接静止渲染）；保留颜色与边框悬停变化。在 index.css 中结合 CSS @media 与组件中的 Motion useReducedMotion 实现。

## 视觉与图像风格
仅使用真实摄影作品，开阔通透，六张图均为本模板统一风格定制：辽阔天际、冷调蓝绿配暖色光影点缀，纪实杂志质感与细腻胶片颗粒。画面绝不出现人物——聚焦峡湾、山路、垭口、海滨村落、铁道与港湾，无任何可读文字或标志。所有照片均应用 object-fit cover 及「素材」中指定的 object-position，圆角 10px，无阴影；位于暖纸白背景上的照片加 1px 细线灰描边。照片下方图注使用 Public Sans 13px 板岩蓝。代码绘制元素包括：favicon、纯字体文字标、圆形邮戳徽章、难度胶囊、路线地图（等高线、水域、路线、站点）、票根式确认卡与分隔线。图标仅限 lucide-react，描边宽度 1.5。

## 品牌语气
博学而朴实，就像行程第三天晚餐时健谈的好向导。给出具体细节（里程、时长、渡轮名称），对天气和膝盖带点轻巧幽默，杜绝「难忘之旅」式套话，不使用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/travel-agency-tour-packages-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
