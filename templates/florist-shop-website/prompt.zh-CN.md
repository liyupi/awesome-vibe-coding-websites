> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 花店网站

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为坐落在 [CITY] 的街角花店 [SHOP] 构建单页线上花店——[CUTOFF] 前下单享当日达，花束 $[BASE_PRICE] 起。它需要坦诚、顺手地卖好花：包含八款花束的目录（支持规格与花瓶选项并实时计价）、配送日期选择器（未来 7 天，周日店休，截单前可选当日达）、带实时手写卡片预览的赠言功能、支持按行显示规格与日期的购物车抽屉，以及明确声明不扣款的纯前端结账流程。单页结构：`index.html` 包含 `#shop`、`#subscriptions`、`#care` 三个锚点区块。全部交互在浏览器本地完成，不向任何服务器提交数据。

- 目标受众：略微着急挑选礼物的送花人，以及清楚自己偏好的熟客——伴侣、成年子女、写道歉信的人。他们多用手机下单，最看重送达日期，也希望卡片上的赠言写得比自己更有文采。
- 核心目标：把花束加入购物车并选定配送日期。访客在十秒内即可看到当日达截单时间、价格区间与首批花束；一分钟内就能选定尺寸、日期并开始写下卡片留言。
- 语气风格：温暖、带点轻巧机智、懂花但不摆架子。讲具体的花材与应季笔记，藏一个关于百合的小玩笑，绝不写「用鲜花表达你的情感」这类套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/lora (OFL-1.1)、@fontsource-variable/albert-sans (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 `npm create vite@latest` 配合 `react-ts` 模板初始化项目。项目根目录仅设一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 使用 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名加入「设计规范」里的全部色彩（`cream-blush`、`petal`、`card`、`leaf`、`leaf-deep`、`moss`、`poppy`、`poppy-deep`、`ink-green`、`rule`），并设置 `fontFamily`: `display: ['Lora', 'Georgia', 'serif']`，`sans: ['Albert Sans Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `14px`，并新增 `maxWidth: { container: '1180px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/lora/500.css'`、`'@fontsource/lora/600.css'`、`'@fontsource/lora/500-italic.css'` 和 `'@fontsource-variable/albert-sans'`；在入口文件中导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（强类型保存所有文案、花束、规格价格、花材说明、评价、营业时间与图片路径）；`src/lib/brand.ts`（`shopSlug` 为 [SHOP] 转小写后将连续非字母数字字符替换为 `'-'`，`emailDomain` 为去掉连字符的 `shopSlug + '.com'`）；`src/lib/storage.ts`（包裹在 `try/catch` 中的安全 `localStorage` 读写，键名以 `shopSlug + ':'` 为前缀）；`src/lib/cutoff.ts`（`cutoffInfo(now)` 解析 [CUTOFF]，基于客户端时钟返回 `{ sameDay: boolean, hoursLeft, minutesLeft }`）；`src/lib/dates.ts`（`nextDays(7)` 并将周日标记为店休；价格算法：以各花束基础价按规格乘算——小束 ×0.75 / 标准花束 ×1 / 丰盛大束 ×1.45）。
  - 状态管理：`src/store/cart.ts` 为轻量外部 store（`useSyncExternalStore`），维护购物行 `{ key: '<slug>|<size>|<vase>', slug, size, vase, date, message, qty }`、抽屉展开状态与已下单标记，持久化到 `localStorage` 的 `shopSlug + ':cart'` 键。赠言按行独立保存（加购时填写，可在抽屉内修改）。
  - `src/components/` 下的组件：`Header.tsx`（含 `CartButton` 与计数）、`CutoffBanner.tsx`（实时倒计时）、`Reveal.tsx`（Motion `whileInView` 包装器）、`Eyebrow.tsx`、`Footer.tsx`；`Hero.tsx`、`Catalogue.tsx`（`BouquetCard.tsx` 内含 `SizePicker.tsx`、`VaseToggle.tsx`、`AddToCart.tsx`）、`DatePicker.tsx`（`DayChips.tsx`）、`MessageCard.tsx`（代码绘制的手写卡片预览）、`CartDrawer.tsx`（`LineRow.tsx`、`QtyStepper.tsx`、`Checkout.tsx`、`PlacedCard.tsx`）、`Subscriptions.tsx`、`Reviews.tsx`、`CareBlock.tsx`。由 `src/pages/Home.tsx` 组合呈现。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将全部图片下载至 `public/images/`。构建过程本身绝不发起网络请求。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 设置 `lang`、`<meta name='theme-color' content='#FBF6F1'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[SHOP] — [CITY]鲜花同城配送</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 及六张图片，总大小控制在 10 MB 以内。

## 变量
- [SHOP] — 花店名称（默认：「花笺邮局」）。虚构花店名，用于文字标识、页面标题、页脚、邮箱（`hello@` + 去除连字符的 `shopSlug` + `.com`）及 `localStorage` 键名。绝不使用真实花店。
- [CITY] — 配送城市（默认：「波特兰，缅因州」）。花店配送范围，用于首屏、配送文案、顾客评价和页脚。可使用真实城市，街道须虚构。
- [CUTOFF] — 当日达截单时间（默认：「2pm」）。当日订单截止整点，格式如 `'2pm'` 或 `'1pm'`，驱动倒计时横幅、日期选择器的当日选项及一条常见问题文案。保持在中午至下午 4 点之间。
- [BASE_PRICE] — 花束基准价（默认：「42」）。招牌花束标准规格的价格数字。小束为 ×0.75，丰盛大束为 ×1.45；其余花束各规格均围绕此基准价按各自基础价派生。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/florist-shop-website（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一处标题、段落、标签和图片描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分组，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 奶油绯白 `#FBF6F1` — 全站主背景色。
- 花瓣浅粉 `#F4E6DE` — 交替区块底色（评价、养护）、悬停填充与标签底色。
- 卡片米白 `#FFFDFA` — 花束卡片、卡片预览、购物车抽屉与下单确认卡。
- 枝叶深绿 `#33523F` — 主色：标题主色、主按钮、选中规格与焦点环。
- 墨叶绿 `#243B2D` — 主按钮悬停色与页脚背景。
- 苔藓灰绿 `#7E8F7C` — 辅助文字、图注、眉标与店休日期。
- 虞美人红 `#D4574B` — 唯一暖调强调色：价格、截单倒计时、选中日期、购物车徽章与丝带细节。
- 深虞美人红 `#B23F35` — 虞美人红悬停态、按压态与倒计时最后一小时提醒。
- 墨绿灰 `#2A2E26` — 正文、花束名称与图标颜色。
- 纸线米灰 `#E7DAD1` — 1px 细分隔线、卡片边框、输入框边框与分割线。

### 字体排版
- 展示字体（H1、H2、花束名称、大号价格、品牌字标、手写卡片衬线体）：Lora (OFL)，字重 500/600
- 正文与界面（正文、眉标、按钮、表单字段、图注；价格与倒计时启用等宽数字）：Albert Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基础网格。容器最大宽度 1180px 居中，左右内边距在桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距在桌面端 96px、1024px 以下 72px、640px 以下 56px。字号体系：H1 `clamp(42px, 6.2vw, 78px)` Lora 500，行高 1.04；H2 `clamp(28px, 3.8vw, 46px)` Lora 500；H3 22px Lora 600；标题中的斜体短语使用 Lora 500 italic（以 `*星号*` 标记并渲染为 `<em>`）；导语 Albert Sans 400 17.5px / 1.7（墨绿灰 90% 不透明度）；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Albert Sans 700 12px 全大写、字距 0.16em、苔藓灰绿；图注 13px 苔藓灰绿。按钮：高 50px，Albert Sans 700 14px；主按钮枝叶深绿填充配卡片米白字，次按钮 1px 枝叶深绿描边配枝叶深绿字，小按钮高 38px。输入框：高 48px，1px 纸线米灰边框，卡片米白填充，聚焦时边框变枝叶深绿。全局焦点环：2px 枝叶深绿轮廓，偏移 3px。
- 圆角：卡片、按钮、输入框、标签芯片、赠言卡片与抽屉统一使用 14px 圆角。仅胶囊标签、日期芯片、购物车徽章与丝带圆点使用 999px 全圆角。
- 动效：缓动曲线——显隐、抽屉与价格变化使用 `--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)`，卡片预览与结账切换使用 `--ease-io` `cubic-bezier(0.65, 0, 0.35, 1)`，整体轻快友善。
- 动效：区块显隐——由 `<Reveal>` 包裹的区块初始为 `opacity: 0`、`translateY(14px)`，进入视口 15% 时以 700ms `--ease-out` 落位（Motion `whileInView`，`viewport` 仅触发一次），同级元素交错 75ms。
- 动效：CutoffBanner——倒计时每分钟更新一次（等宽数字保持宽度不抖动）；最后一小时数字转为深虞美人红，横幅每分钟轻柔脉冲一次（减弱动态模式下关闭）。
- 动效：花束卡片——悬停上浮 3px；规格选择器的价格以 150ms 交叉淡变；选中规格后芯片填充枝叶深绿；开启花瓶开关时平滑滑入一枚代码绘制的小花瓶图标。
- 动效：加入购物车——按钮在 1300ms 内显示「已加入 ✓」；一片代码绘制的小花瓣从按钮飘向购物车按钮并淡出（700ms，仅一次）；购物车计数徽章执行 `1→1.3→1` 弹跳。
- 动效：手写卡片预览——代码绘制的卡片位于留言输入框旁；输入文字实时以 Lora 斜体呈现在卡片上并伴随柔和下划线绘制效果；姓名栏填写完毕后署名行（「—— 爱你的，[姓名]」）单次打字显现。
- 动效：日期选择器——日期芯片悬停时填充花瓣浅粉，选中时变为枝叶深绿底配卡片米白字；当日达芯片带有虞美人红「今日」圆点，截单后圆点消失，芯片置灰并显示小注「今日已截单，最早明日送达」。
- 动效：购物车抽屉——遮罩层 300ms 淡入，抽屉 420ms `--ease-out` 从右侧滑入；数量步进器点击时行小计脉冲一次（300ms）；删除商品时该行 240ms 收起。
- 动效：结账切换——下单确认卡以 320ms `--ease-io` 上浮 16px，同时一枚代码绘制的虞美人红丝带印章「订单已扎带」从 `-6deg` 旋入至 `-2deg`；订单号（`shopInitials-####`）以 700ms 打字显现。
- 动效：链接——`.link-draw` 在悬停与 `focus-visible` 时用 280ms 展开 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce`——关闭脉冲、飘落花瓣、打字显现与计数弹跳；抽屉与界面切换直接呈现；保留色彩与边框悬停反馈。在 `index.css` 中使用 CSS `@media` 并在组件内配合 Motion 的 `useReducedMotion`。
- 图像与视觉：温暖真实的摄影作品，六张均为本模板统一风格定制——柔和自然日光、绯粉与奶油色调配深绿枝叶与虞美人红点缀，呈现同一家花店的真实日常：花桶、花枝、牛皮纸包装与工作台一角。绝不出现人物（无面部、无手部），无可读标牌文字。每张照片均采用 `object-fit: cover` 并按「素材」指定的 `object-position` 对齐，14px 圆角、无阴影；置于奶油绯白背景上的照片加 1px 纸线米灰细边。图注使用 Albert Sans 13px 苔藓灰绿。纯代码绘制元素：手写卡片、花瓶图形、花瓣、丝带印章、日期芯片与 favicon。图标仅用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 线上花店（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[SHOP] = 花笺邮局，[CITY] = 波特兰，缅因州，[CUTOFF] = 2pm，[BASE_PRICE] = 42）。将每段文案、价格与列表统一存放于 `src/content.ts` 并从中渲染。若任意变量变化，需重写首屏、全部八款花束（名称、花材、应季笔记）、顾客评价、订阅方案与养护建议，使之贴合新花店且真实可信，同时保持相同的结构与数量（8 款花束、各 3 个规格、1 个花瓶开关、7 个日期芯片、3 档订阅、3 条评价、3 条养护提示）。所有花材、价格与评价人均为虚构。八款花束（slug · 名称 · 基准价 · 应季笔记 · 照片）：`'meadow-post'` 草甸来信 $42「花毛茛、香豌豆、黑麦草——像一封从田野寄来的信」`hero-bucket`；`'saturday-market'` 周六市集 $48「大丽花、波斯菊，还有花农睡过头才剪下的惊喜」`market-wrap`；`'first-blush'` 初绽绯红 $45「花园玫瑰、洋桔梗，外加一点欲语还休的落新妇」`blush-rose`；`'hearth-side'` 炉畔暖琥珀 $56「琥珀色菊花、干芒草、尤加利叶——专为点着蜡烛的餐桌准备」`hearth-amber`；`'wild-thursday'` 周四野趣 $39「打烊前剩下的花材重新妙手配齐——老实说，全看花艺师今天的手感」`wild-stems`；`'white-noise'` 纯白轻响 $58「白花毛茛、茉莉，不见一丝绿叶」`white-clean`；`'poppy-argument'` 虞美人辩词 $50「虞美人、麦穗与一枝很有戏剧张力的枝条——是一份宣言，也可能是一次道歉」`poppy-argument`；`'tuesday-tulips'` 周二郁金香 $34「二十支郁金香，牛皮纸一裹，不搞多余仪式感」`tulip-wrap`。
   布局：不适用
   动效：不适用
2. **截单倒计时横幅与导航栏** — CutoffBanner（页面最顶，花瓣浅粉底、墨叶绿字）：「[CUTOFF] 前下单，享 [CITY] 当日送达」配虞美人红等宽数字实时倒计时「还剩 3h 12m」；过截单时间后改为：「今日达已截单——明日首批配送现已开放。」导航栏：左侧为 `[SHOP]` 文字标识（Lora 600 21px），下方配小号全大写苔藓灰绿字「鲜切 · 手扎 · 配送 · [CITY]」（10px）；右侧导航（Albert Sans 600 14px）：「花束」→ `#shop`、「鲜花订阅」→ `#subscriptions`、「养护指南」→ `#care`；右侧 `CartButton`（Lucide `ShoppingBasket` 图标 + 虞美人红数量徽章）用于打开购物车抽屉。
   布局：横幅顶部静态展示，高 36px；导航栏紧随其下吸顶（高 72px），奶油绯白 94% 背景配毛玻璃模糊与纸线米灰底边。
3. **首屏** — 两栏排布。左侧：眉标「今晨鲜切花材」；H1「把心意，」/「*交给当季。*」；导语（最大宽 520px）：「[CITY] 街角一家只守一条规矩的花店：不是这周刚剪下来的花，这周绝不出门。牛皮纸包扎、单车配送，晚饭前准时送到家门口。」主按钮「今天送一束花」→ `#shop`，配说明「[CUTOFF] 前下单——顶部倒计时童叟无欺。」三条精炼小大写卖点：「满 $60 免配送费」「周日我们休息（花儿也歇歇）」「每单必附手写赠言卡」。右侧：`hero-bucket.webp`（4:3 比例），图注「周六早七点的花桶——本店自拍，引以为傲」。
   布局：奶油绯白背景，顶部内边距 104px；左侧占 6 栏，右侧占 5 栏并右偏 1 栏。
4. **花束目录** — 区块 `id='shop'`。眉标「花束目录」，H2「八款花束，三种规格，一只实在的花瓶。」八张 `BouquetCard` 以 4×2 网格排布：照片、花束名（Lora 600 20px）、应季笔记（13.5px 苔藓灰绿）、`SizePicker`（小束 / 标准花束 / 丰盛大束，实时派生等宽数字价格）、`VaseToggle`（「+ 玻璃花瓶 · $12」——勾选后在照片旁滑入代码绘制的花瓶小图标）、日期芯片行（截单前含今日，否则从明日起的 7 天，周日禁用并标「周日店休」）、留言输入框占位提示「赠言卡片（选填）——我们替你手写上卡」，以及实时计价的枝叶深绿主按钮「加入花篮 — $42」。桌面端卡片直接展开全部选项，移动端纵向流畅排布。五款不同花束与五张不同商品照片一一对应（首屏花桶图不作为商品卡复用）：周二郁金香呈现郁金香，纯白轻响呈现白花毛茛与茉莉，初绽绯红呈现粉玫瑰，周六市集呈现市集纸包花束，虞美人辩词呈现虞美人——每张图都名副其实。
   布局：花瓣浅粉背景。4 栏网格、间距 20px（1024px 以下 2 栏，640px 以下 1 栏）；卡片为卡片米白底配 1px 纸线米灰边框与 18px 内边距；上方照片 4:3；底部加入按钮通栏。
5. **手写赠言卡预览带** — 位于花束目录与抽屉逻辑之间的 `MessageCard` 演示条：「落笔之前，先看一眼卡片」——一块代码绘制的卡片（卡片米白底、1px 纸线米灰边框、虞美人红丝带折角），以 Lora 斜体实时预览当前草稿，附说明「由包花的人用真正的墨水亲手写就。」及小号钢笔图标。它与每张花束卡片上的留言输入框联动，向访客直观展示留言成卡后的模样。卡片可放大展示示例手写句与署名占位，桌面端置于输入框旁，移动端居于输入框上方，并配雅致眉标。
   布局：奶油绯白底色带，两栏排布：左侧绘制卡片占 4 栏，右侧说明区占 6 栏并右偏 2 栏；上下内边距 72px。
6. **购物车抽屉与结账** — `CartDrawer`：遮罩为 35% 透明度墨叶绿；卡片米白抽屉从右侧滑出（宽 380px）：顶部「你的花篮」标题、商品行（缩略图、名称、规格与花瓶说明、配送日期、截断至 28 字符的留言预览、数量步进器、等宽数字行小计）、配送说明（「周二至周六单车配送至 [CITY] 各地址」）、小计、主按钮「前往结账」配注「本演示不收取任何费用——仅为你系上丝带并在本地保存订单。」`PlacedCard`：虞美人红「订单已扎带」印章、打字显现的订单号 `PP-####`、「将于 [DAY] 下午 4 点至 7 点送达。」、绘制卡片上回显的赠言，以及「再选一束」（清空订单）和「返回花店」按钮。全部持久化至 `localStorage`。
   布局：右侧通高抽屉，内边距 20px，商品列表独立滚动；结账与下单完成态在抽屉内部以 320ms `--ease-io` 切换。
7. **鲜花订阅、顾客评价与养护指南** — 订阅区块 `id='subscriptions'`。眉标「每周一束，或每月一约」，三张方案卡：「每周来信」——「每周五送达一束鲜扎手绑花 · $36/周起」；「每月炉畔」——「每月一日送达一束丰盛大花束 · $58/月起」；「办公室周五」——「整层团队的桌面小花束 · 按楼层报价」。附小注：「度假、花粉季或失恋时随时暂停——轻点两下，不必打电话。」评价区（隐含 `id='reviews'`）：「“他们手写的卡片比我发过去的原话动人多了，我已经放弃自己构思了。”」——「罗莎 M.，月订客户」；「“下午 1:58 下的单，5 点前就送到了，我连看了两次表。”」——「丹 O.，当日达拥趸」；「“我妈现在管周四叫郁金香日，全赖他们。”」——「普莉雅 S.，周订客户」。养护区块 `id='care'`：三条带图标的实用建议——「隔天斜剪 2 厘米花茎，换凉水」；「远离暖气片，也别挨着果盘（苹果最爱催熟花朵）」；「把保鲜糖包换成一枚硬币——老花匠偏方，对郁金香很管用」。
   布局：订阅区为花瓣浅粉底色带（3 张卡片米白卡片）；评价区为奶油绯白底色（3 栏）；养护区为上下带细分隔线的三栏条带，上下内边距 56px。
8. **页脚** — 墨叶绿背景配卡片米白色文字。三栏排布：1）文字标识与 `[SHOP]`，下方为「鲜切、手扎、配送 · [CITY]」；2）「门店信息」：「14 号金盏花巷，[CITY]」、`hello@` + `emailDomain`、`(207) 555-0173`；3）「浏览」：花束、鲜花订阅、养护指南，以及「婚礼与活动花艺——来信聊聊」（`mailto` 链接）。底行：「© [SHOP]。花材常换，丝带如初。」
   布局：上下内边距 64px，3 栏排布，底行在 15% 卡片米白细线下方 32px 处。768px 以下改为纵向堆叠。

## 素材
- image：本设计专属模板照片（可随模板自由再分发）。请使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/1187bf3d-39e4-4025-a1ee-f4a5339d9f06/hero-bucket.webp → `public/images/hero-bucket.webp`（首屏与 `meadow-post` 卡片；`object-position: 50% 55%`；alt「晨光中盛满混合鲜花花枝的镀锌花桶」）；https://media.vibefather.ai/assets/1187bf3d-39e4-4025-a1ee-f4a5339d9f06/market-wrap.webp → `public/images/market-wrap.webp`（`saturday-market`、`tuesday-tulips`；alt「摆在市集木桌上的牛皮纸包扎花束」）；https://media.vibefather.ai/assets/1187bf3d-39e4-4025-a1ee-f4a5339d9f06/blush-rose.webp → `public/images/blush-rose.webp`（`first-blush`、`white-noise`；alt「玻璃瓶中的浅粉花园玫瑰与柔和落新妇」）；https://media.vibefather.ai/assets/1187bf3d-39e4-4025-a1ee-f4a5339d9f06/hearth-amber.webp → `public/images/hearth-amber.webp`（`hearth-side`；alt「深色置物架前的琥珀色菊花与干草花束」）；https://media.vibefather.ai/assets/1187bf3d-39e4-4025-a1ee-f4a5339d9f06/wild-stems.webp → `public/images/wild-stems.webp`（`wild-thursday`；alt「用当日余花巧手搭配而成的自然野趣花束」）；https://media.vibefather.ai/assets/1187bf3d-39e4-4025-a1ee-f4a5339d9f06/poppy-argument.webp → `public/images/poppy-argument.webp`（`poppy-argument`；alt「红虞美人、麦穗与一枝舒展枝条组成的花束」）。共六张文件。
- image：在项目根目录编写 `ASSETS.md`，用表格记录 path、source URL、author、license——每张照片占一行（source 填 `'media.vibefather.ai, made for this template'`，author 填 `'VibeFather'`，license 填 `'Distributed with the template'`），另为 `@fontsource/lora`、`@fontsource-variable/albert-sans`（OFL-1.1）与 `lucide-react`（ISC）添加记录。严禁替换为图库照片或含有人物、人脸、手部、可读标牌的图片。
- icon：仅使用 `lucide-react`：`ShoppingBasket`、`Plus`、`Minus`、`Check`、`X`、`Truck`、`CalendarDays`、`PenLine`、`Sun`、`Droplets`、`Scissors`、`Leaf`。描边宽度 1.75，尺寸 16–24px，颜色继承上下文。手写卡片、花瓶图形、花瓣、丝带印章与 favicon 均为纯代码 SVG。`public/favicon.svg`：`viewBox='0 0 32 32'`，32×32 圆角矩形（`rx='9'`）填充 `#33523F`，内绘卡片米白（`#FFFDFA`）郁金香图标（两片花瓣与花茎）配虞美人红（`#D4574B`）交叉丝带。无其他 Logo：店名始终以排版字体呈现；不放置真实支付标识。
- font：安装 `@fontsource/lora` 与 `@fontsource-variable/albert-sans`，并按「技术栈」要求在 `src/fonts.ts` 中导入。Vite 会将 woff2 字体打包进 `dist/`。
- image：纯代码绘制元素包括：手写卡片与丝带折角、花瓶图形、飘落花瓣、「订单已扎带」印章、日期芯片与 favicon。不引入其他位图、插画或地图瓦片。

## 禁忌事项
- 无后端、无表单提交、无任何 API 请求：购物车、留言与订单仅保存在浏览器本地（`localStorage`）；结账页明确说明不扣款；截单倒计时使用客户端时钟并如实注明。
- 本单页内的全部链接均为页内锚点（`./index.html#shop`、`#subscriptions`、`#care`）以及页脚的 `mailto` 链接。
- 全部资源本地托管：字体通过 Fontsource 引入，图标使用 npm 包或内联 SVG，图片下载至 `public/images/`。禁止 CDN `<script>` 或 `<link>` 标签、Google Fonts 及任何统计脚本。
- 生产构建需压缩代码、不输出 source map、不将 `src/` 复制到 `dist/`，通过单条命令 `npm run build` 输出至 `dist/` 且总大小小于 10 MB。
- 禁止使用真实花店名、配送品牌或支付标识；照片中不得出现人物、人脸或手部，不得有可读标牌；所有花材、价格与评价均须虚构。
- 全站任何位置均不显示具体日历日期或年份；日期选择器仅展示星期标签（今日/明日及后续星期几），绝不显示今天的公历日期。
- 除可选页脚署名链接外，站内绝不提及 VibeFather 或其他真实品牌；全部文案采用虚构且地道的简体中文。
- 尊重 `prefers-reduced-motion`：关闭脉冲、飘落花瓣、打字效果与数字弹跳；倒计时仍继续走时（属于有效信息而非装饰）；保留色彩与边框悬停效果。
- 页面须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；规格/日期/留言控件、抽屉与结账均支持纯键盘操作与可见焦点环；抽屉打开时锁定键盘焦点。
- 文案保持具体克制：不用 lorem 占位文本，不写「用鲜花表达情感」类套话；每项价格、花材列表与营业时间都必须维护在 `src/content.ts` 中。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/florist-shop-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
