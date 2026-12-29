---
name: "传统大报新闻编排官网"
name_en: "Newspaper Broadsheet Editorial Site"
rounded: "none"
colors:
  warm_newsprint_paper: "#F3EFE4"
  dense_charcoal_ink: "#151412"
  heritage_crimson: "#991B1B"
  aged_rag_surface: "#EAE3D2"
  press_graphite: "#4A463F"
  hairline_rule: "#C8C0AE"
  archival_sepia_stock: "#EFE6D1"
  crisp_cotton_stock: "#FAF8F2"
typography:
  broadsheet_blackletter_masthead: { family: "UnifrakturMaguntia", weights: [400] }
  authoritative_broadsheet_headlines_drop_caps: { family: "Playfair Display", weights: [400, 600, 700, 800, 900] }
  multi_column_editorial_body_italics: { family: "Newsreader", weights: [400, 500, 600, 700] }
  edition_folio_ledger_tables_classifieds: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1320px] 报版版心内构建正宗大报铅印网格，四周由双层外框线界定，20px–24px 栏间距中央贯穿 1px 纵向细线，排版紧致有力，桌面端板块间隔 40px–56px（390px 移动端 32px）。"
radius: "全站严守纸质印刷 0px 直角规范（rounded-none）——摒弃一切 SaaS 圆角胶囊与悬浮阴影，纯粹依靠墨线边框与纸面色调层次建立秩序。"
---

# 传统大报新闻编排官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖新闻纸底** `#F3EFE4` — 默认哑光大报棉浆纸面，呈现温润典藏阅读舒适度与真实纸媒质感
- **浓炭油墨黑** `#151412` — 报头铭牌、主标题、双栏线、版画线条与正文油墨（在 #F3EFE4 上达 WCAG AAA）
- **复古深红** `#991B1B` — 深度调查眉标、装饰性深红细线、纸张激活标记与首字下沉点缀
- **做旧棉纸面** `#EAE3D2` — 侧栏专电框、市政晴雨表数据面板、报耳方框与复古分类广告底纹
- **铅印石墨灰** `#4A463F` — 清晰易读的记者署名、版画图注、版次页眉与文末脚注（在 #F3EFE4 上达 WCAG AA）
- **铅线细格灰** `#C8C0AE` — 锐利 1px 纵向分栏分割线、分类广告框线与报表细行线
- **典藏棕褐纸** `#EFE6D1` — 交互式纸张切换条中的暖棕复古档案纸选项
- **晨光棉纸白** `#FAF8F2` — 交互式纸张切换条中的洁净高亮晨报棉纸选项

## 字体排版
- **大报哥特体报头** — UnifrakturMaguntia（OFL），字重 400。请自托管字体文件。
- **权威大报主标题与首字下沉体** — Playfair Display（OFL），字重 400/600/700/800/900。请自托管字体文件。
- **多栏深度正文与斜体引文体** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **版次页眉、数据报表与分类广告等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 报版版心内构建正宗大报铅印网格，四周由双层外框线界定，20px–24px 栏间距中央贯穿 1px 纵向细线，排版紧致有力，桌面端板块间隔 40px–56px（390px 移动端 32px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的钢版雕刻风内联 SVG 报刊插图：以 #151412 浓炭交叉排线与点刻笔触搭配克制 #991B1B 深红标尺绘制（头版海港潮汐船闸与钟楼剖面图、天文台光学透镜版画、海事气压计与潮位曲线图以及报社印务徽章）——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：全站严守纸质印刷 0px 直角规范（rounded-none）——摒弃一切 SaaS 圆角胶囊与悬浮阴影，纯粹依靠墨线边框与纸面色调层次建立秩序。（规范档位：`none`）

## 动效语言
- 利落墨印过渡（200ms cubic-bezier(0.2, 0.8, 0.2, 1)），驱动纸张材质色温切换、分栏重排以及大报全文阅读抽屉开合。
- 主标题悬停延展复古深红细底线，交互焦点呈现锐利雕版墨线边框。
- 所有区块在首屏绘制即完整可见（严禁 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并全面遵循 prefers-reduced-motion。

## 品牌语气
克制、权威、富有文学素养且扎根实地调查——具体详实的海事与市政数据、虚构署名记者、严谨版次编号与沉静纸媒分寸，严禁出现任何公历年份或星期日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/newspaper-broadsheet-editorial-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
