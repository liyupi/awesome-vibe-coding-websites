> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 家具商店产品目录

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为位于 [CITY] 的家具商店兼工坊 [STORE] 打造一套双页产品目录——[CRAFT_NOTE]，[DELIVERY_NOTE]。整体体验需如同实体展厅：按房间导航、材质筛选、带有绘制尺寸图与色板切换的商品详情页、购物袋抽屉、工艺说明条与门店定位。页面包括：index.html、product.html?p=<slug>（未传参数时默认展示第一款商品）。全部逻辑在浏览器端运行，不向任何服务器提交数据。

- 目标受众：28–45 岁的首次购房者及换房升级群体，他们会反复丈量走廊宽度。他们看重可信赖的精确尺寸、明确标注的材质以及没有隐藏附加条款的配送承诺。
- 核心目标：将商品加入购物袋，并引导访客前往线下展厅。十秒内访客即可看到实景搭配房间与房间导航；两分钟内打开商品详情页，对照卷尺核对尺寸图。
- 语调风格：工坊式的坦诚直白——精确到毫米、如实说明用料、带着克制的自豪感，再加一句关于拼装说明书的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev，从 'motion/react' 导入) (MIT), lucide-react (MIT), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource/zilla-slab (OFL-1.1), @fontsource-variable/archivo (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化。项目根目录保留两个真实 HTML 页面：index.html（入口 src/main-index.tsx）与 product.html（入口 src/main-product.tsx）。
  - vite.config.ts：base 设为 './'，plugins 为 [react()]，build 配置 { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), product: resolve(__dirname, 'product.html') } } }。切勿将 src/ 复制到 dist/ 中。
  - 通过 PostCSS 接入 Tailwind 3.4，content 为 ['./index.html', './product.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 的 theme.extend.colors 中以 kebab-case 键名添加「设计规范」下的全部颜色（gallerywhite、linen、card、walnut、walnut-deep、walnut-mist、ink、slategray、slate-blue、rule、good），并将 fontFamily 设为 display: ['Zilla Slab', 'Georgia', 'serif']、sans: ['Archivo Variable', 'system-ui', 'sans-serif']。将 borderRadius.DEFAULT 设为 6px，并添加 maxWidth: { container: '1240px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/zilla-slab/400.css'、'@fontsource/zilla-slab/600.css' 和 '@fontsource-variable/archivo'；两个入口文件均需导入 src/fonts.ts 和 src/index.css。
  - 文件结构：src/content.ts（所有文案、商品、尺寸、饰面、展厅、营业时间及图片路径，强类型定义），src/lib/brand.ts（storeSlug 为 [STORE] 转小写并将连续非字母数字字符替换为 '-'，emailDomain 为去掉连字符的 storeSlug 拼上 '.com'，phoneDigits 用于 tel: 链接），src/lib/storage.ts（带 try/catch 保护的安全 localStorage 读写，键名以 storeSlug + ':' 为前缀），src/lib/product.ts（读取 ?p=<slug>，返回对应商品或默认第一款商品——绝不显示 404），src/lib/filters.ts（applyFilters(products, { room, material })）。
  - 状态管理：src/store/bag.ts 为轻量级外部状态库（useSyncExternalStore），保存商品条目 { slug, finish, qty } 及抽屉开关状态，并持久化到 localStorage 键 storeSlug + ':bag'。
  - src/components/ 组件目录：Header.tsx（含 BagButton）、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx、BagDrawer.tsx（含 LineRow.tsx）；首页组件：Hero.tsx、RoomNav.tsx、FilterBar.tsx（RoomChips.tsx、MaterialChips.tsx）、ProductGrid.tsx（ProductCard.tsx）、CraftStrip.tsx、Locator.tsx（ShowroomCard.tsx）；商品页组件：ProductHero.tsx（Gallery.tsx、SwatchPicker.tsx）、DimensionsDiagram.tsx（带尺寸标注的内联 SVG）、Details.tsx（Materials.tsx、Care.tsx、Delivery.tsx）、Related.tsx。由 src/pages/Home.tsx 和 Product.tsx 进行组装。
  - DimensionsDiagram 为手写内联 SVG：按比例绘制该家具的正视图与侧视图（纯几何线条而非照片）、带箭头与毫米数值的尺寸标注线（不使用 Fraunces，采用 Archivo 等宽数字）以及小型比例尺。切换饰面色板时，立面图的木材填充色以淡入淡出过渡切换。
  - 首次构建前，使用 curl -L -o 按「素材」中列出的精确文件名将全部图片下载至 public/images/。构建过程本身绝不发起网络请求。
  - 按「素材」说明创建 public/favicon.svg。两个 HTML 文件均需设置 lang、`<meta name='theme-color' content='#FAF8F4'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。页面标题：index.html 为 `<title>[STORE] — [CITY]手工家具</title>`，product.html 为 `<title>产品目录 — [STORE]</title>`（商品页加载时会动态更新 document.title）。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、favicon.svg 以及六张图片，总大小控制在 10 MB 以内。

## 变量
- [STORE] — 商店名称（默认：「橡线工坊」）。虚构商店名称，用于字标、页面标题、页脚、邮箱（hello@ + 去掉连字符的 storeSlug + '.com'）及 localStorage 键名。切勿使用真实零售商名称。
- [CITY] — 所在城市（默认：「成都，四川」）。商店与工坊所在地，用于标题、首屏、门店定位和页脚。可使用真实城市，但展厅街道地址须为虚构。
- [CRAFT_NOTE] — 工艺说明（默认：「榫卯相扣，绝不取巧」）。一句简短词组，点明木工接合工艺或工坊理念，驱动首屏文案与工艺说明条，须保持工坊纪实质感。
- [DELIVERY_NOTE] — 配送说明（默认：「含双人入户配送」）。一句关于配送条款的简短词组，用于商品详情页与门店定位，语气坦诚大方。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/furniture-store-catalog（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与配图说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

## 设计规范
### 色彩
- 画廊白 `#FAF8F4` — 两个页面的整体背景色。
- 亚麻浅米 `#F0EBE0` — 交替区块背景（工艺条、门店定位）、筛选标签及悬停填充。
- 卡片白 `#FFFFFF` — 商品卡片、购物袋抽屉与色板面板。
- 胡桃棕 `#5B4231` — 主色：标题强调、主按钮、选中标签与焦点环。
- 深胡桃 `#402E21` — 悬停/按压态以及页脚背景。
- 胡桃雾 `#EAE1D5` — 选中标签底色、图标底槽、尺寸图木材填充基色。
- 墨炭 `#2C2925` — 标题与正文文字色、图标色。
- 岩板灰 `#6B655B` — 次要文字、图注、眉标与尺寸标注文字。
- 岩板蓝 `#4A6B7C` — 唯一的冷色调点缀：尺寸箭头与标注、色板选中外环、购物袋角标以及额外的 focus-visible 强调。
- 细线灰 `#E2DBCC` — 1px 分隔线、卡片边框、输入框边框与网格线。
- 现货绿 `#5E7D4E` — 现货勾选标志、购物袋确认提示及展厅营业中圆点。

### 字体排版
- 展示标题：H1、H2、H3、商品名称、价格、字标 — Zilla Slab，工坊风粗衬线体：Zilla Slab (OFL)，字重 400/600
- 正文与界面：正文、眉标、按钮、表单、图注、尺寸标注；尺寸与价格启用等宽数字（tabular numerals）：Archivo (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1240px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 100px、1024px 以下缩至 76%、640px 以下为 60px。字阶：H1 clamp(42px, 6.2vw, 78px) Zilla 600，行高 1.05；H2 clamp(28px, 3.8vw, 44px) Zilla 600；商品名称 Zilla 600 22px；价格 Zilla 600 24px 胡桃棕等宽数字；导语 Archivo 400 17.5px / 1.65 墨炭 88% 不透明度；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Archivo 600 12px 全大写字距 0.16em 岩板灰；图注 13px 岩板灰。按钮：高度 50px，Archivo 600 14px；主按钮胡桃棕填充配卡片白文字，次按钮 1px 墨炭边框。输入框：高度 50px，1px 细线灰边框，卡片白底色，聚焦时变为胡桃棕边框。全局焦点环：2px 胡桃棕轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 6px；仅胶囊徽章、筛选标签与购物袋角标使用 999px。
- 动效：缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现与图库淡切；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于抽屉滑出与色板切换，呈现工坊般的沉稳节奏。
- 动效：入场显现：被 <Reveal> 包裹的区块从 opacity 0、translateY(12px) 起步，进入视口 15% 时以 750ms --ease-out 落位（Motion whileInView，viewport once），同级元素错峰 70ms。
- 动效：首屏：房间实景图在 2200ms 内从 1.03 缩至 1.0；H1 上浮显现；眉标下方的尺寸线装饰一次性绘制完成。
- 动效：网格筛选：卡片使用 Motion layout popLayout（退场 200ms / 平移 380ms）；实时计数淡入淡出切换；空状态提示：「该组合下暂无家具——目录每季度更新。」
- 动效：商品卡片：悬停上移 3px，材质标签填充切换为胡桃棕。
- 动效：商品图库：点击缩略图时主图以 240ms 交叉淡入淡出切换。
- 动效：DimensionsDiagram：进入视口时通过 stroke-dashoffset 绘制立面轮廓线；尺寸箭头与数值最后淡入；切换色板时木材填充色交叉淡变（选中饰面以岩板蓝外环标出）。
- 动效：购物袋：加入商品时角标 1→1.3→1 弹跳；抽屉从右侧 420ms --ease-out 滑出；数量变化时小计在 300ms 内滚动计数；模拟结账确认时盖出一枚绘制的岩板蓝「清单已记」印章，并持久化保存。
- 动效：链接：.link-draw 在悬停与 focus-visible 时用 280ms 生长出 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce — 关闭所有缩放、描边绘制、数字滚动与位移滑行，元素保持静止，保留颜色与边框悬停变化。在 index.css 中使用 CSS @media，并在组件中结合 Motion 的 useReducedMotion。
- 图像风格：真实风格的样板间摄影，六张均为本模板统一风格制作——画廊白墙面、胡桃木与橡木家具、岩板蓝点缀、柔和自然光，家具是唯一主角。不出现人物，不出现可辨识的知名设计师经典款轮廓，无可读文字或品牌标识。每张照片均采用 object-fit cover 并应用「素材」中指定的 object-position，6px 圆角、无阴影；画廊白底上的照片加 1px 细线灰描边。图注采用 Archivo 13px 岩板灰。代码绘制元素包括：favicon、房间导航图标、尺寸立面图、色板圆点与印章。图标仅限 lucide-react，描边宽度 1.75。

## 页面与区块
### 产品目录（`index.html`）
1. **内容文件与文案规则** — 下方所有文案均按默认值编写（[STORE] = 橡线工坊，[CITY] = 成都，四川，[CRAFT_NOTE] = 榫卯相扣，绝不取巧，[DELIVERY_NOTE] = 含双人入户配送）。所有字符串与数值统一置于 src/content.ts 并从中渲染，双页共用同一份内容文件。若任意变量值发生改变，请重写首屏、全部八件家具及其尺寸/饰面、工艺说明条与展厅信息，确保契合新商店且真实可信，同时保持结构与数量不变（8 款商品、每款 3 种饰面、3 处展厅）。所有家具、尺寸与展厅均为虚构。商品清单（slug · 名称 · 房间 · 价格 · 尺寸 宽×深×高 mm · 饰面）：'harlow-sofa' 哈洛三人沙发 客厅 $2,190 2140×920×820「白橡木/亚麻、白橡木/胡桃色皮革、胡桃木/亚麻」；'mercer-dining-table' 默瑟餐桌 餐厅 $1,480 2000×950×750「白橡木、胡桃木、烟熏橡木」；'June-bed' 杜松床架 卧室 $1,690 标准双人床 1640×2100×1050「白橡木、胡桃木、白蜡木」；'atlas-desk' 阿特拉斯书桌 书房 $980 1400×700×750「白橡木、胡桃木、白橡木+黑钢」；'rook-bookshelf' 鲁克开放式书架 客厅 $760 900×340×1800「白橡木、胡桃木、白蜡木」；'fell-bench' 费尔玄关长凳 客厅 $420 1200×380×450「白橡木、胡桃木、烟熏橡木」；'wren-chair' 伦恩纺锤餐椅 餐厅 $540 520×560×820「白橡木、胡桃木、白蜡木」；'lowry-sideboard' 洛瑞餐边柜 餐厅 $1,240 1600×450×800「白橡木、胡桃木、烟熏橡木」。不同饰面附带相应差价（胡桃木 +10%、烟熏橡木 +8%、皮革 +15%——示例定价）。展厅列表：「铸铁巷展厅」「[CITY]铸铁巷 1420 号」「周一至周六 10:00–18:00」；「高地院落展厅」「高地院落 88 号」「周二至周日 11:00–17:00」；「木作工坊」「锯木街（预约制）」「周四至周五 09:00–15:00」。工艺说明条：「传统榫卯结构」「[CRAFT_NOTE]，逐件手工检验」；「严选纯实木」「来自可持续林场的白橡木、胡桃木与白蜡木（示例）」；「整装送达入户」「[DELIVERY_NOTE]，并带走全部包装废料」；「30 天无忧退换」「未磨损即可退换，不设繁琐盘问」。
   布局：无
   动效：无
2. **页头** — 左侧：字标「[STORE]」（Zilla 600 20px）下方叠加「[CITY]手工制作家具」（10px 大写岩板灰），链接至 ./index.html。右侧导航（Archivo 500 14px）：「客厅」→ #catalog、「全部目录」→ #catalog、「展厅」→ #showrooms，以及 BagButton（lucide ShoppingBag 图标 + 岩板蓝角标）。760px 以下仅保留字标与购物袋按钮。
   布局：顶部吸顶，高度 70px，画廊白 95% 背景模糊，底部细线灰边框。
3. **首屏** — 双栏布局。左栏：眉标「工坊 · 展厅 · [CITY]」；H1「为下一个十年而造。」/「*绝非拆箱即散的平板组装货。*」导语（最大宽度 480px）：「[STORE] 打造纯实木家具，[CRAFT_NOTE]。[DELIVERY_NOTE]，尺寸精准可信，下单前即可亲手触摸每一种木料饰面。」主按钮「浏览产品目录」→ #catalog，次按钮「探访线下展厅」→ #showrooms；信任背书行：「纯实木用料」；「30 天退换」；「整装入户配送」。右栏：room-living.webp（4:3 比例），配图注「哈洛三人沙发，白橡木配亚麻布面」。
   布局：画廊白背景，顶部内边距 104px；左侧占 6 列，右侧偏移 1 列占 5 列。
4. **产品目录** — 区块 id='catalog'。眉标「产品目录」，H2「八件器物，四处居室。」FilterBar 包含 RoomChips（全部 / 客厅 / 餐厅 / 卧室 / 书房）与 MaterialChips（全部 / 白橡木 / 胡桃木 / 亚麻 / 皮革）及实时筛选数量；下方为八张卡片组成的 ProductGrid（4:3 照片、房间标签、品名、材质说明、价格），点击跳转 ./product.html?p=<slug>。
   布局：画廊白背景。4×2 网格间距 20px（1000px 以下为 2 列）；滚动时筛选芯片吸顶停靠于页头下方。
5. **工艺说明条与门店定位** — 亚麻浅米背景上的 CraftStrip：四张带勾选标记的工艺卡片，内容取自上述清单。区块 id='showrooms'，眉标「线下展厅」，H2「三处可以真正坐下来试试的地方。」ShowroomCards（展厅名称、地址、营业时间，第一家展厅根据营业时间计算并展示营业中绿点）。页脚（深胡桃背景、浅骨白文字）：字标、「[CITY]手工制作家具」、「hello@ + emailDomain」；底行「© [STORE]。尺寸单位均为毫米；工坊态度纯属原创。」
   布局：工艺条四列带勾选标记；门店定位三列间距 24px；页脚三段式结构。

### 商品详情（`product.html`）
1. **商品首屏** — 读取 ?p=<slug> 参数；无查询参数时完整渲染第一款商品（harlow-sofa），并在加载时设置页面标题。双栏布局：左侧 Gallery（按所选饰面展示主图，缩略图依次为房间实景图 + detail-joinery.webp + detail-swatch.webp）；右侧：房间标签、商品名称（Zilla 26px）、价格（随饰面动态更新，等宽数字）、SwatchPicker（三种饰面配木纹/皮革色点；胡桃木 +10%、皮革 +15%——示例定价）、主按钮「加入购物袋」、现货勾选提示「现货供应 — 2–3 周交付，[DELIVERY_NOTE]」。
   布局：画廊白背景；图库占 7 列，信息面板偏移 1 列占 4 列并吸顶；900px 以下转为上下堆叠。
2. **尺寸图与详细信息** — DimensionsDiagram：1:20 比例的正视图与侧视图 SVG，带宽/深/高（W/D/H）尺寸箭头、等宽毫米数值与比例尺；下方图注「严格按比例绘制；请带上你的卷尺，我们等你核对。」Details 区块：材质说明（纯实木、饰面工艺说明）、日常养护（每年上木蜡油两次，建议使用杯垫）、配送条款（「[DELIVERY_NOTE]；带走全部包装；楼梯搬运如实沟通」）。相关推荐：「搭配推荐」——同房间的三张 ProductCard。
   布局：尺寸图占 6 列，详细信息偏移 1 列占 5 列；下方相关推荐全宽排布，顶部配细线分隔。

## 素材
- 图片：专为本模板制作的实景样板间照片（可随模板免费再分发）。使用 curl -L -o 下载至 public/images/：https://media.vibefather.ai/assets/04e26008-475c-4685-a1f4-983162a57c7e/room-living.webp → public/images/room-living.webp（首屏、哈洛沙发卡片及图库；object-position 50% 55%；alt「画廊白客厅中的亚麻沙发与橡木书架」）；https://media.vibefather.ai/assets/04e26008-475c-4685-a1f4-983162a57c7e/room-dining.webp → public/images/room-dining.webp（餐厅商品卡片及图库；alt「橡木餐桌与纺锤椅」）；https://media.vibefather.ai/assets/04e26008-475c-4685-a1f4-983162a57c7e/room-bedroom.webp → public/images/room-bedroom.webp（杜松床架卡片及图库；alt「柔和晨光中的胡桃木床架」）；https://media.vibefather.ai/assets/04e26008-475c-4685-a1f4-983162a57c7e/detail-joinery.webp → public/images/detail-joinery.webp（全部商品图库；alt「白橡木榫卯接合细节特写」）；https://media.vibefather.ai/assets/04e26008-475c-4685-a1f4-983162a57c7e/detail-swatch.webp → public/images/detail-swatch.webp（全部商品图库；alt「亚麻布上扇形排开的白橡木、胡桃木与白蜡木色板」）；https://media.vibefather.ai/assets/04e26008-475c-4685-a1f4-983162a57c7e/room-office.webp → public/images/room-office.webp（阿特拉斯书桌卡片及图库；alt「岩板蓝墙面前的白橡木书桌」）。共六个文件。书房/长凳/书架/餐边柜/餐椅卡片通过不同裁切与 object-position 复用房间照片。
- 图片：在项目根目录编写 ASSETS.md，以表格列出路径、来源 URL、作者与许可证——六张照片各占一行（来源「media.vibefather.ai，为本模板制作」，作者「VibeFather」，许可证「随模板分发」），另列出 @fontsource/zilla-slab、@fontsource-variable/archivo（OFL-1.1）与 lucide-react（ISC）。所有照片均无人物，所有家具均为原创设计，无任何可辨识的设计师经典轮廓。
- 图标：仅使用 lucide-react：ShoppingBag, Ruler, Truck, Leaf, Check, ArrowRight, MapPin, Clock。描边宽度 1.75，尺寸 16–24px，颜色继承父级。房间小图标、尺寸箭头、色板圆点、「清单已记」印章与 favicon 均为手绘 SVG。public/favicon.svg：viewBox 0 0 32 32，32x32 的 #5B4231 实心方块，内嵌卡片白（#FFFFFF）榫卯图形（两个相互咬合的凹口矩形）。不使用其他 Logo，商店名称始终以排版字标呈现。
- 字体：安装 @fontsource/zilla-slab 与 @fontsource-variable/archivo，并按「技术栈」配置在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包进 dist/。
- 图片：代码绘制元素包括尺寸立面图（1:20 正视图与侧视图、带等宽标注的尺寸箭头、比例尺）、房间图标、色板色片与 favicon。除上述六张照片外不引入其他位图、插画或地图瓦片。

## 禁忌事项
- 无后端、无表单提交、无 API 请求、无支付功能：购物袋及模拟结账仅保存在浏览器本地（localStorage）并明确告知访客；tel: 链接由纯数字电话构建。
- 所有站内链接均须指向具体文件名（./index.html、./index.html#catalog、./product.html?p=mercer-dining-table），绝不指向裸目录；不带参数打开 product.html 时必须展示第一款商品，不可报错。
- 禁止出现真实家具品牌或零售商，禁止使用可辨识的设计师名椅轮廓或标志性造型；全部家具均为原创几何设计与虚构品名，尺寸为虚构示例规格。
- 全面自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，图片下载至 public/images/。禁止任何 CDN <script> 或 <link> 标签、Google Fonts 或统计脚本。
- 生产构建须压缩混淆、无 source maps、不得将 src/ 复制进 dist/，仅用一条 npm run build 命令构建，dist/ 总体积小于 10 MB。
- 任何照片中均不得出现人物或人脸；展厅与街道名称均为虚构；不使用真实地图瓦片。
- 全站不出现任何日期或年份，绝不显示当天日期。
- 除页脚可选的署名链接外，站内任何地方均不得提及 VibeFather 或其他品牌；全部文案均为原创自然简体中文。
- 严格遵循 prefers-reduced-motion：关闭缩放、绘制、数字滚动与位移滑行，元素保持静止，仅保留颜色与边框悬停状态。
- 在 1440x900 桌面端与 390x844 移动端均须零控制台报错；筛选标签、色板与购物袋须支持纯键盘操作并具备清晰的焦点环。
- 文案保持工坊直白风格：禁用 lorem 占位符与「传世典藏」类空泛修辞；所有尺寸、饰面与营业时间均集中存放于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/furniture-store-catalog · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
