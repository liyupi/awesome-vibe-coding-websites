> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 时尚在线商店

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
为立足 [CITY]、专注 [MATERIAL] 的小众服装品牌 [BRAND] 打造的四页独立电商网站，订单满 $[SHIP_FREE] 免运费。整体体验须如同一家真实的精品网店：大片式首页、带筛选与排序的系列商品网格、带颜色尺码规格、尺码指南与数量选择器的商品详情页、品牌关于页、带免运费进度条的购物车抽屉，以及完全在客户端运行的模拟结账流程（填写收货信息 → 核对订单 → 下单成功），清晰注明仅为演示。页面包含：`index.html`、`shop.html`、`product.html?p=<slug>`（无查询参数打开时默认显示首款商品）、`about.html`。购物车状态持久化于 `localStorage`，不向外部提交或扣款。

- 目标受众：28–50 岁、喜爱静奢穿搭通讯、奉行「少买精挑」的消费者。他们第一看重面料成分，第二看重价格，对需要四处翻找尺码表或运费标准的网店毫无耐心。
- 核心目标：促成服饰购买并沉淀邮件订阅读者。访客在十秒内应能领会品牌气质并看到新品；在两分钟内选好规格加入购物袋，并直观看到免运费进度条推进。
- 语气风格：沉静而具体，如同一张精致的成衣洗水标。句式短促，写明真实的面料克重与洗护事实，不堆砌浮夸修饰词，不使用感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/playfair-display (OFL-1.1)、@fontsource-variable/figtree (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。在项目根目录创建四个真实 HTML 页面：`index.html`（入口 `src/main-home.tsx`）、`shop.html`（`src/main-shop.tsx`）、`product.html`（`src/main-product.tsx`）与 `about.html`（`src/main-about.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), shop: resolve(__dirname, 'shop.html'), product: resolve(__dirname, 'product.html'), about: resolve(__dirname, 'about.html') } } }`。不要将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 使用 Tailwind 3.4（tailwindcss + postcss + autoprefixer），`content: ['./index.html', './shop.html', './product.html', './about.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以 kebab-case 键名添加到 `theme.extend.colors`（`bone`、`warm-white`、`linen`、`card`、`ink`、`ink-soft`、`taupe`、`rule`、`ochre`、`ochre-deep`、`olive-gray`），配置 `fontFamily`：`display: ['Playfair Display Variable', 'Georgia', 'serif']`、`sans: ['Figtree Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `2px`（近乎直角），并添加 `maxWidth: { container: '1280px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/playfair-display'` 与 `'@fontsource-variable/figtree'`；在全部四个入口文件中导入 `src/fonts.ts` 和 `src/index.css`。
  - 文件结构：`src/content.ts`（统一存放全部文案、数字、商品、规格、颜色、尺码、筛选、政策、面料说明与图片路径，带完整类型）；`src/lib/brand.ts`（`brandSlug` = `[BRAND]` 小写并将连续非字母数字替换为 `'-'`，`emailDomain` = 去连字符的 `brandSlug` + `'.com'`）；`src/lib/storage.ts`（包裹在 `try/catch` 中的安全 `localStorage` 读写，键名以 `brandSlug + ':'` 为前缀）；`src/lib/product.ts`（读取 `product.html?p=<slug>` 参数，返回匹配商品或默认第一款商品，绝不出现 404）；`src/lib/filters.ts`（依据 `content.ts` 定义的筛选组实现 `applyFilters` 与 `sortProducts`）。
  - 状态管理：`src/store/cart.ts` 为轻量外部 store（`useSyncExternalStore`），管理购物袋行项 `{ key: '<slug>|<color>|<size>', slug, color, size, qty }`、抽屉开关态与结账步骤，持久化至 `localStorage` 键 `brandSlug + ':cart'`。提供 `addToCart`、`setQty`、`removeLine`、`openCart`、`closeCart`；每个页面均可从页眉打开购物车抽屉。
  - 组件放在 `src/components/`：`AnnouncementBar.tsx`、`Header.tsx`、`MobileMenu.tsx`、`CartButton.tsx`（含数量角标）、`CartDrawer.tsx`（`LineRow.tsx`、`FreeShipBar.tsx`）、`Checkout.tsx`（`ShippingForm.tsx`、`Review.tsx`、`Placed.tsx`）、`ProductCard.tsx`（悬停切图、色点展示）、`Reveal.tsx`、`Eyebrow.tsx`、`Newsletter.tsx`、`Footer.tsx`；首页组件：`Hero.tsx`、`NewArrivals.tsx`、`MaterialsStrip.tsx`、`EditorialBand.tsx`；选购页组件：`ShopMasthead.tsx`、`FilterBar.tsx`（筛选芯片 + `SortSelect`）、`Grid.tsx`；详情页组件：`Gallery.tsx`、`VariantPicker.tsx`（`ColorSwatches`、`SizePicker`）、`QtyStepper.tsx`、`SizeGuide.tsx`（含代码绘制表格的手风琴）、`AddToCart.tsx`、`CareFacts.tsx`、`Related.tsx`；关于页组件：`Story.tsx`、`Process.tsx`、`ContactBlock.tsx`。由 `src/pages/Home.tsx`、`Shop.tsx`、`Product.tsx`、`About.tsx` 组合页面，每页均渲染 `AnnouncementBar`、`Header`、`CartDrawer` 与 `Footer`。
  - 首次构建前，使用 `curl -L -o` 将「素材」下列出的全部图片按给定精确文件名下载到 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「素材」说明编写 `public/favicon.svg`。全部四个 HTML 文件均设置 `<meta name='theme-color' content='#FAF7F1'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。页面标题：`index.html` 为 `<title>[BRAND] — 产自[CITY]的[MATERIAL]服饰</title>`，`shop.html` 为 `<title>全部商品 — [BRAND]</title>`，`product.html` 为 `<title>选购 — [BRAND]</title>`（商品页加载后将 `document.title` 动态更新为当前商品名称），`about.html` 为 `<title>关于 — [BRAND]</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含四个 HTML 文件、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张图片，总体积控制在 12 MB 以内。

## 变量
- `[BRAND]` — 品牌名称（默认："折纹织造"）。虚构的独立服饰品牌名，用于文字标志、页面标题、公告栏、页脚、邮箱（`hello@` + 去连字符的 `brandSlug` + `.com`）及 localStorage 键名。切勿使用真实服饰品牌或零售商。
- `[CITY]` — 工作室城市（默认："葡萄牙里斯本"）。品牌所在城市，用于关于故事、产地标注与页脚。城市可为真实城市，工作室街道须保持虚构。
- `[MATERIAL]` — 核心面料（默认："亚麻与美利奴羊毛"）。品牌专注的两种面料（如「亚麻与美利奴羊毛」、「有机棉与丹宁」），驱动首页材质区块、商品面料行、品牌故事与洗护文案。须严格保持两种面料。
- `[SHIP_FREE]` — 免运费门槛（默认："200"）。纯数字免邮阈值，驱动公告栏、购物车抽屉免邮进度条计算与结账核对行。建议保持在 100–300 之间。
- `[CREDIT]` — 在页脚保留一处小字「Template by VibeFather」链接，指向 https://vibefather.ai/t/fashion-online-store（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。若你修改了变量值，请同步改写每一处标题、商品名称、面料行、材质带、政策、公告与常见问题，使其贴合新品牌且真实可信，同时保持相同的结构与数量。版式、配色、字体与动效须严格遵循以下规范。
请将全部文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fashion-online-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
