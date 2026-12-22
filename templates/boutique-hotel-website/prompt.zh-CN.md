> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品酒店网站

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
为位于 [PLACE] 之上的 [STAY]「[BRAND]」打造一个三页静态网站。它必须呈现真实运营酒店的质感：真实的海岸摄影与风格统一的室内摄影、包含面积、可住人数、以 [CURRENCY] 计价的每晚房价及设施清单的客房目录、纯客户端的空房查询与预订组件（日期区间日历、入住人数、房型选择、价格明细、带预订参考编号的模拟确认页）、含营业时间与招牌菜品的餐厅及酒吧介绍、季节性优惠、住客评价、常见问题、联系方式与 SVG 绘制地图，以及带交互式 SVG 地图的周边指南页面。页面包括：`index.html`（首页）、`rooms.html`（客房与房价）、`guide.html`（周边指南）。

- 受众：计划两至四晚海岸短途度假的情侣和小家庭，希望在预订前看清客房实景、了解确切价格并核对日期；以及寻找安静落脚点的徒步者与美食旅行者。
- 目标：以尽可能少的步骤引导访客从第一张照片直达带准确报价与日期校验的预订请求，同时充分展现客房、餐饮与周边风光，让这次入住显得物有所值。
- 语调：克制、具体、温暖。使用简短的陈述句和确切的事实（面积、时间、距离、价格），以朴实克制的表达取代夸张最高级。绝不使用「奢华」「难忘」「静谧隐世」或「宝藏秘境」等陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `motion/react` 导入）(MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource-variable/hanken-grotesk (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、@vitejs/plugin-react（开发依赖）(MIT)、tailwindcss、postcss、autoprefixer（开发依赖）(MIT)、typescript（开发依赖）(Apache-2.0)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 的 `react-ts` 模板初始化项目。`package.json` 脚本：`dev = vite`，`build = tsc -b && vite build`，`preview = vite preview`。
  - `vite.config.ts`：`plugins: [react()]`，`base: './'`，`build.sourcemap: false`，`build.outDir: 'dist'`，`build.rollupOptions.input = { main: 'index.html', rooms: 'rooms.html', guide: 'guide.html' }`（每项均通过 `path.resolve(__dirname, ...)` 解析）。
  - 项目根目录放置三个 HTML 入口文件（`index.html`、`rooms.html`、`guide.html`），均包含 `<title>[BRAND] · 首页|客房与房价|周边指南</title>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<div id='root'>`，以及分别指向 `src/entries/home.tsx`、`src/entries/rooms.tsx` 或 `src/entries/guide.tsx` 的模块脚本。
  - `src/main.css`：包含 `@tailwind base/components/utilities`；在此处或 `src/fonts.ts` 中引入字体：`@fontsource/cormorant-garamond/400.css`、`500.css`、`600.css`、`400-italic.css`；`@fontsource-variable/hanken-grotesk`；`@fontsource/ibm-plex-mono/400.css`、`500.css`。
  - `tailwind.config.ts`：`content: ['./index.html','./rooms.html','./guide.html','./src/**/*.{ts,tsx}']`；`theme.extend.colors = { paper:'#F4EFE6', shell:'#EAE3D6', ink:'#1F2A30', slate:'#46565E', mist:'#8B979B', rule:'#D3CABB', rust:'#B5532E', 'rust-deep':'#8F3F21', sea:'#DCE4E3', night:'#172126', kelp:'#56634B' }`；`fontFamily = { display:['"Cormorant Garamond"','Georgia','serif'], sans:['"Hanken Grotesk Variable"','system-ui','sans-serif'], mono:['"IBM Plex Mono"','ui-monospace','monospace'] }`；`letterSpacing.label = '0.18em'`。
  - 所有文案、房价、房型数据、菜品、优惠、评价、常见问题、周边去处与地图标注坐标均集中保存在单一文件 `src/content.ts` 中，并以带类型的常量导出。组件仅从该文件读取数据。当变量值与默认值不同时，重写 `content.ts` 中的全部文案以契合新品牌、新地点与新物业，同时保持相同的结构、条目数量与篇幅。
  - `src/components` 中的共享组件：`Header`、`Footer`、`Reveal`（motion 动效封装）、`PhotoBand`、`BookingWidget`（含 `Calendar`、`GuestStepper`、`RoomPicker`、`PriceSummary`、`Confirmation`）、`BookingDrawer`、`Accordion`、`CoastMap`（SVG）、`SectionLabel`。
  - `src/lib/booking.ts` 中以纯函数实现预订逻辑：`isUnavailable(date, roomIndex)`、`nightsBetween`、`priceFor(roomId, checkIn, checkOut, adults, children)`、`referenceCode(input)`。日期统一采用本地 `YYYY-MM-DD` 字符串处理，不引入日期库。
  - 图片存放于 `public/images`（下载文件详见「素材」），以 `./images/<file>` 相对路径引用。`public/favicon.svg` 为 32×32 铁锈红（`#B5532E`）圆角正方形（`rx 7`），内含三条暖纸色横向波浪线条。
  - 在项目根目录编写 `ASSETS.md`，列出每一个第三方文件：路径、来源 URL、作者、许可证。添加 `README.md` 说明 `npm install` / `npm run dev` / `npm run build`。

## 变量
- [BRAND] — 酒店名称（默认：「礁屿居」）。虚构酒店名称。用于文字标识、页面标题、正文文案以及预订参考编号前缀。
- [PLACE] — 所在地点（默认：「珀斯凯尔岬」）。虚构的岬角、村落或山谷。用于文案、周边指南和地图标签。
- [STAY] — 酒店物业描述（默认：「花岗岩岬角上的 24 间客房酒店」）。说明物业类型及客房总数。客房目录中各房型数量之和必须等于此总数。
- [CURRENCY] — 货币符号（默认：「€」）。用于所有房价与总价的符号。按该货币惯常格式书写（如 €165、1 650 kr）。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/boutique-hotel-website（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按新值重写所有标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键组织，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boutique-hotel-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
