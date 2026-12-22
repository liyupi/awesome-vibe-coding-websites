> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 珠宝在线商店

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为位于 [CITY] 的虚构独立珠宝工坊 [BRAND] 构建一套完整的四页精品珠宝线上商店，呈现以 [MATERIAL] 打造的 [COLLECTION] 系列。页面包括：`index.html`、`shop.html`、`product.html?p=<slug>`（无查询参数打开时默认展示首件商品）以及 `checkout.html`。完整包含金属与宝石组合筛选、排序、商品画廊、指圈尺码、刻字定制、礼盒包装与贺卡留言、持久化购物袋抽屉以及三步模拟结账流程。满 $[SHIP_FREE] 享免邮配送。所有逻辑均在浏览器本地运行；绝不向外发送任何付款、订单或邮件。

- 目标受众：独立珠宝工作室与设计驱动的小型零售品牌，以及在选购心仪赠礼或贴身纪念首饰前，希望清楚了解材质、尺码、定制刻字与配送信息的顾客。
- 核心目标：让精炼的珠宝系列显得真实可触且值得信赖，帮助访客无需四处翻找即可完成单品配置，并提供从浏览发现到模拟下单确认的完整静态购物体验。
- 语气风格：亲密、精准且笃定。使用凝练的感官表达与具体的工艺事实，避免浮夸最高级、紧迫感催促或陈旧的奢侈品套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react（MIT）、react-dom（MIT）、motion（motion.dev，从 `'motion/react'` 导入）（MIT）、lucide-react（ISC）、tailwindcss（MIT）、postcss（MIT）、autoprefixer（MIT）、vite（MIT）、@vitejs/plugin-react（MIT）、typescript（Apache-2.0）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/manrope（OFL-1.1）
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。在项目根目录创建四个真实 HTML 入口页：`index.html`（`src/main-home.tsx`）、`shop.html`（`src/main-shop.tsx`）、`product.html`（`src/main-product.tsx`）与 `checkout.html`（`src/main-checkout.tsx`）。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), shop: resolve(__dirname, 'shop.html'), product: resolve(__dirname, 'product.html'), checkout: resolve(__dirname, 'checkout.html') } } }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content: ['./index.html', './shop.html', './product.html', './checkout.html', './src/**/*.{ts,tsx}']`。将全部设计色彩以短横线命名（kebab-case）键注册到 `theme.extend.colors`；`fontFamily` 设为 `display: ['Cormorant Garamond', 'Georgia', 'serif']` 与 `sans: ['Manrope', 'system-ui', 'sans-serif']`；`maxWidth.container` 为 `1360px`。
  - 在 `src/fonts.ts` 中引入 `@fontsource/cormorant-garamond/400.css`、`/500.css`、`/600.css` 以及 `@fontsource/manrope/400.css`、`/500.css`、`/600.css`、`/700.css`。在四个入口文件中均引入 `src/fonts.ts` 与 `src/index.css`。
  - 将全部文案、价格、商品、规格、筛选、政策、图片路径与结账标签集中存放在强类型的 `src/content.ts` 中。新增 `src/lib/brand.ts` 从 `[BRAND]` 派生 `brandSlug`（转小写并将连续非字母数字字符替换为连字符），以及 `emailDomain`（去除连字符后拼接 `'.com'`）。在 `src/lib/storage.ts` 中实现以 `brandSlug` 为键前缀的安全 `localStorage` 读写助手。
  - `src/lib/product.ts` 读取 `product.html?p=<slug>` 并返回对应商品；若参数缺失或无法匹配，则返回第一件商品，绝不呈现 404 空页。`src/lib/price.ts` 集中计算基础价、刻字（+$25）、礼盒包装（每条购物项 +$8）、数量、商品小计、运费（低于 $[SHIP_FREE] 为 $12，否则 $0）与总计。
  - 在 `src/store/cart.ts` 中用 `useSyncExternalStore` 实现轻量的外部购物袋状态库。每条购物项记录商品 slug、规格、尺码、刻字内容、是否礼盒包装、贺卡留言、数量与复合键。暴露 `addLine`、`setQuantity`（1–6）、`removeLine`、`clearCart`、`openCart` 与 `closeCart`；在 `brandSlug + ':cart'` 下持久化并在每个 HTML 页面安全恢复。
  - 组件清单：`AnnouncementBar`、`Header`、`MobileMenu`、`Footer`、`CartButton`、`CartDrawer`、`ProductCard`、`Reveal`、`Newsletter`、`Hero`、`FeaturedPieces`、`MaterialStory`、`GiftPanel`；商店页 `FilterBar` 与 `ProductGrid`；商品页 `Gallery`、`VariantPicker`、`RingSizeDialog`、`EngravingField`、`GiftOptions`、`PurchasePanel`、`ProductAccordions` 与 `RelatedPieces`；结账页 `CheckoutSteps`、`DetailsForm`、`DeliveryForm`、`ReviewOrder` 与 `MockConfirmation`。每个页面均渲染共享的公告栏、顶栏、购物袋抽屉与页脚。
  - 首次构建前，使用 `curl -L -o` 将「素材」中列出的全部图片按完全一致的文件名下载至 `public/images/`。运行时代码与构建过程绝不拉取远程资源。
  - 按「素材」说明创建 `public/favicon.svg`。所有 HTML 文件设置 `lang="zh-CN"`、`<meta name='theme-color' content='#F4EFE6'>` 与本地 favicon 链接。页面标题分别为：首页「[BRAND] — [COLLECTION]」、商店页「全系列作品 — [BRAND]」、商品页「选购 — [BRAND]」（加载后替换为商品名称）、结账页「结账 — [BRAND]」。
  - 严格按「素材」说明在项目根目录编写 `ASSETS.md`。确保 `dist/` 小于 20 MB，包含带哈希的本地 JS/CSS、`woff2` 字体、四个 HTML 文件、favicon 与六张图片。

## 变量
- [BRAND] — 珠宝品牌名（默认：「奥雷与谷」）。用于文字徽标、页面标题、页脚、派生邮箱域名与 localStorage 键名的虚构工坊名；切勿使用真实珠宝世家或零售商。
- [CITY] — 工坊城市（默认：「俄勒冈州波特兰」）。用于工坊故事、配送说明与页脚。城市可为真实地名，街道地址与商号保持虚构。
- [COLLECTION] — 系列名称（默认：「静光」）。两至四个字，用于首屏眉标、精选系列导语与页面标题。
- [MATERIAL] — 材质故事（默认：「再生黄金与白色蓝宝石」）。本系列的核心金属与宝石主张，驱动首屏、材质故事、商品与保养文案，同时保持布局不变。
- [SHIP_FREE] — 免邮门槛（默认：「150」）。仅填数字，驱动公告栏、购物袋运费计算、进度提示与结账复核；建议保持在 100 至 300 之间。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/jewelry-online-store 的小号「Template by VibeFather」链接（默认：是；删除此行可移除）。

下方「页面与区块」中的文案均按默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/jewelry-online-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
