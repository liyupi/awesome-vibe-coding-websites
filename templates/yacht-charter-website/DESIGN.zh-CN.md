---
name: "游艇租赁网站"
name_en: "Yacht Charter Website"
colors:
  navy: "#12263A"
  navy_raised: "#1B3350"
  white: "#FCFBF7"
  deck_line: "#D8DCE0"
  deck_gray: "#8C959D"
  brass: "#B98F4E"
  brass_light: "#D3AC6C"
  ink: "#1B2B3A"
  haze: "#9FB4C2"
typography:
  display_and_body_headlines_card_names_copy_crisp_sans_labels_uppercase_tracked_0_14em: { family: "Archivo", weights: [400, 500, 600, 700] }
  mono_every_measurable_thing_spec_lines_filters_prices_stop_numbers_notes_deck_gray_labels: { family: "Roboto Mono", weights: [400, 500, 700] }
spacing: "海图桌般规整有序：区块桌面端上下内边距 py-28（112px）、移动端 py-20；内容容器 max-w-6xl，左右内边距 px-6/px-10；纸白面板内边距 28px 并配 1px deckline 边框；规格行置于细线上，等宽单元格内边距 14px；航线海图面板占满内容宽度。"
radius: "如舰船般克制利落：面板、卡片与照片 6px；两枚主 CTA 与筛选胶囊 999px 全圆角；SVG 船体与甲板分区保持 4px 圆角。"
---

# 游艇租赁网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海藏青 Navy** `#12263A` — 两页共用的页面主底色——深邃航海藏青。
- **抬升藏青 Navy raised** `#1B3350` — 藏青底上的悬停色、筛选胶囊底色、页脚色带。
- **纸白 White** `#FCFBF7` — 面板、船队卡片、规格表、甲板平面图与航线海图——宛若海图纸张。
- **甲板细线 Deck line** `#D8DCE0` — 纸白上的细线：表格横线、卡片边框、SVG 甲板描边。
- **甲板灰 Deck gray** `#8C959D` — 纸白上的等宽标签与藏青上的次级文字；SVG 陆地与甲板填充。
- **黄铜色 Brass** `#B98F4E` — 唯一强调色：航线与停靠编号、价格、主按钮、引出线、激活态筛选胶囊。
- **浅黄铜 Brass light** `#D3AC6C` — 黄铜悬停与强调态；摄影图上的首屏眉标。
- **墨蓝 Ink** `#1B2B3A` — 纸白上的主文字色——用于标题与正文的深藏青墨色。
- **海雾蓝 Haze** `#9FB4C2` — 藏青上的次级文字：图注、示例声明与元信息行。

## 字体排版
- **展示字与正文 — 标题、船名、正文（利落无衬线体；英文标签全大写配 0.14em 字距）** — Archivo（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽字 — 一切可量化数据：规格参数、筛选器、价格、停靠编号、附注（甲板灰标签）** — Roboto Mono（Apache-2.0），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：海图桌般规整有序：区块桌面端上下内边距 py-28（112px）、移动端 py-20；内容容器 max-w-6xl，左右内边距 px-6/px-10；纸白面板内边距 28px 并配 1px deckline 边框；规格行置于细线上，等宽单元格内边距 14px；航线海图面板占满内容宽度。
- 圆角：如舰船般克制利落：面板、卡片与照片 6px；两枚主 CTA 与筛选胶囊 999px 全圆角；SVG 船体与甲板分区保持 4px 圆角。

## 动效语言
- 船队重排：AnimatePresence 配合 layout 动画——卡片滑行至新位置（350ms），被滤除卡片缩至 96% 并淡出（250ms）；等宽图注中的显示数量即时更新。
- 航线海图：切换行程时黄铜虚线航线在 300ms 内交叉淡变，编号停靠圆点以 60ms 错峰弹出；海岸线保持静止。
- 首屏：摄影图以 0.06 倍滚动速率视差移动（全站唯一视差）并在 2.5s 内从 1.03 平缓落定至 1；等宽标签早于主标题 120ms 出现。
- 甲板平面图：首次入屏时客舱矩形以 80ms 错峰淡入；引出线在 400ms 内绘出。
- 滚动显影：区块与卡片通过 Motion whileInView（仅触发一次）以 100ms 错峰上浮淡入（y 20→0，700ms cubic-bezier(0.16,1,0.3,1)）。
- prefers-reduced-motion：布局重排与航线切换变为瞬时，关闭视差与缩放落定，所有显影改为 200ms 纯透明度淡入。

## 视觉与图像风格
同一片海，同一束光：正午澄澈光线下的明快地中海风格游艇摄影——湛蓝海水映衬纯白船体、海平线泛起淡盐雾、利落航海反差与干净构图。涵括抛锚与航行中的游艇、配黄铜五金的柚木甲板，以及航拍无名海岸线；船员仅作远景剪影，无任何可辨认人脸。画面中严禁出现可读文字、Logo 及任何旗帜或舰旗。六张摄影图由 VibeFather 生成并下载至 public/images。

## 品牌语气
如海图桌般精准而带海盐气息：简短陈述句、等宽数字，不靠堆砌形容词抢夺摄影风头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/yacht-charter-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
