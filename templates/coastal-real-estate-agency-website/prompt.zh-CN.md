> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海滨房产中介网站

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
为独立房产中介机构「[BRAND]」打造一个三页静态网站，专注代理 [REGION] 沿岸海滨小镇 [TOWN] 的住宅买卖。页面包括：首页（`index.html`）、带筛选与排序的全部房源页（`listings.html`），以及按查询参数展示的房源详情页（`listing.html?id=<listing-id>`）。内含十套虚构住宅，配有真实 CC0 协议住宅外观摄影、共享的 AI 生成室内摄影、SVG 户型平面图、SVG 街区地图、房贷计算器、纯客户端预约看房表单、带姓名缩写徽章的经纪人卡片、市场统计数据、近期成交房源及免费估价号召区块。全部文案与房源数据集中保存在单一文件 `src/content.ts` 中。下文文案基于默认变量值编写；如果变量值不同，请重写每一处文案、房源名、街道与社区名以贴合新设定，同时保持相同的结构、篇幅与条目数量。

- 受众：在 [TOWN] 购房或售房的人群：改善或置换的本地家庭、来自大城市的度假房买家，以及在决定挂牌前希望先做专业估价的业主。
- 目标：引导访客浏览与筛选房源、打开详情页、预约实地看房或申请免费估价。预约看房与免费估价是两大核心转化目标。
- 语调：沉稳、在地、具体，宛如一家在同一片街区深耕二十年的老牌中介。语句简短、数字扎实，绝不使用夸张词汇（禁用「惊艳」「梦想之家」「奢华海居」）。价格与事实始终精准无误。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react 18 (MIT)、react-dom 18 (MIT)、lucide-react (ISC)、@fontsource-variable/fraunces (OFL-1.1)、@fontsource/instrument-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、vite 5 + @vitejs/plugin-react (MIT)、tailwindcss 3.4 + postcss + autoprefixer (MIT)、typescript (Apache-2.0)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest`（React + TypeScript 模板）初始化。`package.json` 的 `build` 脚本为 `tsc -b && vite build`。
  - 项目根目录放置三个 HTML 入口文件：`index.html`、`listings.html`、`listing.html`，分别加载入口 `src/pages/home.tsx`、`src/pages/listings.tsx`、`src/pages/listing.tsx`。各页面设置 `<title>[BRAND] · [TOWN] 在售房源</title>`（房源详情页在运行时动态替换为 `'<街道地址> · [BRAND]'`）并链接 `public/favicon.svg`。
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，`build.rollupOptions.input = { index: 'index.html', listings: 'listings.html', listing: 'listing.html' }`。不引入路由库：每个页面为独立的 React 根节点。
  - `tailwind.config.ts`：`content: ['./*.html', './src/**/*.{ts,tsx}']`；扩展色彩 `sand: '#F6F1E9'`、`shell: '#FFFDF9'`、`ink: '#13262F'`、`drift: '#6B6359'`、`line: '#E2D9CB'`、`teal: '#2F6F6A'`、`tealdark: '#245652'`、`coral: '#D9694A'`、`foam: '#DCE8E4'`、`sea: '#BFD5D8'`；`fontFamily` 配置 `display: ['Fraunces Variable', 'Georgia', 'serif']`、`sans: ['Instrument Sans', 'system-ui', 'sans-serif']`、`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`；`maxWidth.container: '1240px'`。
  - `src/main.css`：包含 `@tailwind base/components/utilities`，从 `src/fonts.ts` 引入 Fontsource CSS（`fraunces variable`；`instrument-sans` 400、500、600；`ibm-plex-mono` 400、500），`body` 设为 `bg-sand text-ink font-sans antialiased`，定义首屏缩放与灯箱淡入关键帧，以及禁用所有动画与过渡的 `@media (prefers-reduced-motion: reduce)` 代码块。
  - `src/content.ts` 集中保存全部文案、机构信息、四位经纪人、十套房源（含照片路径、图集、户型方案 id、地图坐标、介绍与亮点）、地图兴趣点、市场统计与客户证言。组件内严禁硬编码文案。
  - `src/components/` 中的共享组件：`Header`、`Footer`、`ListingCard`、`StatusBadge`、`FactsRow`、`Reveal`（`IntersectionObserver` 封装）、`CountUp`、`Lightbox`、`FloorPlan`、`NeighbourhoodMap`、`MortgageCalculator`、`ViewingForm`、`ValuationBand`、`Monogram`、`FilterBar`。
  - `src/lib/format.ts`：`formatPrice(n)` 使用 `Intl.NumberFormat('en-US', { maximumFractionDigits: 0 })` 并加前缀 [CURRENCY]（例如 `$1,185,000`）；`formatCompact(n)` 输出 `$1.19M` 或 `$705k` 供图表标签使用。
  - `src/lib/params.ts`：使用 `URLSearchParams` 与 `history.replaceState` 读写筛选参数，刷新或分享链接后条件依然保留；切换筛选时不重载页面。
  - 收藏房源：每张房源卡片上的心形按钮将房源 id 切换存入 `localStorage` 的 `'saved-homes'` 键；当至少收藏 1 套房源时，页眉心形图标旁显示数量角标。
  - 构建前先用 `curl` 将「素材」中列出的全部图片下载至 `public/images/`，并在项目根目录创建 `ASSETS.md` 列出每个文件的路径、来源 URL、作者与许可证。

## 变量
- [BRAND] — 房产中介名称（默认：「潮汐居房产」）。虚构中介机构名称，以衬线体文字标识呈现。
- [TOWN] — 小镇名称（默认：「艾勒里港」）。机构专注深耕的唯一小镇。请虚构名称，勿用真实地名。
- [REGION] — 海岸或区域（默认：「卡尔德海岸」）。用于首屏副标题及页脚。
- [CURRENCY] — 货币符号（默认：「$」）。所有价格的前缀；货币为 `$` 时面积单位采用 sq ft，使用其他货币时切换为 m²。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/coastal-real-estate-agency-website（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按新值重写所有标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键组织，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/coastal-real-estate-agency-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
