> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 家庭酒庄与葡萄园网站

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节保持不变。

## 简介
为 [BRAND] 打造一个三页式网站。这是一家位于 [REGION]、自 [FOUNDED] 年起由 [FAMILY] 家族经营的酒庄，在自家山坡上种植 [VARIETIES]。网站必须呈现并具备真实庄园酒庄的质感与功能：葡萄园、葡萄串、酒窖与山坡的满幅实拍照片、庄园自有无标酒瓶实拍、带侧滑前端购物车与结账流程的在线酒铺、品鉴与庄园导览预约组件、时间轴形式的庄园故事、采收年历、葡萄酒俱乐部会员方案、含 SVG 手绘庄园地图的到访指南，以及首次访问时的年龄验证门禁。页面结构：`index.html`（首页）、`wines.html`（酒铺）、`visit.html`（品鉴与到访）。全部功能均在浏览器本地运行，不向任何外部发送数据。

- 目标受众：距 [REGION] 一日车程内计划周末出游的葡萄酒爱好者，以及全国各地复购酒款的往期访客与俱乐部会员。年龄大多在 30–65 岁之间，对酿造过程充满好奇，习惯在线购酒，且反感故作高深的品酒辞藻。
- 核心目标：在线销售单瓶酒款、精选组合箱与俱乐部会员资格，并提升品鉴室预约率。访客应在十秒内清楚了解酒庄位置、种植品种、酒款定价以及预约品鉴的方式；购物车与预约流程必须完整可靠、令人信赖。
- 语气风格：温暖、踏实、精准，宛如酿酒师站在谷仓门口与你娓娓道来。多用具体数字（英亩数、产量箱数、橡木桶陈酿月数、价格、营业时间），用平实直白的词句描述风味笔记，略带一点冷幽默。不堆砌未经解释的品酒行话，不用浮夸营销词，不使用感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource-variable/hanken-grotesk (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录放置三个真实 HTML 页面：`index.html`（入口 `src/main-home.tsx`）、`wines.html`（入口 `src/main-wines.tsx`）和 `visit.html`（入口 `src/main-visit.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), wines: resolve(__dirname, 'wines.html'), visit: resolve(__dirname, 'visit.html') } } }`。不要将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 接入 Tailwind 3.4（tailwindcss + postcss + autoprefixer），`content: ['./index.html', './wines.html', './visit.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册「设计规范」中的所有颜色（`parchment`、`parchment-deep`、`cream`、`ink`、`cellar`、`cellar-soft`、`muted`、`rule`、`oxblood`、`oxblood-deep`、`oxblood-light`、`olive`、`oak`、`sage`），`fontFamily` 设为 `display: ['Cormorant Garamond', 'Georgia', 'serif']`、`sans: ['Hanken Grotesk Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `2px`，并添加 `maxWidth: { container: '1320px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/cormorant-garamond/500.css'`、`'@fontsource/cormorant-garamond/600.css'`、`'@fontsource/cormorant-garamond/500-italic.css'` 和 `'@fontsource-variable/hanken-grotesk'`；三个入口文件均需导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义，集中存放全部三个页面的文案、数字、酒款、会员档位、时间轴条目、月份、体验项目、营业时间、常见问题解答、图片路径与 alt 文本）、`src/lib/brand.ts`（`brandSlug` = 将 [BRAND] 转为小写并将每段连续非字母数字字符替换为 `'-'`，若为纯中文可提供对应拼音/英文 slug；`brandInitials` = [BRAND] 各词首字母大写；`emailDomain` = 去除连字符的 `brandSlug` + `'.com'`）、`src/lib/storage.ts`（用 `try/catch` 封装的安全 `localStorage` 读写，键名均加 `brandSlug + ':'` 前缀）、`src/lib/useOpenNow.ts`、`src/lib/useReducedMotion.ts`（重新导出 Motion 的 `useReducedMotion`）、`src/lib/ics.ts`（生成 `.ics` 日历文件 Blob）。
  - 状态管理：`src/store/cart.ts` 是一个基于 `useSyncExternalStore` 的轻量外部 store，保存购物车条目 `{ id, kind: 'wine' | 'case' | 'membership', qty }` 并持久化到 `localStorage` 键 `brandSlug + ':cart'`，同时管理抽屉开合状态与结账步骤。任意页面均可调用 `addToCart(id, qty)` 与 `openCart()`。预约记录保存到 `brandSlug + ':bookings'`；年龄确认状态保存到 `brandSlug + ':age-ok'`。
  - `src/components/` 中的组件：`AgeGate.tsx`、`Header.tsx`、`MobileMenu.tsx`、`CartButton.tsx`、`CartDrawer.tsx`（`CartLines.tsx`、`CheckoutForm.tsx`、`OrderSuccess.tsx`）、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Photo.tsx`（图片 + 图注）、`QtyStepper.tsx`、`WineCard.tsx`、`OpenNowPill.tsx`、`Accordion.tsx`、`Footer.tsx`、`CtaBand.tsx`；首页组件：`Hero.tsx`、`EstateIntro.tsx`、`FeaturedWines.tsx`、`CellarBand.tsx`、`Timeline.tsx`、`HarvestCalendar.tsx`、`WineClub.tsx`、`VisitTeaser.tsx`；酒铺页组件：`WinesMasthead.tsx`、`FilterBar.tsx`、`WineGrid.tsx`、`MixedCases.tsx`、`ShippingStrip.tsx`；到访页组件：`VisitHero.tsx`、`Experiences.tsx`、`Booking/`（`BookingWidget.tsx`、`ExperiencePicker.tsx`、`MonthCalendar.tsx`、`TimeSlots.tsx`、`GuestStepper.tsx`、`DetailsFields.tsx`、`Summary.tsx`、`BookingSuccess.tsx`、`availability.ts`）、`HoursDirections.tsx`、`EstateMap.tsx`（内联 SVG）、`Faq.tsx`。由 `src/pages/Home.tsx`、`Wines.tsx` 与 `Visit.tsx` 组合拼装；每个页面都渲染 `AgeGate`、`Header`、`CartDrawer` 与 `Footer`。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将每张图片下载到 `public/images/`。构建过程本身绝不发起网络请求。
  - 按「素材」说明编写 `public/favicon.svg`。三个 HTML 文件均包含 `lang="zh-CN"`（或英文版 `lang="en"`）、`<meta name='theme-color' content='#F4EEE3'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。页面标题：`index.html` 为 `<title>[BRAND] — 位于[REGION]的家庭酒庄</title>`，`wines.html` 为 `<title>酒款 — [BRAND]</title>`，`visit.html` 为 `<title>到访与品鉴 — [BRAND]</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 目录包含三个 HTML 文件、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 及十三张图片，整体体积控制在 12 MB 以内。

## 变量
- [BRAND] — 酒庄名称（默认值：「云岭幽谷酒庄」）。虚构庄园名称。用于字标、页面标题、页脚、电子邮箱（`cellar@` + 去除连字符的 `brandSlug` + `.com`）、`localStorage` 键名，以及订单与预约编号前缀（如首字母缩写 `WH-4821`）。严禁使用真实酒庄名称。
- [FAMILY] — 家族姓氏（默认值：「马洛」）。酒庄拥有者的家族姓氏，驱动时间轴、首屏导语、庄园简介与品牌故事。所有名字均为与之匹配的虚构人名。
- [REGION] — 葡萄酒产区（默认值：「俄勒冈州威拉米特谷」）。庄园所在地，用于首屏眉标、页面标题、交通指南、配送说明与采收年历节奏。道路、小镇地址与溪流名称均保持虚构感，仅产区与州名可为真实地名。
- [VARIETIES] — 葡萄品种（默认值：「黑皮诺、霞多丽与灰皮诺」）。庄园种植的葡萄品种，驱动全部八款酒、地图上的葡萄园地块、组合箱、品鉴体验与常见问题。保持 3 个品种与 8 款酒（3 红、3 白、1 桃红、1 起泡，或最接近的组合）。
- [FOUNDED] — 家族购地年份（默认值：「1952」）。四位年份数字。驱动首屏眉标、字标副行「始于 [FOUNDED]」与第一条时间轴记录，后续时间轴年份按节奏顺延。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/family-winery-and-vineyard-website（默认值：yes；删除此行即可移除）

「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同的字数、语气与结构重写每一处标题、段落、标签与图片说明；版式、色彩、字体与动效规范保持不变。
将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键组织，以便日后替换内容而无需修改组件。

## 设计规范
### 色彩
- 羊皮纸白 Parchment `#F4EEE3` — 三个页面的主背景色、滚动后的顶部导航栏背景色、购物车抽屉背景色。
- 深羊皮纸色 Parchment Deep `#EAE1D2` — 交替区块背景（时间轴、预约组件、精选组合箱）、酒款卡片图片底槽、输入框填充色、列表行与月份单元格悬停底色。
- 奶油白 Cream `#FBF7F0` — 卡片表面（酒款卡片、体验卡片、预约摘要）、照片与深酒窖色背景上的文字颜色。
- 墨褐 Ink `#2A211C` — 浅色背景上的标题与正文、主描边按钮、图标颜色。
- 深酒窖黑 Cellar `#1E1714` — 葡萄酒俱乐部区块、页脚、年龄验证门禁、移动端菜单、照片暗角遮罩（以 `rgba(30,23,20,x)` 使用）。
- 柔酒窖褐 Cellar Soft `#2E2420` — 深酒窖黑背景上的会员档位卡片底色与细分隔线。
- 柔和灰褐 Muted `#6E6258` — 次要文本、图注、眉标、禁用日历日期（45% 不透明度）。
- 细线米灰 Rule `#D8CCBA` — 1px 细线、卡片边框、输入框边框、地图等高线、时间轴底线。
- 牛血红 Oxblood `#6B1F2A` — 唯一强调色：主按钮、价格、购物车徽标、选中状态、时间轴进度线、焦点外框、地图品鉴室与步行路线、红葡萄酒色点。
- 深牛血红 Oxblood Deep `#521722` — 主按钮悬停与按压状态。
- 浅牛血红 Oxblood Light `#C98B8F` — 深酒窖黑背景上替代牛血红的文字与线条色（价格、高亮会员档位边框）。
- 橄榄绿 Olive `#5E6340` — 克制的第二辅助色：采收年历中的生长期、地图上的葡萄园地块斜线填充、「有机种植」与「有货」标签、当前营业状态圆点。
- 橡木棕 Oak `#8C5E34` — 时间轴年份、采收年历中的成熟期、地图上的橡树林、小号数字。严禁用于正文。
- 鼠尾草灰绿 Sage `#9FAE9A` — 地图上的溪流线条与采收年历中的休眠期色条。

### 字体排版
- 展示字体（H1、H2、H3、酒款名称、时间轴年份、大号价格、风味描述斜体、品牌字标）：Cormorant Garamond (OFL)，字重 500/600
- 正文与界面字体（正文、眉标、按钮、导航、表单字段、表格、图注、数字，价格与营业时间启用 `font-variant-numeric: tabular-nums`）：Hanken Grotesk (OFL)，字重 400/500/600

### 布局与动效
- 间距与基础规范：8px 基准单位。内容容器最大宽度 1320px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 136px、1024px 以下 96px、640px 以下 80px。字号层级：H1 `clamp(48px, 7vw, 112px)` Cormorant Garamond 500，行高 0.98，字距 -0.01em；H2 `clamp(38px, 4.6vw, 72px)` Cormorant 500，行高 1.02；H3 28px Cormorant 600，行高 1.15；标题中的强调斜体短语采用 Cormorant 500 italic（在 `content.ts` 中以 `*星号*` 标记并渲染为 `<em>`）；导语段落 Hanken 19px / 行高 1.6，Ink 85% 不透明度；正文 Hanken 400 16px / 行高 1.7（最大行宽 62ch）；眉标 Hanken 600 12px 大写、字距 0.18em、Muted，前方配一条 24px × 1px 的 Oak 细线与 12px 间距；图注 Hanken 13px Muted。按钮：高 52px，内边距 `0 28px`，Hanken 600 14px 大写、字距 0.12em。主按钮：Oxblood 填充、Cream 文字。次按钮：1px Ink 边框、Ink 文字、透明底（位于照片上时改用 1px Cream 边框、Cream 文字）。小号按钮高 40px，内边距 `0 18px`，12px 字号。输入框：高 52px，1px Rule 边框，Cream 填充，16px Hanken，聚焦时边框变 Oxblood。全局焦点环：2px Oxblood 外轮廓加 3px 偏移（深色背景上用 Oxblood Light）。
- 圆角：卡片、按钮、输入框、筛选标签、照片与购物车抽屉边缘统一采用 2px——近乎方正。仅购物车数量徽标、营业状态圆点、酒类色点、数量步进按钮与地图停靠点标记使用 999px 全圆角。
- 动效：缓动曲线：`--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显现与抽屉过渡；`--ease-io` `cubic-bezier(0.65, 0, 0.35, 1)` 用于手风琴、月份切换与预约步骤。不出现任何回弹效果。
- 动效：显现（Reveal）：由 `<Reveal>` 包裹的区块初始状态为 `opacity: 0`、`translateY(20px)`，当进入视口 15% 时以 800ms `--ease-out` 过渡到静止位（Motion `whileInView`，`viewport={{ once: true }}`）。列表中的同级元素按 80ms 交错延迟（`index` 属性）。
- 动效：首屏照片（首页与到访页）：加载时图片在 2400ms `--ease-out` 内从 1.08 缩放至 1.0；随页面滚出首屏，图片沿纵轴从 0 平移至自身高度的 12%（Motion `useScroll` 监听 hero，offset `['start start', 'end start']`，配合 `useTransform`），标题区在同一区间内淡出至 opacity 0.2 并上移 -40px。H1 各行自加载后 200ms（或年龄门禁关闭后）起，从 `translateY(30px)`、`opacity: 0` 以 120ms 错峰浮现。
- 动效：宽幅影像带（首页 CellarBand、酒铺页刊头影像带）：视差滚动，容器 `overflow-hidden` 内的图片随自身滚动进度在高度的 -8% 至 8% 间移动。
- 动效：时间轴：叠在 1px Rule 底线上的 2px Oxblood 进度线随滚动向下延伸（`scaleY: 0 → 1`，`transform-origin: top`，对列表使用 `useScroll`，offset `['start 70%', 'end 60%']`）。进度线抵达每个条目时（条目进入视口 60%），该年份圆点填满 Oxblood。
- 动效：酒款卡片：悬停时酒瓶照片在 700ms `--ease-out` 内放大至 1.04，卡片边框转为 Ink。点击「加入购物车」时：按钮内容平滑切换为 Check 图标与「已加入」并保持 1400ms；顶栏购物车徽标在 400ms 内完成 `1 → 1.35 → 1` 弹性微缩并更新数字。
- 动效：购物车抽屉：Cellar 遮罩在 300ms 内淡入至 55% 不透明度；抽屉在 420ms `--ease-out` 内自右侧滑入（`x: 100% → 0`），关闭时以 320ms 反向退出。结账步骤以 16px 水平位移与交叉淡化在 260ms `--ease-io` 内切换（`AnimatePresence mode='wait'`）。删除条目时高度在 240ms 内平滑折叠。
- 动效：酒款网格筛选：卡片结合 Motion `layout` 与 `AnimatePresence mode='popLayout'`；退场卡片在 200ms 内淡出并缩放至 0.96，保留卡片在 400ms `--ease-io` 内平滑滑入新位置。
- 动效：手风琴（品鉴笔记、常见问题）：高度从 `0 → auto`、opacity 从 `0 → 1`，耗时 320ms `--ease-io`；Plus 图标顺时针旋转 45° 变为关闭叉号。
- 动效：采收年历：切换月份时，详情面板在 300ms `--ease-io` 内通过透明度与 12px 纵向位移交叉淡入；选中月份顶部的 2px Oxblood 指示条借助 Motion `layoutId` 在单元格间平滑滑移。
- 动效：预约组件：选择体验、日期或时段时，选中卡片的边框与填充在 150ms 内过渡；摘要总价在 400ms 内滚动计数至新金额；成功态以淡入替换原表单，并绘制一个路径从 `pathLength: 0 → 1`、耗时 600ms 的勾选圆环。
- 动效：顶部导航栏：在首屏照片之上呈透明底配 Cream 文字；向下滚动超过 40px 后，以 250ms 过渡切换为 94% 不透明度的 Parchment 底色、`backdrop-filter: blur(10px)`、Ink 文字与 1px Rule 底边。在 `wines.html` 上自顶部即保持实底样式。
- 动效：年龄验证门禁：首次加载时遮罩以 400ms 淡入；确认后卡片上移 16px 并淡出，遮罩在 500ms 内淡出，随后启动首屏动效。
- 动效：庄园地图：地图进入视口时，葡萄园地块以 100ms 错峰淡入，接着步行路线显现，四个停靠点标记从 `scale(0.6)` 弹出至 `1`（错峰 120ms）。悬停或聚焦的地块在 150ms 内恢复完全不透明并呈现 2px Ink 轮廓。
- 动效：文字链接：`.link-draw` 类在悬停与 `focus-visible` 时，以 300ms `--ease-out` 将 1px `currentColor` 下划线从 0% 延展至 100% 宽度。
- 动效：`prefers-reduced-motion: reduce` 降级：关闭首屏缩放与视差、影像带视差、H1 上浮、区块显现动画（直接静止呈现）、时间轴延伸（直接显示完整线条）、网格重排动画、地图错峰、数字递增与抽屉滑动（抽屉与遮罩 0ms 直接显现）。保留颜色与边框的悬停反馈。通过 `index.css` 中的 CSS `@media` 与组件内的 Motion `useReducedMotion` 共同实现。
- 图像与视觉风格：全部采用自然温暖的实拍照片：七张来自 Wikimedia Commons 的 CC0 照片（村落上方金色秋日山坡葡萄园、春日嫩绿藤蔓、挂枝黑皮诺葡萄串、拱顶瓶装酒窖、沐浴在黄昏暖光中的山坡葡萄园与白色农舍、春日修剪后的老藤、1880 年代历史档案葡萄园照片）以及六张专为此模板拍摄的照片（三张同样置放于石灰岩背景橡木板上的无标庄园酒瓶——红、白、桃红；橡木桶酒窖；谷仓品鉴室；露台品鉴酒组）。全程不出现人物面部，不出现可辨识酒标、徽标或招牌。每张照片均采用 `object-fit: cover` 并按「素材」给出的 `object-position` 构图，2px 微方圆角、无阴影；置于 Parchment 背景上的照片加 1px Rule 边框。图注位于图片下方，使用 Hanken 13px Muted。承托文字的照片叠加各区块指定的 Cellar 渐变遮罩。代码绘制元素：favicon、纯排印品牌字标、庄园地图、年历物候条、酒类色点、勾选圆环、分隔线。图标仅使用 `lucide-react`，描边宽度 1.5。

## 页面与区块
### 首页 (`index.html`)
1. **内容文件与文案规则** — 下方所有文案均基于默认值编写（[BRAND] = 云岭幽谷酒庄，[FAMILY] = 马洛，[REGION] = 俄勒冈州威拉米特谷，[VARIETIES] = 黑皮诺、霞多丽与灰皮诺，[FOUNDED] = 1952）。将全部文字、数字与列表写入 `src/content.ts` 并从中渲染，三个页面共享同一内容文件。若任意变量值发生变更，请同步重写所有标题、酒款、品鉴笔记、价格、时间轴条目、采收月份、会员档位、体验项目、路线指引、地图标注与常见问题解答，确保契合新庄园且真实可信，同时保持相同的结构、数量与篇幅。所有人物、酒款、道路、溪流与数据均为虚构。全站统一使用的庄园基础资料：地址「俄勒冈州阿米蒂镇云雀岭路 18450 号，邮编 97101」（18450 Larkspur Ridge Road, Amity, OR 97101）；电话 `(503) 555-0172`；邮箱 `cellar@` + `emailDomain`（如 `cellar@wexburyhollow.com`）；42 英亩种植面积，划分为四个地块；自 2011 年起有机耕作，2014 年获有机认证；年产量约 6,000 箱；山脊最高海拔 620 英尺；距波特兰市中心 50 分钟车程。品鉴室营业时间（时区 `America/Los_Angeles`）：周一 11:00–17:00，周二公休，周三至周四 11:00–17:00，周五至周六 11:00–19:00，周日 11:00–17:00。配送政策：统一运费 $15，满 6 瓶免运费，周一至周三发货，收货需年满 21 周岁成人签收。
   布局：无独立视觉输出。`content.ts` 导出带类型定义的对象：`estate`、`nav`、`ageGate`、`hero`、`estateIntro`、`wines`（全部八款，跨页共享）、`featuredWineIds`、`cellarBand`、`timeline`、`harvestMonths`、`club`、`visitTeaser`、`cases`、`shipping`、`winesFaq`、`experiences`、`booking`、`hours`、`directions`、`goodToKnow`、`mapFeatures`、`visitFaq`、`footer`、`images`。
2. **年龄验证门禁（全站共用）** — 首次访问时弹出，确认后不再显示；通过 `localStorage` 的 `brandSlug + ':age-ok' = '1'` 记住。卡片内容：小号字标「[BRAND]」（Cormorant 600，大写，字距 0.18em，16px），一条 40px 宽的 Oak 细线，H2 级提问「您是否已年满 21 周岁？」（Cormorant 500，44px），正文「进入本网站须达到法定饮酒年龄。我们仅询问一次，并将在当前设备上记住您的选择。」两枚并排按钮：主按钮「是的，我已年满 21 岁」与次按钮「尚未年满」。点击「尚未年满」后，按钮区域替换为「等满 21 岁再来做客吧。不过我们的庄园葡萄汁也相当不错。」及一条文字链接「我刚才点错了」（点击恢复原按钮）。底部小字说明：「进入即表示您认同理性饮酒。」
   布局：固定全视口遮罩，82% 不透明度的 Cellar 覆于页面之上（后方首屏仍隐约可见），z-index 置于最顶层。居中卡片宽 480px（移动端 `calc(100% - 40px)`），Cream 背景，内边距 48px（移动端 32px），文字居中，按钮高 52px，480px 以下通栏堆叠。开启期间锁定页面滚动。焦点锁定于卡片内部并默认落在主按钮上；按 Escape 不关闭。设置 `role='dialog'`、`aria-modal='true'`，并将 `aria-labelledby` 指向提问标题。
   动效：遮罩 400ms 淡入；确认后卡片上移 16px 并淡出，遮罩 500ms 淡出。减弱动态模式下瞬间完成。
3. **顶部导航栏（全站共用）** — 左侧：字标「[BRAND]」（Cormorant 600，20px，大写，字距 0.2em）配第二行「始于 [FOUNDED]」（Hanken 500，10px 大写，字距 0.24em），点击链接至 `./index.html`。中部导航（Hanken 500 14px）：「酒款」→ `./wines.html`、「到访」→ `./visit.html`、「庄园故事」→ `./index.html#story`、「葡萄酒俱乐部」→ `./index.html#club`。当前所在页面链接带 1px 下划线。右侧：小号次按钮「预约品鉴」→ `./visit.html#book`（1024px 以下隐藏）以及购物车按钮：Lucide `ShoppingBag` 22px 图标配数量徽标（18px Oxblood 圆点，Cream 11px Hanken 600 数字，为 0 时隐藏），`aria-label` 为「购物车，共 n 件商品」，点击打开购物车抽屉。
   布局：顶部固定，高度 80px（768px 以下 64px），内置容器，三段式 flex（字标居左、导航绝对居中、操作居右）。1024px 以下隐藏中间导航，并在购物车左侧显示 Lucide `Menu` 按钮；点击展开全屏 Cellar 菜单，纵向排列四个 40px Cormorant 500 Cream 链接（间距 24px）、主按钮「预约品鉴」、Hanken 14px 70% 不透明度 Cream 的地址与当日营业时间，以及右上角 `X` 关闭按钮。菜单锁定焦点，按 Escape 或点击链接后关闭。
   动效：透明转实底过渡同「设计规范」动效说明。移动端菜单 250ms 淡入，链接上浮 12px 并以 60ms 错峰。
4. **首屏 Hero** — 背景照 `hero-vineyard.jpg`。眉标（Cream，前导细线 60% 不透明度 Cream）：「家庭庄园 · [REGION] · 始于 [FOUNDED]」。两行式 H1：「生于同一片山坡，」/「*百步之外入瓶封存。*」导语（Cream 88% 不透明度，最大宽度 560px）：「自 1952 年起，马洛家族便一直在云雀岭耕耘。我们在 42 英亩有机坡地上种植黑皮诺、霞多丽与灰皮诺，在嵌入山体的酒窖里酿造每一款酒，并每周六天在老谷仓里开瓶待客。周二闭馆，只为去田埂间走走。」按钮：主按钮「选购酒款」→ `./wines.html`（配 Lucide `ArrowRight` 16px），照片上次按钮「预约品鉴」→ `./visit.html#book`。底部四栏庄园数据台账，每栏由大号数值（Cormorant 500 32px Cream）与下方标签（Hanken 12px 大写、字距 0.14em、Cream 70%）组成：「42 英亩」/「自 2011 年有机耕作」；「8 款酒」/「全部自产自酿」；「每周 6 天」/「品鉴开放，周二公休」；「$15」/「统一运费，满 6 瓶免邮」。
   布局：高度 `100svh`，`min-height: 680px`，`max-height: 1000px`。图片 `object-fit: cover`，`object-position: 50% 62%`。遮罩采用 `linear-gradient(180deg, rgba(30,23,20,0.45) 0%, rgba(30,23,20,0.10) 35%, rgba(30,23,20,0.25) 60%, rgba(30,23,20,0.78) 100%)`。内容块锚定在容器左下角、距台账上方 136px，最大宽度 820px。台账绝对定位在底部 `bottom: 0`，占满容器宽度，顶部 1px Cream/25% 边框，4 等分列配 1px Cream/25% 竖线，内边距 `24px 0 32px`。768px 以下：H1 字号 48px，台账改为 2×2 网格，按钮通栏堆叠，内容区位于台账上方 32px。
   动效：加载缩放、滚动视差、标题淡出与 H1 分行上浮同「设计规范」动效说明。台账四项在 H1 之后以 100ms 错峰淡入上浮。
5. **庄园简介** — `id='estate'`。眉标「关于庄园」。H2：「四十二英亩坡地，*由爱喝这杯酒的人亲手照料。*」第一段：「1952 年，沃尔特与露丝·马洛买下了云雀岭的一片榛子园和六十英亩牧羊草场。1968 年，他们的儿子亲手在南坡种下第一批自根黑皮诺。如今由孙辈西奥与伊内丝掌管庄园，南坡上的老藤比他们俩的年纪都大。」第二段：「我们坚持有机耕作、控制亩产、拂晓手工采摘，每年出品约 6,000 箱。绝不外购葡萄：每一瓶酒里的每一颗果实，都长在品鉴室抬眼可见的地方。」三项事实数据栏：「1968」/「首批葡萄藤栽种」；「620 英尺」/「山脊最高点」；「6,000」/「年产箱数」。文字链接「阅读我们的故事」配 `ArrowRight` → `#story`。配图 `vines-spring.jpg`，图注：「五月的南坡，萌芽两周后的葡萄藤。」
   布局：Parchment 背景。12 列网格：照片占第 1–6 列（宽高比 4/5，`object-position: 50% 55%`），文字占第 8–12 列并垂直居中。事实数据栏为三列，中间以 1px Rule 竖线分隔，数值 Cormorant 500 44px Ink，标签 Hanken 13px Muted，上下各留 40px 间距与 1px Rule 横线。1024px 以下改为纵向堆叠：文字在上，照片在下（宽高比 4/3）。
   动效：照片通过 `clip-path` 从 `inset(0 0 100% 0)` 展开至 `inset(0)`，耗时 1100ms `--ease-out`；文字区块错峰显现。
6. **精选酒款** — 眉标「酒窖甄选」。H2：「不妨从这三瓶喝起。」标题右侧文字链接：「查看全部八款酒」→ `./wines.html`。展示 `hillside-pinot`、`estate-chardonnay` 与 `rose` 三张 `WineCard`（具体数据见酒铺页「酒款网格」）。网格下方居中图注：「所有酒款 2–5 天送达。满 6 瓶即享免运费。」
   布局：Parchment 背景。标题行采用 flex 两端对齐、基线对齐，下方留 56px。3 列网格，间距 24px；1024px 以下 2 列，640px 以下 1 列。`WineCard` 结构与酒铺页完全一致，但不包含品鉴笔记手风琴。
   动效：卡片以 80ms 错峰显现；悬停与加入购物车反馈同「设计规范」动效说明。
7. **酒窖影像带** — 宽幅照片 `barrel-room.webp`。左下叠加文案：眉标（Cream）「地下酒窖」，Cormorant 500 italic 40px Cream 主句：「1994 年凿山而成。常年保持 58 华氏度，从未装过一台空调。」右侧叠加三项数据（数值 Cormorant 500 40px Cream，标签 Hanken 12px 大写 Cream 70%）：「212」/「只法国橡木桶」；「18 个月」/「创始人地块桶陈」；「58°F」/「全年自然恒温」。影像带下方图注：「倒桶日亮起暖灯的橡木桶酒窖。」
   布局：满幅无容器画框，桌面端宽高比 21/9，768px 以下 4/5（`object-position: 50% 50%`），`overflow: hidden`。遮罩采用 `linear-gradient(0deg, rgba(30,23,20,0.82) 0%, rgba(30,23,20,0.2) 55%, rgba(30,23,20,0) 100%)`。文字块位于容器内距底 56px 处；桌面端三项数据横向排在右侧，移动端置于主句下方（纵向堆叠，间距 16px）。图注置于画框下方的容器内，上边距 12px。
   动效：图片视差同「设计规范」动效说明；当区块进入视口 40% 时，数值在 1400ms `easeOutCubic` 内自 0 递增计数（`°F` 与 `个月` 后缀保持静态）。
8. **庄园故事时间轴** — `id='story'`。眉标「庄园故事」。H2：「三代人，*守望同一道山脊。*」段落：「长话短说：一片牧羊场变成了榛子园，又变成了葡萄园，而每一代人都留住了那座老谷仓。」档案照片 `archive-vineyard.jpg`，图注：「沃尔特最初栽种的那种高杯式老藤。1880 年代历史档案照片，公有领域。」六条纪事（年份、标题、正文）：1952 —「六十英亩地与一座干草谷仓」—「沃尔特与露丝·马洛以 $9,000 买下云雀岭的牧场和榛子园。那时谷仓已经立了三十年。」；1968 —「最初的四英亩」—「儿子亚瑟在南坡亲手一株株扦插自根黑皮诺。邻居都说山坡上种不熟葡萄。」；1979 —「首个年份」—「310 箱黑皮诺在谷仓里手工装瓶，周末拉去农夫市集，在皮卡车斗里卖完。」；1994 —「山腹中的酒窖」—「琼·马洛接手酿酒，在山脊下开凿橡木桶酒窖：全年恒温 58°F，无需压缩机制冷。」；2011 —「转向有机，终获认证」—「停用除草剂，行间种满覆土作物，冬天放四十只羊进园除草。2014 年正式通过有机认证。」；2023 —「第三代接棒」—「西奥与伊内丝用老谷仓原本的木梁将其改建为品鉴室，每周六天对外开放。」
   布局：Parchment Deep 背景。12 列网格。左侧第 1–5 列采用 `position: sticky; top: 120px`：依次放置眉标、H2、段落与档案照片框（宽高比 4/3，`overflow: hidden`，img `object-fit: cover` 并施加 `transform: scale(1.3)` 与 `transform-origin: 50% 45%`，以裁去原图的纸质装裱边缘与手写标题，滤镜 `sepia(0.25)`）及图注。右侧第 7–12 列为有序列表，在 `left: 7px` 处有一条 1px Rule 竖线并覆盖 Oxblood 进度线；每条纪事左内边距 48px、下间距 72px，在 `left: 0` 处有 15px 圆点（Parchment Deep 填充、1px Oak 边框；进度线到达时填满 Oxblood），年份用 Cormorant 500 56px Oak、行高 1，标题用 H3 Ink，正文 16px、最大行宽 46ch。1024px 以下左列取消吸顶并排在列表上方，照片占满 100% 宽度。
   动效：时间轴延伸与圆点填色同「设计规范」动效说明；每条纪事包裹 `<Reveal>` 显现。
9. **采收年历** — `id='calendar'`。眉标「葡萄园四季」。H2：「这个月，*山坡上正在忙什么。*」图例（四个 12×6px 色块配 Hanken 13px 标签）：休眠期（Sage）、生长期（Olive）、成熟期（Oak）、采收期（Oxblood）。十二个月份数据（简称、物候阶段、标题、正文、若此时到访提示）：1 月（Jan）— 休眠期 —「冬剪开始」—「我们手工将每株藤修剪至只留两根结果母枝。全员齐上阵也要剪上五周。」—「记得穿防滑靴，田间泥泞，谷仓里炉火正旺。」；2 月（Feb）— 休眠期 —「修剪与绑蔓」—「把母枝弯折并绑到铁丝上。羊群也将完成入春前最后一轮啃草。」—「仅周末开放珍藏酒款品鉴，平日我们都在田里。」；3 月（Mar）— 休眠期 —「伤流苏醒」—「树液上升，剪口渗出晶莹汁液。今年首批俱乐部配额也在此月寄出。」—「第二个周六举办会员自提聚会。」；4 月（Apr）— 生长期 —「萌芽」—「南坡最先冒出嫩绿新芽。遇到霜冻夜，总得有人睡在谷仓里看守。」—「葡萄园导览步行重新开放。」；5 月（May）— 生长期 —「疏梢」—「掰掉较弱的新梢，让每株藤少挂些果，成熟度更集中。」—「去年的桃红快售罄了，想喝趁早。」；6 月（Jun）— 生长期 —「开花」—「葡萄花极小，带着淡淡蜂蜜香。此刻若遇一场冷雨，便会决定今年收成。」—「周五与周六品鉴延长至 19:00。」；7 月（Jul）— 生长期 —「叶幕管理」—「摘除晨阳一侧的叶片，让果串沐浴光照又不至于晒伤。」—「露台最惬意的时节，坐式品鉴建议提前预约。」；8 月（Aug）— 成熟期 —「转色期」—「青果在大约两周内转为深紫。我们开始每天清晨下园尝葡萄。」—「参加葡萄园步行时，别忘了向向导讨几颗尝尝。」；9 月（Sep）— 采收期 —「采收季」—「黎明手工采摘，先收霞多丽与灰皮诺。压榨平台一直运转到天黑。」—「车道上常有拖拉机往来，空气里满是发酵果香。」；10 月（Oct）— 采收期 —「收官与压榨」—「创始人地块最后进厂。新酒入桶陈酿，第二批俱乐部配额发出。」—「第三个周六为典藏会员举办丰收晚宴。」；11 月（Nov）— 休眠期 —「落叶归根」—「藤叶染成金黄后纷纷飘落。我们在行间播下冬季覆土作物。」—「节日礼盒订单最晚发货至 12 月 14 日。」；12 月（Dec）— 休眠期 —「静谧酒窖」—「酒液在橡木桶中安眠。我们每周添桶，并试饮新年份原酒。」—「除周二与 12 月 24–26 日外每日照常开放。」详情面板侧图 `grapes-pinot.jpg`，图注：「八月下旬正值转色中期的黑皮诺果串。」
   布局：Parchment 背景。顶部行左标题、右图例（1024px 以下图例折行至标题下方）。月份条：带 `role='tablist'` 的 12 个按钮组成 12 列网格，单元格间以 1px Rule 分隔（1024px 以下为 6 列 × 2 行，640px 以下为 4 × 3）。每个单元格高 104px、内边距 16px：月份简称 Hanken 600 13px 大写、通宽 6px 物候阶段色条、物候阶段名 Hanken 12px Muted。选中单元格：Cream 填充、顶部 2px Oxblood 指示条（共享 `layoutId`）、`aria-selected='true'`。默认选中 `new Date().getMonth()` 对应的当前月份，并标一枚小号「当月」标签（Hanken 600 10px 大写 Oxblood）。支持方向键在月份间切换。下方间隔 48px 为详情面板（`role='tabpanel'`）：第 1–7 列展示文字（月份全称作眉标、36px H3 标题、18px 正文，以及 Hanken 600「若此时到访：」配对应提示），第 8–12 列放照片（宽高比 3/2，`object-position: 50% 60%`）。
   动效：选中指示条滑动与详情面板交叉淡入同「设计规范」动效说明。
10. **葡萄酒俱乐部** — `id='club'`。眉标（Cream 70%）：「葡萄酒俱乐部」。H2（Cream）：「加入*酒窖名录。*」段落（Cream 80%）：「俱乐部会员优先以更优惠的价格收到当季佳酿，由酿酒人亲自挑酒。每年三月、六月与十月配送。任意一期均可跳过，发一封邮件即可随时取消。」配图 `cellar-tunnel.jpg`，图注（Cream 60%）：「发售前静卧于老酒窖中的瓶装酒。」三个会员档位（名称、瓶数、年配送次数、价格、权益）：「山坡档（Hillside）」—「3 瓶」—「每年配送 3 次」—「每次 $99 起」— 权益：「全场订单享 9 折」、「每次到访免 2 位品鉴费」、「会员专属桃红配额」；「酒窖档（Cellar）」（角标「最受欢迎」）—「6 瓶」—「每年配送 3 次」—「每次 $189 起」— 权益：「全场订单享 85 折」、「每次到访免 4 位品鉴费」、「全场订单免运费」、「优先认购创始人地块酒款」；「典藏档（Library）」—「12 瓶」—「每年配送 2 次」—「每次 $420 起」— 权益：「全场订单享 8 折」、「每年一次酒窖典藏坐式品鉴」、「每年两款老年份典藏释出」、「十月丰收晚宴席位一席」。每张卡片按钮「加入〈档位名〉」将对应会员条目加入购物车（id 分别为 `club-hillside`、`club-cellar`、`club-library`，价格 99、189、420，数量固定为 1；购物车同时只能保留一个会员档位，新选档位自动替换旧档位）并打开购物车抽屉。底部小字（Cream 55%，13px）：「会员资格自动续期直至取消。标价未含税；酒窖档与典藏档免运费。」
    布局：Cellar 背景、Cream 文字。上半部分 12 列网格：第 1–6 列放文字，第 8–12 列放照片（宽高比 4/3，`object-position: 50% 45%`，1px Cellar Soft 边框）。下方 72px 处为三列档位卡片网格，间距 24px（1024px 以下单列）。卡片样式：Cellar Soft 底色、`1px rgba(251,247,240,0.12)` 边框、内边距 40px；名称 Cormorant 600 36px Cream；瓶数与频次 Hanken 14px Cream 70%；价格 Cormorant 500 32px Oxblood Light；1px 分隔线；权益列表配 Lucide `Check` 16px Oxblood Light、Hanken 15px、行距 12px；底部通栏按钮（酒窖档用 Oxblood 主按钮，另两档用深底次按钮）。「最受欢迎」档位配 1px Oxblood Light 边框与右上角角标（Hanken 600 11px 大写、Oxblood Light 文字、1px Oxblood Light 边框、内边距 `4px 10px`）。
    动效：卡片错峰显现；悬停时边框在 200ms 内提亮至 `rgba(251,247,240,0.3)`。
11. **到访预告** — 眉标「预约到访」。H2：「在葡萄生长的地方，*亲口品尝。*」段落：「品鉴室就在车道尽头那座 1920 年代的老谷仓里。你可以在吧台试饮五款酒，跟着田间团队漫步南坡，或在酒窖里伴着奶酪拼盘慢品典藏年份。」下方放 `OpenNowPill` 与紧凑的营业时间列表（7 行，左侧星期、右侧时段，等宽数字，当日所在行采用 Hanken 600 并加 2px Oxblood 左边框）。按钮：主按钮「预约品鉴」→ `./visit.html#book`，文字链接「路线与庄园地图」→ `./visit.html#map`。配图 `tasting-room.webp`，图注：「开馆前十分钟的老谷仓吧台。」
    布局：Parchment 背景。12 列网格：照片占第 1–7 列（宽高比 4/3，`object-position: 50% 50%`），文字占第 9–12 列。营业时间列表最大宽度 340px，行高 36px，1px Rule 分隔线。1024px 以下纵向堆叠，文字居上。
    动效：照片采用与庄园简介相同的 `clip-path` 显现；文字错峰显现。
12. **页脚（全站共用）** — 顶行：字标「[BRAND]」（Cormorant 600 28px 大写、字距 0.2em、Cream）配副标「自 [FOUNDED] 年扎根[REGION]的家庭庄园」（Hanken 14px Cream 65%）。四列链接（列标题 Hanken 600 12px 大写、字距 0.16em、Cream 55%；链接 Hanken 15px Cream 并带 `.link-draw`）：「在线酒铺」— 全部酒款（`./wines.html`）、精选组合箱（`./wines.html#cases`）、葡萄酒俱乐部（`./index.html#club`）；「到访指南」— 预约品鉴（`./visit.html#book`）、营业时间与路线（`./visit.html#hours`）、庄园地图（`./visit.html#map`）；「探索庄园」— 庄园故事（`./index.html#story`）、采收年历（`./index.html#calendar`）、常见问题（`./visit.html#faq`）；「找到我们」— 分两行显示地址、可点击 `tel:` 电话链接、`mailto:` 邮箱链接，以及深色版 `OpenNowPill`。底栏：左侧「请理性饮酒。须年满 21 周岁方可购买或品鉴。」；右侧「© 」+ 当前年份 +「 [BRAND]」，若启用 [CREDIT] 则紧随其后展示署名链接。
    布局：Cellar 背景。容器内边距 `96px 0 40px`。顶行字标居左。下方 64px 为 4 等分列（1024px 以下 2 列，640px 以下 1 列），间距 32px。再下 64px 为底栏，顶部 `1px rgba(251,247,240,0.12)` 边框、`padding-top: 24px`、Hanken 13px Cream 55%，flex 两端对齐，768px 以下纵向堆叠。
    动效：无。
13. **购物车抽屉（全站共用）** — 单个抽屉内包含三个步骤。步骤 `cart`：标题「您的购物车」附件数与 `X` 关闭按钮。免运费进度条：瓶数 < 6 时提示「再添 n 瓶即可免运费」，下方为 4px Rule 轨道配 Oxblood 进度条（`bottles/6`）；满 6 瓶时显示 Lucide `Truck` 与「已解锁免运费」。条目行：缩略图（56×72、`object-fit: cover`、Parchment Deep 底槽）、名称（Cormorant 600 20px）、元信息（年份 · 类型，或组合箱的「6 瓶装」/「12 瓶装」，或会员的「每年配送 3 次」，Hanken 13px Muted）、`QtyStepper`（酒款与组合箱范围 1–24；会员则显示「会员资格」标签）、小计金额（Hanken 600、等宽数字）、移除按钮（Lucide `X` 16px，`aria-label` 为「移除〈名称〉」）。会员条目使用 Cellar 底色方框内嵌 Lucide `Wine` 图标作为缩略图。汇总区：商品小计；运费（满 6 瓶或车内含酒窖档/典藏档会员时显示「免运费」，否则「$15.00」，空车时「—」）；总计用 Cormorant 500 32px。总瓶数计算公式 = 单瓶数量 + 6 × 山坡六瓶箱数量 + 12 × 山脊十二瓶箱数量。主按钮「前往结账」配提示「周一至周三发货。收货需 21 岁以上成人签收。」空车状态：Lucide `ShoppingBag` 32px Muted、「购物车还是空的。」、文字链接「逛逛酒铺」→ `./wines.html`。步骤 `checkout`：返回链接「返回购物车」（`ChevronLeft`）、标题「寄往哪里？」、字段：姓名、电子邮箱、街道地址、城市、州别（两位大写字母）、邮编（5 位数字）、必选勾选框「我已年满 21 周岁，且收货时将由成人签收。」、订单总价、主按钮「提交订单」。失焦与提交时即时校验并显示行内报错：「请输入您的姓名。」、「请输入有效的电子邮箱。」、「请输入 5 位数字邮编。」、「请确认您已年满 21 周岁。」（`role='alert'`，Oxblood 13px）。表单调用 `preventDefault`，不发起真实提交。步骤 `success`：路径绘制勾选圆环、标题「订单 ` + brandInitials + '-' + 4位随机数字 + ` 已为您保留。」、正文「感谢您，〈名字〉。本次不会扣款。发货前我们将通过邮件与您确认，通常在下周一发出。」、商品明细摘要、按钮「继续浏览」（关闭抽屉）。下单成功后清空购物车。
    布局：固定于右侧的抽屉，宽 440px（520px 以下 `100vw`）、全高、Parchment 背景、左侧 1px Rule 边框、纵向 flex：顶部 72px 头部配 1px Rule 底线，中间可滚动列表区内边距 24px，底部吸底汇总区配 1px Rule 顶线与 24px 内边距。条目行高 96px，以 1px Rule 分隔。55% 不透明度 Cellar 遮罩覆盖页面；点击遮罩或按 Escape 关闭。打开时锁定焦点，关闭时将焦点归还购物车按钮。设置 `role='dialog'`、`aria-modal='true'`、`aria-label='购物车'`。
    动效：抽屉滑入、遮罩淡入、步骤切换与删除折叠均按「设计规范」动效说明执行。

### 酒铺 (`wines.html`)
1. **页面刊头** — 顶部导航栏自初始即保持实底状态。眉标「庄园酒款」。H1：「八款佳酿，*每一颗葡萄都出自这道山脊。*」导语：「来自四个地块的黑皮诺、霞多丽与灰皮诺。按瓶或整箱选购皆可；我们仅在周一至周三发货，避免酒液周末闷在闷热的货车里。」导语右侧列三项小提示（Hanken 13px，Lucide 16px Olive 图标）：`Leaf`「有机认证」、`Truck`「满 6 瓶免运费」、`Wine`「会员享 8–9 折」。下方放置 `barrel-room.webp` 影像带，图注：「创始人地块黑皮诺，十八个月桶陈中的第十一个月。」
   布局：Parchment 背景，`padding-top: 176px`（80px 导航 + 96px 留白）。标题块占第 1–8 列，小提示列表占第 10–12 列并与导语底端对齐。下方 56px 处为容器内影像带，宽高比 3/1（768px 以下 4/3），`object-position: 50% 55%`，`overflow: hidden`，1px Rule 边框。
   动效：加载时 H1 分行上浮，影像带滚动视差同「设计规范」动效说明。
2. **筛选与排序栏** — 筛选标签（`role='radiogroup'`，`aria-label='按酒款类型筛选'`），每枚带类型色点与数量：「全部 8」、「红葡萄酒 3」、「白葡萄酒 3」、「桃红 1」、「起泡 1」。排序下拉框（原生 `<select>`，标签「排序」）：「精选推荐」（按内容文件顺序）、「价格：从低到高」、「价格：从高到低」、「年份：最新优先」（NV 无年份排在最后）。结果统计文案：「当前显示 n 款酒」。筛选与排序状态同步持久化到 URL hash（`#type=red&sort=price-asc`），刷新后仍保留；遇到未知值时回退为「全部 / 精选推荐」。
   布局：吸顶定位 `top: 80px`（768px 以下 64px），94% 不透明度 Parchment 底色配 `backdrop-filter: blur(10px)`，上下 1px Rule 边框，高 68px，内置容器：左侧筛选标签（高 40px，1px Rule 边框，内边距 `0 16px`，Hanken 500 14px；选中标签为 Ink 填充配 Cream 文字），右侧排序下拉框与结果统计。768px 以下筛选行支持内部横向滚动（`overflow-x: auto`，隐藏滚动条，`scroll-snap`），排序下拉框与计数移至下方第二行（高 52px）。
   动效：标签填充切换耗时 150ms。
3. **酒款网格** — 八款酒完整数据（id、年份、名称、类型、品种与地块、酒精度、价格、风味关键词、简介、香气 Nose、口感 Palate、余韵 Finish、餐酒搭配 Pairs with、适饮期 Cellar、徽标 badge、图片 image）：1. `hillside-pinot` — 2023 —「山坡黑皮诺」— red —「黑皮诺，全部四个地块」— 13.1% — $38 —「宾樱桃 · 林地苔藓 · 丁香」—「来自山脊四个地块的日常口粮黑皮诺。果香明亮、略带咸鲜，专为寻常工作日晚餐准备。」—「宾樱桃、覆盆子叶、一撮丁香。」—「多汁红果、细腻单宁、清冽酸度。」—「中等长度，带一丝林地气息。」—「烤鸡、蘑菇烩饭、香煎三文鱼。」—「即饮至 2029 年」— 无 — `bottle-red`。2. `founders-block` — 2022 —「创始人地块黑皮诺」— red —「黑皮诺，1968 年自根老藤」— 13.6% — $64 —「黑樱桃 · 可可碎 · 紫罗兰」—「出自亚瑟当年亲手栽下的四英亩老藤。法国橡木桶陈酿十八个月，其中三分之一为新桶。」—「黑樱桃、捣碎紫罗兰、雪松。」—「紧致丝滑、可可碎、黑李子。」—「悠长持久，单宁如细砂。」—「煎鸭胸、烤羊排、陈年高达奶酪。」—「最佳赏味 2025–2034 年」—「珍藏（Reserve）」— `bottle-red`。3. `library-pinot` — 2019 —「酒窖典藏黑皮诺」— red —「黑皮诺，南坡老藤」— 13.4% — $88 —「樱桃干 · 烟叶 · 玫瑰果」—「在酒窖静放五年后一次性释出，限量 140 箱。」—「樱桃干、玫瑰果、干燥烟叶。」—「醇厚咸鲜、单宁柔顺、大地气息浓郁。」—「余韵绵长，微带辛香。」—「慢炖牛小排、野生菌菇、黑松露意面。」—「即饮至 2030 年」—「典藏 · 140 箱」— `bottle-red`。4. `estate-chardonnay` — 2023 —「庄园霞多丽」— white —「霞多丽，山脊地块」— 12.9% — $34 —「梅耶柠檬 · 榛子 · 湿鹅卵石」—「整串轻压，旧橡木桶陈酿十个月。干净爽脆、带一丝坚果香，宛如它所取代的那片老榛子园。」—「梅耶柠檬、白花、烘烤榛子。」—「爽脆圆润、柠檬凝乳、湿石矿感。」—「中等长度，尾韵微咸。」—「珍宝蟹、烤猪里脊、软质奶酪。」—「即饮至 2028 年」— 无 — `bottle-white`。5. `barrel-select-chardonnay` — 2022 —「精选单桶霞多丽」— white —「霞多丽，臻选六只橡木桶」— 13.3% — $52 —「烤梨 · 布里欧修 · 海盐」—「挑自山脊地块表现最佳的六只橡木桶，带酒泥陈酿十六个月并手工搅桶。」—「烤梨、布里欧修面包、烤榛子。」—「丰润却不失活力，柑橘蜜香。」—「悠长，收尾掠过一抹海盐咸鲜。」—「龙虾、焦化黄油比目鱼、陈年孔泰奶酪。」—「最佳赏味 2024–2031 年」—「珍藏（Reserve）」— `bottle-white`。6. `pinot-gris` — 2024 —「灰皮诺」— white —「灰皮诺，溪畔地块」— 12.5% — $26 —「白桃 · 金银花 · 青杏仁」—「不锈钢罐低温发酵、趁年轻装瓶。五月到九月露台点单率最高的一支。」—「白桃、金银花、清脆梨皮。」—「清新多汁，带轻盈质感。」—「短促洁净，微现青杏仁尾调。」—「泰式绿咖喱、生蚝、夏日沙拉。」—「即饮至 2027 年」— 无 — `bottle-white`。7. `rose` — 2024 —「黑皮诺桃红」— rose —「黑皮诺，拂晓直接压榨」— 12.2% — $24 —「野草莓 · 西瓜白瓤 · 粉红西柚」—「采收首日清晨离藤即刻轻压。酒色浅淡、干型利落，通常八月前就会喝光。」—「野草莓、粉红西柚。」—「干爽明快、西瓜白瓤清香。」—「利落生津。」—「山羊奶酪、烤虾、一切野餐食物。」—「建议 2026 年前饮用」—「限量（Limited）」— `bottle-rose`。8. `brut` — NV —「极干起泡酒」— sparkling —「霞多丽与黑皮诺，传统瓶中二次发酵」— 12.0% — $46 —「青苹果 · 柠檬凝乳 · 烤杏仁」—「瓶内二次发酵并带酵母自溶陈酿 30 个月后除渣装瓶。」—「青苹果、柠檬凝乳、温热烤面包。」—「气泡细腻，脆爽兼带奶油感。」—「悠长，收尾是烤杏仁香。」—「炸鸡、生蚝、爆米花。」—「即饮至 2028 年」— 无 — `bottle-white`。酒类色点：红葡萄酒 `#6B1F2A`、白葡萄酒 `#D9C27A`、桃红 `#D99A8B`、起泡 `#E8DDB0`。
   布局：Parchment 背景，`padding-top: 48px`。≥1280px 4 列、≥1024px 3 列、≥640px 2 列、更窄 1 列，间距 24px。`WineCard`：Cream 底色、1px Rule 边框、2px 圆角、纵向 flex。图片底槽：宽高比 3/4、Parchment Deep 底色、`overflow: hidden`，酒瓶照片 `object-fit: cover; object-position: 50% 55%`；角标（如有）位于底槽左上角（Hanken 600 11px 大写、字距 0.12em、Cream 底、Ink 字、内边距 `5px 10px`）。内容区内边距 24px：首行左侧为 10px 色点 + 类型标签（Hanken 600 11px 大写 Muted），右侧为年份（Hanken 600 13px 等宽数字）；酒名 Cormorant 600 26px、行高 1.1、上边距 8px；品种与酒精度 Hanken 13px Muted（如「黑皮诺，全部四个地块 · 13.1%」）；风味关键词 Cormorant 500 italic 19px Ink，以 ` · ` 分隔；简介 Hanken 14px 行高 1.6；手风琴按钮「品鉴笔记」（Hanken 600 12px 大写，右侧 `Plus` 图标，顶 1px Rule 边框，高 44px），展开后呈现定义列表：香气 / 口感 / 余韵 / 餐酒搭配 / 适饮期（项名 Hanken 600 12px 大写 Muted，内容 14px）。底部栏紧贴卡片下缘（`margin-top: auto`），顶 1px Rule 边框，`padding-top: 16px`：左侧价格 Cormorant 500 28px Oxblood 等宽数字；右侧 `QtyStepper`（两枚 32px 圆形 Minus/Plus 按钮、28px 宽数字区、带 `aria-label`）与小号主按钮「加入」。首页精选酒款复用此卡片但不含手风琴。
   动效：网格重排、卡片悬停与加入购物车反馈均按「设计规范」动效说明执行。
4. **精选组合箱** — `id='cases'`。眉标「精选组合箱」。H2：「让我们*替你挑酒。*」两款组合箱（id、名称、瓶数、内含清单、价格、单瓶价值说明）：`hillside-six` —「山坡六瓶箱」— 6 —「2 × 山坡黑皮诺、2 × 庄园霞多丽、1 × 灰皮诺、1 × 黑皮诺桃红」— $168 —「按单瓶计价 $194」；`ridge-dozen` —「山脊十二瓶箱」— 12 —「6 × 山坡黑皮诺、4 × 创始人地块黑皮诺、2 × 酒窖典藏黑皮诺」— $560 —「按单瓶计价 $660」。每张卡片包含：名称、「6 瓶装 · 免运费」或「12 瓶装 · 免运费」、带各酒款色点的清单列表、价格、平实 Muted 文字标明的单瓶原值（不加删除线）、主按钮「整箱加入购物车」（添加 1 箱并打开购物车）。卡片下方说明：「组合箱暂不支持线上改配，但致电 (503) 555-0172 联系品鉴室，我们可以帮你调换其中任意一瓶。」
   布局：Parchment Deep 背景。标题行下方为 2 列网格，间距 24px（1024px 以下 1 列）。组合箱卡片：Cream 底、1px Rule 边框、内边距 40px、内部 2 列网格：左侧（名称 Cormorant 600 36px、元信息 Hanken 14px Muted、清单 Hanken 15px 间距 10px），右侧右下对齐（价格 Cormorant 500 44px Oxblood、价值说明 Hanken 13px Muted、按钮）。640px 以下卡片改为单列。
   动效：错峰显现。
5. **配送保障条** — 四项说明（Lucide 图标、标题、文案）：`Truck` —「满 6 瓶免运费」—「不足 6 瓶时，可配送区域统一运费 $15。」；`CalendarDays` —「周一至周三发货」—「2–5 天送达，绝不让酒周末滞留在转运仓。」；`ShieldCheck` —「成人签收」—「须由年满 21 周岁人士当面签收，FedEx 提供三次派送机会。」；`Snowflake` —「极端天气暂缓」—「沿途气温高于 85°F 或低于 25°F 时，我们会延后发货并提前通知您。」
   布局：Parchment 背景，内边距 `80px 0`。4 列（1024px 以下 2 列，640px 以下 1 列），以 1px Rule 竖线分隔，每列左右内边距 32px：图标 24px Oxblood，标题 Hanken 600 16px，正文 Hanken 14px Muted。
   动效：错峰显现。
6. **购酒常见问题** — `id='faq'`。H2：「购酒答疑。」五项手风琴条目：「哪些州支持配送？」—「绝大多数州都可以。结账时会根据您的邮编校验；少数州法规不允许酒庄直邮，我们会在付款前告知。」；「可以买来送礼吗？」—「可以。结账时填写收件人地址并在备注中写明姓名即可。收件人须年满 21 周岁并在家签收。」；「收到酒后该如何存放？」—「平放于阴凉避光、温度稳定的地方，理想温度 55–60°F。衣柜底部远胜厨房台面。」；「酒窖典藏黑皮诺什么时候会售罄？」—「2024 年仅释出 140 箱。售罄后，下一批典藏将是明年春季发布的 2020 年份。」；「你们使用亚硫酸盐吗？」—「装瓶时会加入极少量，约法定上限的三分之一。除起泡酒需少量酵母外，不添加任何其他成分。」
   布局：Parchment 背景。12 列网格：H2 占第 1–4 列，手风琴占第 6–12 列。每行顶部 1px Rule 边框，问题用 Cormorant 600 24px、高 72px、右侧 `Plus` 图标；答案用 Hanken 16px、最大行宽 60ch、`padding-bottom: 24px`。按钮须设 `aria-expanded` 与 `aria-controls`。
   动效：手风琴展开/收起同「设计规范」动效说明。
7. **俱乐部行动号召带** — Cormorant 500 italic 44px Cream：「每一款酒窖典藏，都先倒给会员品尝。」正文（Cream 75%）：「三档方案，每次配送 $99 起。随时跳过或取消。」主按钮「了解葡萄酒俱乐部」→ `./index.html#club`。
   布局：Cellar 背景，内边距 `96px 0`，内置容器，左文案（最大宽度 760px）、右按钮，flex 两端底端对齐；768px 以下纵向堆叠。
   动效：`<Reveal>` 显现。

### 到访 (`visit.html`)
1. **到访页首屏** — 背景照 `visit-hillside.jpg`。眉标（Cream）：「到访与品鉴」。H1：「上山坡*坐坐。*」导语（Cream 88%，最大宽度 540px）：「品鉴室就在云雀岭路顶端的 1920 年代干草谷仓里，距波特兰市中心 50 分钟车程。来吧台小酌、沿田埂散步，或在露台等到日落。」三枚深底状态标签（1px Cream/35% 边框、Cream 文字、高 36px）：`OpenNowPill`、「周二公休」、「4 人及以下欢迎直接到访」。按钮：主按钮「预约到访」→ `#book`，照片上次按钮「交通路线」→ `#hours`。
   布局：高度 `82svh`，`min-height: 620px`。图片 `object-fit: cover; object-position: 50% 70%`。遮罩 `linear-gradient(180deg, rgba(30,23,20,0.5) 0%, rgba(30,23,20,0.12) 40%, rgba(30,23,20,0.72) 100%)`。内容锚定于容器左下角、距底 80px。768px 以下 H1 为 48px，标签折行，按钮堆叠。
   动效：与首页首屏相同的加载缩放、视差与 H1 上浮。
2. **品鉴体验** — `id='experiences'`。眉标「三种品鉴方式」。H2：「挑一种*合拍的节奏。*」三项体验（id、名称、时长、人数上限、单价、开放日、可选时段、简介、包含项、图片）：`hillside` —「山坡吧台品鉴」—「45 分钟」—「最多 8 位」— 每位 $25 — 营业日每日开放 — 11:00、11:30、12:00 … 16:00（每 30 分钟一场）—「在吧台或露台试饮五款酒，由本周负责酿造的团队成员亲自为您斟酒。」—「五款当季在售酒款」、「购满 2 瓶可抵扣品鉴费」、「4 人及以下欢迎直接到访」— `tasting-flight.webp`；`walk` —「葡萄园漫步品鉴」—「90 分钟」—「最多 8 位」— 每位 $55 — 周三至周日 — 10:00 与 14:00 —「跟随田间团队成员缓缓走过南坡与创始人地块，最后在山脊观景台品尝四款酒。」—「山脊之巅品尝四款佳酿」、「碎石坡道约 1.2 英里」、「请穿户外靴或运动鞋」— `pruned-vines.jpg`；`library` —「酒窖典藏坐式品鉴」—「2 小时」—「最多 6 位」— 每位 $95 — 周五至周日 — 12:00 与 15:00 —「在橡木桶酒窖入座慢品：六款佳酿含两款老年份典藏，搭配本地手工奶酪与熟食拼盘。」—「六款佳酿含两款典藏年份」、「本地奶酪与熟食拼盘」、「品尝当年橡木桶原酒样酒」— `tasting-room.webp`。每张卡片上的按钮「预约此项」会在预约组件中自动选中该体验并平滑滚动至 `#book`。
   布局：Parchment 背景。标题块下方为 3 列网格，间距 24px（1024px 以下 1 列；768–1023px 时卡片改为横向布局，左侧图片占 40%）。卡片：Cream 底、1px Rule 边框。图片宽高比 4/3（`object-position: 50% 50%`；`pruned-vines.jpg` 为 `50% 60%`）。主体内边距 32px：名称 Cormorant 600 30px；信息行配 Lucide `Clock`、`Users`、`Tag` 16px Muted 图标与 Hanken 14px（如「45 分钟 · 最多 8 位 · 每位 $25」）；简介 Hanken 15px；包含项列表配 `Check` 16px Olive；底部栏左列开放日（Hanken 13px Muted：「除周二外每日开放」、「周三至周日」、「周五至周日」），右列小号次按钮「预约此项」。
   动效：错峰显现；卡片悬停时图片放大至 1.04。
3. **预约组件** — `id='book'`。眉标「预约到访」。H2：「在山坡上*留一张桌子。*」同一页面内的五个编号步骤（序号 Hanken 600 12px Oxblood `01`–`05`，步骤标题 Cormorant 600 24px）：`01 选择体验` — 三枚单选卡片（名称、时长、单价）；`02 选择日期` — `MonthCalendar`；`03 选择时段` — 按所选体验与日期生成时段标签；`04 宾客人数` — `GuestStepper` 1–8 人（典藏品鉴上限 6 人），附注「9 位及以上？请致电 (503) 555-0172，我们为您单独布置谷仓。」；`05 联系信息` — 姓名、电子邮箱、电话（选填）、备注（选填 3 行 textarea，占位符「生日纪念、饮食禁忌或任何想提前告诉我们的事」）。`availability.ts` 中的可约规则：日期范围自明日起至往后两个月的月末；所有项目周二均闭馆；漫步品鉴仅周三至周日；典藏品鉴仅周五至周日；12 月 24、25、26 日闭馆；当 `(日 + 时段索引) % 5 === 0` 时该时段标记为「已满」（禁用并带删除线），确保可约状态完全确定。右侧摘要卡片：标题「您的预约」、明细行「体验项目 / 日期（如 11 月 14 日 周六）/ 时段 / 人数」、算式行「$25 × 2 位」、总计（Cormorant 500 36px）、取消政策「到访前 24 小时可免费取消。为您保留席位 15 分钟。」、主按钮「提交预约申请」（在选齐体验、日期、时段并填好姓名与有效邮箱前保持禁用；下方提示缺失项，例如「请选择日期与时段」）。提交时调用 `preventDefault`、不向外部发送请求，将预约写入 `localStorage` 的 `brandSlug + ':bookings'` 并切换为成功态：路径绘制勾选圆环、H3「已为您预约 11 月 14 日（周六）15:00。」、正文「酒窖典藏坐式品鉴 2 位 · 预约号 ` + brandInitials + '-' + 4位随机数字 + `。车辆可停在谷仓旁，从大门步入即可。」、按钮「添加到日历」（使用 `lib/ics.ts` 在前端生成并下载 `.ics` 文件：摘要 `[BRAND] · 〈体验名称〉`、地点填庄园地址、按所选时段与时长及 `America/Los_Angeles` 时区生成起止时间）以及文字链接「再预约一场」（重置表单）。
   布局：Parchment Deep 背景。12 列网格：步骤占第 1–7 列，摘要卡片占第 9–12 列并吸顶 `position: sticky; top: 112px`。各步骤间以 1px Rule 分隔并留 32px 内边距。体验单选卡：3 列网格间距 12px（640px 以下堆叠），Cream 填充，1px Rule 边框，内边距 20px；选中时 2px Oxblood 边框并右上角显示 Lucide `Check`；`role='radiogroup'`。`MonthCalendar`：头部含月份标题（Cormorant 600 24px）与 `ChevronLeft`/`ChevronRight` 按钮（触达起止边界时禁用），星期行周一至周日（Hanken 600 11px 大写 Muted），7 列高 44px 日期按钮（Hanken 500 15px 等宽数字）；可约日为 Cream 底配 1px Rule 边框，今日加 1px Oak 外框，不可约日透明底、Muted 45% 无边框，选中日为 Oxblood 填充配 Cream 文字；`role='grid'`，支持方向键导航与可读 `aria-label`（如「11 月 14 日 周六，可预约」）。时段标签：`flex-wrap` 间距 8px、高 40px、内边距 `0 16px`、1px Rule 边框，选中为 Ink 填充。`GuestStepper`：高 52px 组合，圆形 Minus/Plus 按钮配 Cormorant 500 32px 数字。表单字段 2 列网格（640px 以下 1 列），备注框通栏。摘要卡片：Cream 底、1px Rule 边框、内边距 32px，各行以 1px Rule 分隔。1024px 以下摘要卡置于步骤下方且不吸顶。字段校验报错方式同结账页（`role='alert'`）。
   动效：选中反馈、总价递增与成功动画均按「设计规范」动效说明执行。
4. **营业时间与交通指南** — `id='hours'`。眉标「营业时间与路线」。H2：「规划你的山谷之行。」三列布局：1）「品鉴室营业时间」含 `OpenNowPill` 与 7 行时间表（当日高亮方式同首页到访预告），附注「闭馆前 30 分钟停止最后一次斟酒。12 月 24–26 日公休。」；2）「交通路线」— 带 `MapPin` 的地址块，随后：「从波特兰出发：50 分钟。沿 OR-99W 向南穿过纽伯格，过水果摊后右转进入云雀岭路，爬坡 2.1 英里见左侧碎石车道即达。」「从塞勒姆出发：经 OR-22 转 OR-99W，约 35 分钟。」「停车信息：谷仓旁设 30 个车位，门口有 2 个无障碍车位，提前通知亦可停放一辆小型巴士。」文字链接「打开庄园地图」→ `#map`；3）「行前贴士」— 四条带 Lucide 图标的简短说明：`Dog`「露台欢迎牵绳犬只。」、`Baby`「欢迎携儿童同行，我们备有庄园自产葡萄汁。」、`Accessibility`「谷仓、露台与洗手间均为无障碍平层；葡萄园步行路线为碎石坡道。」、`CarTaxiFront`「山顶网约车信号较弱，可致电 (503) 555-0110 预约阿米蒂本地专车服务。」
   布局：Parchment 背景。3 列间距 48px（1024px 以下 1 列），每列顶部为 Hanken 600 12px 大写标题与 1px Rule 横线。时间表行高 36px，等宽数字。
   动效：错峰显现。
5. **庄园地图** — `id='map'`。眉标「庄园全貌」。H2：「沿着山脊，*找到你的去处。*」在 `EstateMap.tsx` 中以纯代码手绘内联 SVG 地图（不使用任何地图瓦片或真实地理底图）。`mapFeatures` 数据（id、分类 kind、标签 label、详情 detail）：葡萄园地块 —「南坡地块（South Block）」—「黑皮诺 · 1968 年栽种 · 11 英亩 · 位于缓坡下段的自根高杯式老藤」；「创始人地块（Founder's Block）」—「黑皮诺 · 1968 年栽种 · 4 英亩 · 园内最古老的葡萄藤，创始人地块酒款之源」；「山脊地块（Ridge Block）」—「霞多丽 · 1991 年栽种 · 14 英亩 · 位于海拔 620 英尺的山脊顶端」；「溪畔地块（Creek Block）」—「灰皮诺 · 2008 年栽种 · 13 英亩 · 沿蕨溪分布的冷凉土壤」；建筑设施 —「品鉴室」—「1920 年代老谷仓。包含吧台、露台与洗手间。」；「橡木桶酒窖」—「1994 年凿入山体。仅限典藏坐式品鉴进入。」；「家族住宅」—「私人空间，请勿打扰。」；「停车场」—「30 个车位，含 2 个无障碍车位。」；观景点与休憩处 —「山脊观景台」—「设有长椅，可远眺三座山谷，拥有全园最美日落。」；「橡树林」—「浓荫下的野餐桌。欢迎自备午餐、现场买瓶酒小酌。」；步行路线停靠点：1「谷仓大门」、2「创始人地块」、3「南坡」、4「山脊观景台」。图例列出全部地标与对应图符；在地图或图例中选中任意地标，即在信息卡展示详情。
   布局：Parchment 背景。12 列网格：地图占第 1–8 列，图例占第 10–12 列（1024px 以下图例置于地图下方）。SVG `viewBox='0 0 960 600'`，`width: 100%`，`height: auto`，置于带 1px Rule 边框的 Parchment Deep 框内。绘制细则：以山脊顶端 `(600, 170)` 为中心绘制 7 条平滑闭合等高线（1px Rule）；云雀岭路为 14px `#CDBFA9` 路径，自 `(0, 560)` 经 `(300, 520)` 蜿蜒至 `(960, 470)`，沿 `textPath` 标注路名（Hanken 600 11px 大写、字距 0.2em、Muted）；碎石车道为 6px `#CDBFA9` 路径，自 `(320, 522)` 盘旋至停车场 `(430, 340)`；蕨溪为右侧 3px Sage 波浪线，自 `(900, 0)` 流至 `(860, 600)` 并附斜体标注；四个葡萄园地块以多边形绘制，填充不同倾角（20°、-30°、0°、60°）的 SVG 斜线纹理（1.5px Olive 线条、间距 7px、55% 不透明度），配 1px Olive 描边与 Cormorant 600 italic 18px Ink 标签；品鉴室在 `(470, 290)` 绘为 72×44 Oxblood 矩形加人字屋顶三角；橡木桶酒窖在 `(560, 250)` 绘为 Ink 半圆拱门；家族住宅在 `(680, 360)` 绘为 40×30 Muted 矩形；停车场为 56×36 圆角矩形内嵌 Hanken 600 字母 `P`；橡树林在 `(250, 330)` 附近绘九枚半径 10–16、30% 不透明度 Oak 圆点；山脊观景台在 `(600, 160)` 绘六角星标并注「620 ft」；步行路线为 2.5px Oxblood 虚线（`dasharray 6 6`），自谷仓依次经停靠点 2–4 回到起点，停靠点为 22px Oxblood 圆圈内嵌 Cream 数字 1–4；右上角绘指北针「N」，左下角绘比例尺「0 — 100 m」。每个地块、建筑与地点均为可聚焦 `<g>`（`tabIndex={0}`、`role='button'`、`aria-label` = 地标名），支持悬停、聚焦、点击与回车选中。信息卡：固定在地图框左上角的 280px 宽 Cream 面板（非跟随鼠标浮窗），配 1px Rule 边框，显示分类（眉标）、名称（Cormorant 600 24px）与详情；默认展示「品鉴室」。图例按「葡萄园地块」、「建筑设施」、「休憩与观景」、「步行路线」分组，配小号内联 SVG 图符，每项为可选中按钮（`aria-pressed`）。
   动效：地图入场错峰与悬停轮廓同「设计规范」动效说明。
6. **到访常见问题** — `id='faq'`。H2：「出发前了解。」六项手风琴条目：「必须提前预约吗？」—「4 位及以内的山坡吧台品鉴不必预约，我们会留出一半吧台给随到随饮的客人。葡萄园漫步与酒窖典藏品鉴则需提前预约。」；「可以自带食物吗？」—「欢迎在橡树林野餐，但请勿携带外购酒水入园。」；「园内有餐食出售吗？」—「供应奶酪熟食拼盘（$22）以及阿米蒂邻里手作的小点心。」；「如果下雨怎么办？」—「这就是俄勒冈的日常。谷仓空间足以容纳所有人，只要没有雷电，葡萄园漫步也会备好雨伞照常进行。」；「可以包场举办私人活动吗？」—「周二对公众闭馆日可承接最多 40 人的谷仓私宴，欢迎致电或邮件洽谈。」；「俱乐部会员需要预约吗？」—「会员参加山坡吧台品鉴可随时直接到访；典藏坐式品鉴请照常预约，到场后会在吧台为您减免对应费用。」
   布局：与 `wines.html` 中的购酒常见问题完全一致。
   动效：手风琴动效同「设计规范」动效说明。
7. **底部行动号召带** — Cormorant 500 italic 44px Cream：「暂时没空上山？好酒可以直接寄到家。」正文（Cream 75%）：「满 6 瓶免运费，周一至周三发货。」主按钮「选购酒款」→ `./wines.html`。
   布局：与 `wines.html` 的俱乐部行动号召带完全一致。
   动效：`<Reveal>` 显现。

## 素材
- 图片：七张来自 Wikimedia Commons 的 CC0 照片，使用 `curl -L -o` 下载至 `public/images/`（精确 URL → 本地路径 · 使用位置 · alt · 来源页 · 作者 · 许可）：
  - https://thumb.wikimedia.org/wikipedia/commons/thumb/c/c4/Soleil_%C3%A9crasant_sur_Rosenwiller_et_sa_grande_colline_%2850020702136%29.jpg/1920px-Soleil_%C3%A9crasant_sur_Rosenwiller_et_sa_grande_colline_%2850020702136%29.jpg → `public/images/hero-vineyard.jpg` · 首页首屏 · alt「夕阳下村落上方山坡上成排的金秋葡萄园」· https://commons.wikimedia.org/wiki/File:Soleil_%C3%A9crasant_sur_Rosenwiller_et_sa_grande_colline_(50020702136).jpg · Valentin F.R. · CC0 1.0。
  - https://thumb.wikimedia.org/wikipedia/commons/thumb/f/ff/Vinyard_P%C3%ABrmet.jpg/1920px-Vinyard_P%C3%ABrmet.jpg → `public/images/vines-spring.jpg` · 首页庄园简介 · alt「春日葡萄园中缠绕木桩的嫩绿葡萄藤」· https://commons.wikimedia.org/wiki/File:Vinyard_P%C3%ABrmet.jpg · Albinfo · CC0 1.0。
  - https://thumb.wikimedia.org/wikipedia/commons/thumb/a/a7/Pinot_Noir_%C3%A0_Verzenay.jpg/1920px-Pinot_Noir_%C3%A0_Verzenay.jpg → `public/images/grapes-pinot.jpg` · 首页采收年历 · alt「掩映在绿叶之下的深色黑皮诺葡萄串」· https://commons.wikimedia.org/wiki/File:Pinot_Noir_%C3%A0_Verzenay.jpg · Renhour48 · CC0 1.0。
  - https://thumb.wikimedia.org/wikipedia/commons/thumb/0/05/Mecsekn%C3%A1dasd%2C_Wine_cellar_01.jpg/1920px-Mecsekn%C3%A1dasd%2C_Wine_cellar_01.jpg → `public/images/cellar-tunnel.jpg` · 首页葡萄酒俱乐部 · alt「拱顶石砌酒窖中层层码放的数千只深色酒瓶」· https://commons.wikimedia.org/wiki/File:Mecsekn%C3%A1dasd,_Wine_cellar_01.jpg · PAvdK · CC0 1.0。
  - https://thumb.wikimedia.org/wikipedia/commons/thumb/b/b5/Vineyard_of_Camulos_Ranch_MET_DP152259.jpg/1920px-Vineyard_of_Camulos_Ranch_MET_DP152259.jpg → `public/images/archive-vineyard.jpg` · 首页庄园故事时间轴（以 `scale(1.3)` 裁切以隐藏装裱边与手写题字）· alt「1880 年代干燥河谷葡萄园高杯式老藤的历史档案照片」· https://commons.wikimedia.org/wiki/File:Vineyard_of_Camulos_Ranch_MET_DP152259.jpg · Carleton Watkins (The Metropolitan Museum of Art) · CC0 1.0。
  - https://thumb.wikimedia.org/wikipedia/commons/thumb/d/d3/Vineyard_in_Slovenia_2008.jpg/1920px-Vineyard_in_Slovenia_2008.jpg → `public/images/visit-hillside.jpg` · 到访页首屏 · alt「温暖暮光下的山坡葡萄园与白色小农舍」· https://commons.wikimedia.org/wiki/File:Vineyard_in_Slovenia_2008.jpg · IgorMar · CC0 1.0。
  - https://thumb.wikimedia.org/wikipedia/commons/thumb/9/95/Cape_Winelands_-_Stellenbosch3785.jpg/1920px-Cape_Winelands_-_Stellenbosch3785.jpg → `public/images/pruned-vines.jpg` · 到访页品鉴体验「葡萄园漫步」卡片 · alt「春日嫩草间修剪整齐的成排老藤」· https://commons.wikimedia.org/wiki/File:Cape_Winelands_-_Stellenbosch3785.jpg · lumoplank · CC0 1.0。
- 图片：专为此模板制作的六张照片（可随模板自由再分发）。每张均用 `curl -L -o` 下载至 `public/images/`：
  - https://media.vibefather.ai/assets/4f95b0e1-e92a-4d0d-ae6a-114c9c4faa84/bottle-red.webp → `public/images/bottle-red.webp`（山坡黑皮诺、创始人地块、酒窖典藏黑皮诺的酒款卡片与购物车缩略图；alt「橡木板上的〈酒款名称〉酒瓶」）；
  - https://media.vibefather.ai/assets/4f95b0e1-e92a-4d0d-ae6a-114c9c4faa84/bottle-white.webp → `public/images/bottle-white.webp`（庄园霞多丽、精选单桶霞多丽、灰皮诺、极干起泡酒的酒款卡片与购物车缩略图；alt「橡木板上的〈酒款名称〉酒瓶」）；
  - https://media.vibefather.ai/assets/4f95b0e1-e92a-4d0d-ae6a-114c9c4faa84/bottle-rose.webp → `public/images/bottle-rose.webp`（黑皮诺桃红的酒款卡片与购物车缩略图；alt「橡木板上的黑皮诺桃红酒瓶」）；
  - https://media.vibefather.ai/assets/4f95b0e1-e92a-4d0d-ae6a-114c9c4faa84/barrel-room.webp → `public/images/barrel-room.webp`（首页酒窖影像带与酒铺页刊头影像带；alt「暖灯照亮下的拱顶石砌橡木桶酒窖」）；
  - https://media.vibefather.ai/assets/4f95b0e1-e92a-4d0d-ae6a-114c9c4faa84/tasting-room.webp → `public/images/tasting-room.webp`（首页到访预告与酒窖典藏坐式品鉴卡片；alt「修缮木梁谷仓内摆满酒杯的橡木吧台」）；
  - https://media.vibefather.ai/assets/4f95b0e1-e92a-4d0d-ae6a-114c9c4faa84/tasting-flight.webp → `public/images/tasting-flight.webp`（山坡吧台品鉴卡片；alt「日落露台餐桌上从起泡酒到红葡萄酒的五只品鉴杯」）。
  购物车中的组合箱与会员条目使用代码绘制缩略图（组合箱用酒类色带，会员用 Cellar 色块配 Lucide `Wine` 图标）。
- 文档：在项目根目录编写 `ASSETS.md`，包含表格列：路径（path）、来源 URL（source URL）、作者（author）、许可协议（license）——十三张图片各占一行（七张 CC0 照片按上述来源页、作者与许可如实填写；六张模板照片填写来源 `'media.vibefather.ai, made for this template'`、作者 `'VibeFather'`、许可 `'Distributed with the template'`），外加 `@fontsource/cormorant-garamond`、`@fontsource-variable/hanken-grotesk`（OFL-1.1）与 `lucide-react`（ISC）三行。若你修改了 [REGION] 或 [VARIETIES]，可继续沿用这些照片，或仅以其他 CC0 / 公有领域素材替换（Wikimedia Commons 标明 CC0 或 Public Domain 的文件、启用 CC0 筛选的 Openverse、博物馆开放获取藏品），绝不使用 Unsplash、Pexels 或 Pixabay；酒瓶照片仅允许替换为以同等构图拍摄的自有无标或自有酒标实拍图。
- 图标：仅使用 `lucide-react`：`ShoppingBag`、`Menu`、`X`、`Plus`、`Minus`、`Check`、`ArrowRight`、`ArrowUpRight`、`ChevronLeft`、`ChevronRight`、`MapPin`、`Phone`、`Mail`、`Clock`、`Users`、`Tag`、`CalendarDays`、`Truck`、`ShieldCheck`、`Snowflake`、`Leaf`、`Wine`、`Dog`、`Baby`、`Accessibility`、`CarTaxiFront`。描边宽度 1.5，尺寸 16–24px，颜色继承父级。手写 `public/favicon.svg`：`viewBox='0 0 32 32'`，一个 32×32 `rx='4'` 填充 `#6B1F2A` 的圆角矩形，居中绘出六颗半径 3.2 的 Cream（`#FBF7F0`）圆点排成葡萄串（自上而下 3、2、1 排布，水平居中 x=16，y 从 11 至 22），顶部配 1.5px Cream 果梗线条。不再设计其他 Logo：庄园名称一律以纯文字排版呈现。
- 字体：安装 `@fontsource/cormorant-garamond` 与 `@fontsource-variable/hanken-grotesk`，并按「技术栈」配置在 `src/fonts.ts` 中导入，由 Vite 将 woff2 文件打包进 `dist/`。
- 代码绘制图形：庄园地图（含斜线纹理的内联 SVG）、年历物候色条、酒类色点、免运费进度条、成功态勾选圆环、分隔线与 favicon。不引入其他位图、插画或地图瓦片。

## 禁忌事项
- 严禁任何形式的后端：无服务端代码、API 路由、数据库、鉴权、支付渠道、邮件服务、统计脚本或第三方 API。结账与预约表单调用 `preventDefault`，仅更新本地状态与 `localStorage`，绝不提交、扣款或外发数据。
- 严禁从 `fonts.googleapis.com`、`fonts.gstatic.com`、Adobe Fonts 或任何 CDN 加载字体。仅通过上述两个 Fontsource 包本地自托管。
- 严禁使用 CDN `<script>`、`<link>` 或 import maps。所有脚本、样式、字体、图标与图片均位于项目内并打包至 `dist/`。
- 严禁外链盗图：每张照片必须一次性下载至 `public/images/` 并从本地提供服务，所有第三方文件均须记录在 `ASSETS.md` 中。
- 生产构建禁用 source map（`build.sourcemap: false`），且不得将 `src/` 复制到 `dist/`。
- 全站使用相对资源路径（Vite `base: './'`）。站内链接仅使用锚点或相对文件名，例如 `./index.html`、`./index.html#club`、`./wines.html#cases` 与 `./visit.html#book`，严禁使用裸目录路径或前导斜杠。
- 除非用户主动要求，不要擅自更改技术栈（Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + Motion + lucide-react + Fontsource，三 HTML 入口）。不引入路由库、UI 组件库、日期选择库、地图库或 3D 库。
- 严禁出现任何真实酒庄、庄园、葡萄园或葡萄酒品牌名称，不得使用受法定产区保护的酒标名号或真实人名。所有人物、酒款、地块、道路、溪流与数据均为虚构，仅产区与州名可为真实地名。
- 任何图片中均不得出现真实酒标、品牌 Logo、纹章、橡木桶烙印或招牌，也不要使用 AI 生成的酒标图。酒瓶仅允许使用清单中的无标照片。庄园除排印字标与 favicon 外不另设 Logo。
- 严禁抄袭任何真实酒庄网站的文案、品鉴笔记或口号；默认值场景下严格使用本文提供的文案。
- 照片中不出现人物正脸，也不以知名地标充作品牌符号。仅使用所列素材，禁用 Unsplash、Pexels、Pixabay 等自带独立许可条款的图库。
- 严禁嵌入真实地图或地图瓦片（Google Maps、Mapbox、OpenStreetMap 嵌入式组件或 iframe）：庄园地图必须以 SVG 手绘实现。
- 严禁使用商业字体或定制字体：仅限 Cormorant Garamond 与 Hanken Grotesk（OFL）。
- 仅限使用 MIT、ISC、BSD、Apache-2.0、0BSD、CC0 或 Unlicense 协议的依赖（字体为 OFL）。严禁使用 Aceternity UI、Tailwind Plus / Tailwind UI 或任何付费模板代码，所有效果须从零手写。
- 全站仅用一种强调色：Oxblood（深色背景对应 Oxblood Light）。Olive、Oak 与 Sage 仅用于细节标记，绝不可用作按钮底色。除指定照片遮罩外禁用任何渐变、光晕、毛玻璃卡片、投影或胶囊圆角卡片。
- 三个页面在未确认前均须弹出年龄验证门禁且不得通过滚动跳过；保留页脚的理性饮酒与 21+ 提示以及结账页的 21+ 确认勾选框。
- 严格按「设计规范」动效条目响应 `prefers-reduced-motion`。所有交互元素均须支持键盘访问并具备清晰的 2px Oxblood 焦点外框；弹窗锁定焦点；手风琴使用 `aria-expanded`；日历与月份条支持方向键；表单报错使用 `role='alert'`。
- 必须在 `1440×900` 与 `390×844` 分辨率下零控制台报错且无页面级水平滚动（仅移动端筛选标签行内部横向滚动）。`localStorage` 读写均须包裹在 `try/catch` 中，确保隐私模式绝不报错。
- `dist/` 体积控制在 20 MB 以下（目标 12 MB 以内）。
- 严禁使用 lorem ipsum、占位水词或浮夸营销词。不添加 meta description、Open Graph 标签、JSON-LD 或 sitemap，仅保留 `<title>` 与 favicon。

---
— Prompt by VibeFather · https://vibefather.ai/t/family-winery-and-vineyard-website · CC BY-NC 4.0（非商业用途；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
