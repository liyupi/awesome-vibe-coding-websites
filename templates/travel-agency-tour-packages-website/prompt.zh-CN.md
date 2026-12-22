> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 旅行社旅游套餐网站

严格按照以下说明构建此网站。用你自己的值替换 [VARIABLES]；其余内容保持不变。

## 简介
为创立于 [FOUNDED] 年的小团旅行社 [BRAND] 构建一套三页式网站，运营覆盖 [DESTINATIONS] 的行程，每团人数上限为 [GROUP_MAX] 人。网站须具备真实旅行社官网的完整体验：包含精选路线与品牌优势的首页、支持多维组合筛选（地区、天数、价格、难度风格）并实时更新数量的路线列表页，以及每条路线专属的详情页——内含摘要信息条、逐日行程手风琴、SVG 路线地图、费用包含与不含清单，以及在浏览器端生成预订编号确认函的预订申请表单。页面包括：index.html、tours.html、tour.html?t=<slug>（无查询参数时默认展示第一条路线）。所有逻辑均在浏览器本地运行，不向任何服务器提交数据。

- 目标受众：35–65 岁已告别青旅与大巴跟团游的成熟旅行者——他们期待小团出行、地道向导、坦诚透明的每日行程与一目了然的报价。他们通常会在一周内对比三家机构，最终选择行程读起来像是活生生的人写出来的那一家。
- 目标：促成预订咨询。访客进入十秒内便能看清路线版图与小团规模；两分钟内即可细读逐日行程并查看发团日期。
- 语气风格：博学而朴实，就像行程第三天晚餐时健谈的好向导。给出具体细节（里程、时长、渡轮名称），对天气和膝盖带点轻巧幽默，杜绝「难忘之旅」式套话，不使用感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/lora (OFL-1.1)、@fontsource-variable/public-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板脚手架创建项目。在项目根目录放置三个真实 HTML 页面：index.html（入口 src/main-home.tsx）、tours.html（入口 src/main-tours.tsx）与 tour.html（入口 src/main-tour.tsx）。
  - vite.config.ts 配置：base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), tours: resolve(__dirname, 'tours.html'), tour: resolve(__dirname, 'tour.html') } } }。不要将 src/ 复制进 dist/。
  - 通过 PostCSS 接入 Tailwind 3.4（tailwindcss + postcss + autoprefixer），content 设为 ['./index.html', './tours.html', './tour.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部色值以短横线命名法添加到 theme.extend.colors（paper, vellum, card, navy, navy-soft, ink, slate-blue, coral, coral-deep, sand, rule），配置 fontFamily：display ['Lora', 'Georgia', 'serif']，sans ['Public Sans Variable', 'system-ui', 'sans-serif']。设置 borderRadius DEFAULT 为 10px，并添加 maxWidth { container: '1240px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/lora/500.css'、'@fontsource/lora/600.css'、'@fontsource/lora/500-italic.css' 与 '@fontsource-variable/public-sans'；三个入口文件均导入 src/fonts.ts 与 src/index.css。
  - 目录结构：src/content.ts（强类型存放全部文案、数字、路线、每日行程、发团日期、筛选项、评价与图片路径）、src/lib/brand.ts（brandSlug 为 [BRAND] 小写并将连续非字母数字字符替换为 '-'，另含 brandInitials 与 emailDomain = 去除连字符的 brandSlug + '.com'）、src/lib/storage.ts（使用 try/catch 封装的安全 localStorage 读写，键名以 brandSlug + ':' 为前缀）、src/lib/tour.ts（从 location.search 解析 'tour.html?t=<slug>' 并返回匹配路线或默认第一条，永不出现 404）、src/lib/filters.ts（实现 applyFilters(tours, { region, length, price, style })，分段标准定义在 content.ts 中）。
  - 状态管理：src/store/request.ts 是一个基于 useSyncExternalStore 的轻量外部 store，保存预订草稿 { tourSlug, departure, travelers, name, email, note } 及每条路线的提交状态，持久化到 localStorage 键 brandSlug + ':request:<tourSlug>'。
  - src/components/ 组件划分：Header.tsx、MobileMenu.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、StampBadge.tsx（代码绘制圆形邮戳）、Footer.tsx；首页：Hero.tsx、Featured.tsx（TourCard.tsx）、WhyUs.tsx、Testimonials.tsx；列表页：ToursMasthead.tsx、FilterRail.tsx（RegionPicker, LengthPicker, PricePicker, StylePicker）、ResultsGrid.tsx（含空状态）；详情页：TourHero.tsx、SummaryStrip.tsx、Itinerary.tsx（DayAccordion.tsx）、RouteMap.tsx（内联 SVG）、Inclusions.tsx、BookingForm.tsx（DepartureSelect.tsx, TravelersStepper.tsx, RequestCard.tsx）、NextTour.tsx。src/pages/Home.tsx、Tours.tsx、Tour.tsx 负责组合渲染，每个页面都包含 Header 与 Footer。
  - 首次构建前，使用 curl -L -o 将「素材」下列出的所有图片按指定文件名下载至 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」要求编写 public/favicon.svg。三个 HTML 文件均设置 lang 属性、<meta name='theme-color' content='#F6F2E9'> 与 <link rel='icon' href='./favicon.svg' type='image/svg+xml'>。页面标题：index.html 为 '<title>[BRAND] — [DESTINATIONS]小团深度游</title>'，tours.html 为 '<title>全部路线 — [BRAND]</title>'，tour.html 为 '<title>路线详情 — [BRAND]</title>'（详情页加载后将 document.title 更新为具体路线名称）。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含三个 HTML 文件、带哈希的 JS/CSS、woff2 字体文件、favicon.svg 与六张图片，总大小控制在 12 MB 以内。

## 变量
- [BRAND] — 旅行社名称（默认值：「北行漫径」）。虚构的小团旅行社品牌名，用于文字标、页面标题、页脚、邮箱（hello@ + 无连字符 brandSlug + .com）、localStorage 键名及预订编号前缀（首字母缩写，如 NT-8104）。不得使用真实旅行社或旅游品牌。
- [DESTINATIONS] — 目的地（默认值：「挪威、苏格兰与阿尔卑斯山」）。机构运营的三个地区，用顿号或逗号分隔。驱动地区筛选、首屏标语、八条路线的归属与路线地图。保持恰好三个地区；行程中的合作小镇、酒店与渡轮名称保持虚构感，公开地理名称（城市、渡轮航线）可采用真实地名。
- [FOUNDED] — 创立年份（默认值：「2013」）。四位年份，用于页脚、品牌优势条（「始于 [FOUNDED]」）及向导资历。
- [GROUP_MAX] — 团队人数上限（默认值：「12」）。数字形式的小团人数上限，驱动每条路线的摘要条、同行人数步进器最大值与优势介绍文案，建议保持在 8–16 之间。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/travel-agency-tour-packages-website 的小号「Template by VibeFather」链接（默认：开启；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的长度、语气与结构。布局、配色、字体与动效保持如下规范。
将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/travel-agency-tour-packages-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
