---
name: "海滨房产中介网站"
name_en: "Coastal Real Estate Agency Website"
colors:
  sand: "#F6F1E9"
  shell: "#FFFDF9"
  sea_ink: "#13262F"
  driftwood: "#6B6359"
  hairline: "#E2D9CB"
  tide_teal: "#2F6F6A"
  tide_teal_dark: "#245652"
  coral: "#D9694A"
  sea_foam: "#DCE8E4"
  sea: "#BFD5D8"
typography:
  display_wordmark_h1_h3_prices_on_detail_page_big_stats_fraunces_variable_with_font_variation_settings_opsz_96_on_headings_40px_and_opsz_24_below_letter_spacing_0_02em_on_h1_h1_64_68_desktop_40_44_mobile_h2_44_50_desktop_32_38_mobile_h3_24_30: { family: "Fraunces", weights: [400, 500, 600] }
  text_body_17_28_ui_15_22_buttons_15_weight_600_nav_15_weight_500: { family: "Instrument Sans", weights: [400, 500, 600] }
  labels_and_figures_eyebrow_labels_12px_uppercase_letter_spacing_0_12em_facts_rows_plan_dimensions_map_labels_calculator_outputs_badge_text: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基础网格。容器最大宽度 1240px，左右内边距移动端 20px、桌面端 40px。区块间距桌面端 112px、移动端 72px。卡片网格间距桌面端 28px、移动端 20px。卡片内边距 20px。页眉高桌面端 72px、移动端 64px。"
radius: "卡片与图片 14px（卡片内照片仅顶部双角圆角）；按钮与输入框 10px；标签与徽标 999px；首屏搜索栏 16px；灯箱大图 6px。"
---

# 海滨房产中介网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **细沙米 Sand** `#F6F1E9` — 页面主背景
- **贝壳白 Shell** `#FFFDF9` — 卡片、筛选栏、表单输入框、侧边栏
- **深海墨 Sea ink** `#13262F` — 正文、标题、深色横幅带（市场统计、估价区、页脚）、「已售」徽标、94% 不透明度灯箱遮罩
- **浮木褐 Driftwood** `#6B6359` — 次要文字、图注、房源参数标签
- **细线砂 Hairline** `#E2D9CB` — 1px 边框、表格线、分割线、户型图内墙线
- **潮汐青 Tide teal** `#2F6F6A` — 主按钮、链接、激活筛选标签、「在售」徽标、焦点环、房贷本金条、地图街道高亮
- **深潮汐青 Tide teal dark** `#245652` — 按钮悬停与按下状态
- **珊瑚橙 Coral** `#D9694A` — 「洽谈中」徽标、地图房源定位点、已收藏红心填充、房贷利息条
- **海沫绿 Sea foam** `#DCE8E4` — 地图陆地、社区标签、户型图房间悬停填充、空状态插画底圆
- **浅海蓝 Sea** `#BFD5D8` — 地图水域、户型图外墙窗洞标记

## 字体排版
- **展示字体：文字标识、H1–H3、详情页售价、大号统计数字。Fraunces Variable 在字号 ≥ 40px 标题启用 font-variation-settings 'opsz' 96，以下用 'opsz' 24；H1 字距 -0.02em。H1 桌面端 64/68、移动端 40/44；H2 桌面端 44/50、移动端 32/38；H3 24/30。** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **正文字体：正文 17/28、界面文案 15/22、按钮 15px 字重 600、导航 15px 字重 500。** — Instrument Sans（OFL），字重 400/500/600。请自托管字体文件。
- **标签与数值：眉标 12px 全大写字距 0.12em、房源参数行、户型图尺寸、地图标签、房贷计算结果、状态徽标。** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。容器最大宽度 1240px，左右内边距移动端 20px、桌面端 40px。区块间距桌面端 112px、移动端 72px。卡片网格间距桌面端 28px、移动端 20px。卡片内边距 20px。页眉高桌面端 72px、移动端 64px。
- 圆角：卡片与图片 14px（卡片内照片仅顶部双角圆角）；按钮与输入框 10px；标签与徽标 999px；首屏搜索栏 16px；灯箱大图 6px。

## 动效语言
- 滚动显现：每个区块在进入视口 15% 时由 opacity 0 和 translateY(16px) 平滑归零，时长 600ms，cubic-bezier(0.2, 0.7, 0.2, 1)；网格子项交错 80ms；仅触发一次。
- 首屏：加载时背景图在 1600ms 内以 ease-out 从 1.06 缩至 1；主标题与搜索栏分别在加载后 200ms 和 350ms 上移淡入。
- CountUp：市场统计数字首次进入视口时在 1200ms 内以 easeOutCubic 从 0 递增至终值，使用等宽数字。
- 卡片：悬停时照片在 500ms 内缩至 1.04，卡片在 250ms 内获得 0 12px 32px rgba(19,38,47,0.10) 阴影并上浮 translateY(-2px)。
- 筛选：结果变更时网格卡片由 opacity 0 在 250ms 内淡入，交错 40ms；匹配套数即时更新。
- 灯箱：遮罩 200ms 淡入，图片 250ms 内由 0.98 缩放淡入至 1；切换照片时 200ms 交叉淡变。
- 户型图切换楼层标签时 SVG 在 200ms 内交叉淡变；悬停房间时 150ms 内填充海沫绿。
- 房贷计算器：数值变动时本金/利息占比条宽度在 300ms 内平滑过渡。
- 表单确认状态以 250ms 淡入替换表单，勾选图标在 400ms 内绘出描边。
- prefers-reduced-motion：禁用所有位移动画、禁用数字递增（直接显示终值）、禁用首屏缩放；仅保留即时状态切换。

## 视觉与图像风格
真实摄影让中介网站具备可信的营业质感。包含十张匿名真实住宅外观实拍（CC0 / 公有领域，来自 Flickr 与 Wikimedia Commons）、一张用于小镇介绍区块的 CC0 海湾实拍，以及六张为本模板托管的 AI 生成摄影：港口首屏主图与五张共享室内图（客厅、厨房、主卧、浴室、阳光花房），供所有房源图集共用。房源卡片照片统一 4:3 裁切，object-fit cover，object-position center 60%。其余视觉元素全部用代码绘制：户型平面图、街区地图、空状态屋形线稿、经纪人字母徽章、各社区均价柱状图与 favicon（32×32 SVG，潮汐青圆角方块内含白色斜顶老屋轮廓）。所有图片均不得出现人物，且不得露出清晰招牌、门牌号或品牌名。

## 品牌语气
沉稳、在地、具体，宛如一家在同一片街区深耕二十年的老牌中介。语句简短、数字扎实，绝不使用夸张词汇（禁用「惊艳」「梦想之家」「奢华海居」）。价格与事实始终精准无误。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/coastal-real-estate-agency-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
