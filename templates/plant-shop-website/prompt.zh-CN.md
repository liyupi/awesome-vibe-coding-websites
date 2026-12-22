> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 植物店网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为位于 [CITY] 的植物店 [BRAND] 打造一个温暖的单页线上植物铺，货架上陈列六款室内盆栽。包含沐浴在阳光下的植物摄影、支持按光照/养护难度/宠物友好筛选的植物网格、交互式「找到你的植物」小测试，以及通过查询参数路由的商品详情页（附养护卡片、花盆搭配和本地心愿单）。页面底部以一段安静的 [DELIVERY_RADIUS] 内手工配送说明收尾。

- 目标受众：[CITY] 的公寓种植者和新手养植人——尤其是养猫养狗、需要确认哪些植物可以安全带回家的宠主。
- 核心目标：帮访客匹配到既适合自家窗台又对宠物友好的植物，再引导他们进入商品页并加入本地心愿单。
- 语气风格：像友好的社区植物行家：温暖、具体，带着一点绿手指的幽默感。绝不卖弄植物拉丁学名，也绝不说教。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react + react-dom 18 (MIT)、motion (motion.dev) 11 (MIT)、lucide-react (ISC)、@fontsource/baloo-2、@fontsource/nunito (OFL)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 使用 npm create vite@latest 搭配 react-ts 模板初始化项目。项目根目录放两个 HTML 页面：index.html（入口 src/main.tsx）和 plant.html（入口 src/plant.tsx）。
  - vite.config.ts：设置 base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions.input { main: 'index.html', plant: 'plant.html' } }。切勿将 src/ 复制到 dist/ 中。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './plant.html', './src/**/*.{ts,tsx}']。在 theme.extend.colors 中映射 cream、white、leaf、leafDeep、clay、claySoft、bark、ink、rule。
  - src/fonts.ts 导入 @fontsource/baloo-2/600.css、700.css 以及 @fontsource/nunito/400.css、600.css、700.css，并在两个入口文件中引入 fonts.ts。
  - src/index.css 中的全局 CSS：body 背景为 cream；文本选中为 cream 底上的 leaf 色；focus-visible 轮廓为 2px clay；所有圆角按设计规范设置。
  - src/content.ts 存放全部文案与数据：plants 数组（包含 slug、name、可选通用俗名而非拉丁名、light 取值 bright/medium/low、care 取值 easy/moderate、petSafe 布尔值、price、image、alt、养护卡条目、花盆搭配、测验推荐语 whyLine）、quizSteps、careGuides、deliveryNote、address、hours。变量变更时重写此文件即可。
  - src/lib/brand.ts：由 [BRAND] 生成 brandSlug；localStorage 键名为 `${brandSlug}:wishlist`，存储植物 slug 数组。
  - src/plant.tsx 读取 new URLSearchParams(location.search).get('id')；若 id 未知或缺失，默认渲染第一株植物（monstera）——绝不展示空白页或 404 状态。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView，淡入 + 上浮 16px，450ms，70ms 交错）、PlantCard.tsx、FilterBar.tsx、Quiz.tsx、CareGuides.tsx、DeliveryNote.tsx、Footer.tsx；plant.html 使用 CareCard.tsx、PotPairing.tsx、WishlistButton.tsx。
  - public/favicon.svg：64px 纯代码绘制的单个赤陶花盆与两片叶绿色叶片图标。构建前先将「素材」中的六张照片下载到 public/images/，并在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、plant.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 和六张 webp 图片。总大小控制在 20 MB 以内。

## 变量
- [BRAND] — 店铺名称（默认：「蕨影小铺」）。虚构的植物店名称。用于字标、页面标题、brandSlug（localStorage 键名）及所有提及处。切勿使用真实园艺连锁或配送品牌。
- [CITY] — 所在城市（默认：「杭州·西湖区」）。店铺所在地，出现在首屏眉标、配送说明和页脚地址中。可以使用真实城市。
- [DELIVERY_RADIUS] — 配送范围（默认：「15 公里」）。店铺手工配送的距离，用于首屏副文案和底部配送说明。
- [SIGNER] — 店主署名（默认：「林青禾」）。在配送说明落款的虚构店主——「主理人兼首席浇水官」。无需照片也能增添人情味。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/plant-shop-website（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中保存在同一个内容文件中（例如 `src/content.ts`），按区块组织键名，便于日后不改动组件即可替换内容。

## 设计规范
### 色彩
- 奶油底 Cream `#FBF4E4` — 全站页面背景——如阳光晒透的温暖奶油色。
- 纯白 White `#FFFFFF` — 卡片、测试面板、养护卡片——在奶油底上显得洁净而温和。
- 叶片绿 Leaf `#2F5D3E` — 主绿色：标题、按钮、链接、心愿单实心爱心。
- 深叶绿 Leaf Deep `#234931` — 绿色悬停与按压态。
- 赤陶色 Clay `#C4704B` — 赤陶点缀色：价格、宠物友好爪印徽章、测试进度条、焦点环、标签芯片。
- 浅陶色 Clay Soft `#F2E0D2` — 标签与徽章填充、配送说明色带、筛选选中底色。
- 树皮棕 Bark `#6D5F4E` — 辅助文字：眉标、图注、养护指南正文。
- 墨炭色 Ink `#2C2A24` — 浅色背景上的主文字。
- 细线灰 Rule `#E8DEC9` — 1px 细线：卡片边框、页脚分隔线、筛选底线。

### 排版
- 展示字体 — 字标、H1、H2、植物名称、测试问题。Baloo 2 圆润敦实，句首大写，行高 1.15：Baloo 2 (OFL)，字重 600/700
- 正文字体 — 正文、养护说明、按钮（标签用 600）、图注：Nunito (OFL)，字重 400/600/700

### 布局与动效
- 间距：友好且通透：桌面端区块垂直节奏 104px（移动端 64px），容器宽 1200px，左右内边距 28px。网格间距 24px；商品页采用 6/6 分栏，栏间距 48px。
- 圆角：如小店般圆润：卡片与测试面板 20px，芯片、按钮与徽章 999px，图片 16px。
- 动效：柔和不急促：入场动画为淡入并上浮 16px，时长 450ms，交错 70ms；移动端缩短至 350ms。
- 动效：筛选时通过 Motion layout 动画在 320ms 内重排网格，让植物卡片平滑滑移而非突兀跳变。
- 动效：测试步骤以 12px 轻滑交叉淡入淡出（320ms）；结果卡片以柔和弹簧上浮 16px（stiffness 200，damping 22）。
- 动效：收藏时心愿单爱心弹跳一次（缩放 1 → 1.2 → 1，300ms）；切换花盆搭配时价格以同等弹簧轻弹。
- 动效：遵循 prefers-reduced-motion：所有动画转为即时状态切换。
- 图像风格：同一场晴日拍摄：每张照片都是素烧赤陶盆（或浅木盆）中的鲜活绿植，置于柔和明亮的窗光下，搭配奶油白墙、轻柔叶影与浅色木地板或木架。50mm 平视视角，温暖通透。无人像、无可读植物标牌、无商标。

## 页面与区块
### [BRAND] — 植物目录、选植测试、养护与配送（`index.html`）
1. **顶部导航** — Cream 背景吸顶导航，滚动超过 12px 后显示 1px Rule 底线。左侧：[BRAND] 字标（Baloo 2 700 22px，Leaf 色），名称前带一个 20px 纯代码绘制的赤陶小花盆 SVG 图标。中间导航（桌面端）：选植物、测一测、养护经——Nunito 600 14px，Bark 色悬停 150ms 变为 Leaf 色，平滑滚动到对应锚点。右侧：「我的植物清单」文字链接，附 Heart 图标与来自 localStorage 的实时计数。移动端：字标加双横线汉堡菜单按钮（两条 2px Leaf 细线），点击展开全屏 Cream 遮罩层，锚点链接使用 Baloo 2 26px。
   布局：单行布局，1200px 容器，上下内边距 16px。
   动效：底线随滚动淡入；移动菜单遮罩在 220ms 内淡入并上浮 12px；心愿单计数变动时轻弹。
2. **首屏主视觉** — 分栏首屏：右侧 7 栏放置 hero-monstera.webp 并向右延伸至视口右边缘（左侧两角 24px 圆角），画面为晨间窗光映照的龟背竹。左侧 5 栏文案垂直居中：眉标「[BRAND] — [CITY] 植物小铺」（Nunito 700 12px 大写 0.22em 字距 Clay 色）。H1（Baloo 2 700 clamp(40px, 5.5vw, 64px)，Ink 色）：「喜欢你家窗台的植物。」副文案（Nunito 400 17px Bark 色，最大宽 44ch）：「六款好养的室内盆栽，按你家的采光、作息和毛孩子习惯挑好。店铺周边 [DELIVERY_RADIUS] 内手工送到家。」纵向堆叠两个按钮：「逛逛植物」（Leaf 填充、Cream 文字、999px 圆角）与「1 分钟测出我的植物」（描边幽灵按钮、1.5px Leaf 边框）。下方一行安静的信任提示（Bark 13px，配 PawPrint 图标）：「每款植物详情页都会明示是否对宠物安全。」
   布局：5/7 分栏；桌面端图片向右出血。移动端图片置顶（4:3 比例），下方文案带 24px 内边距。
   动效：文案按 450ms 依次交错入场（间隔 70ms）；照片加载时仅执行一次从 1.03 缩放到 1.0 的 700ms 过渡。
3. **找植物小测试** — 白色圆角面板（24px 圆角，id='find'），上方眉标「帮我挑一盆」与 H2「一分钟，找到对的那一盆。」左侧说明（Bark 色）：「三个问题——照着你家窗台实话答，不用给自己立目标。」三步逐一呈现。第一步「家里的光线怎么样？」——三张带 lucide 图标的选项卡：Sun「充足——紧挨明亮窗边」、CloudSun「中等——室内明亮但离窗稍远」、Moon「偏弱——朝北房间或散射阴凉处」。第二步「家里有毛孩子一起住吗？」——PawPrint「有——它们爱啃叶子」、「没有——家里只有我盯叶子」。第三步「你的浇水记性怎么样？」——Droplets「每周按时浇水」、BellOff「顺其自然……想起来再说」。确定性评分逻辑：从六款植物出发，若 pets=yes 先筛掉非宠物友好（petSafe 为 false）的品种，再剔除不匹配光照条件的，再剔除不匹配照顾频率的（孔雀竹芋与琴叶榕需要「weekly」）；余下结果按价格升序排列取第一名，同价按 slug 字母序决胜。结果卡片包含：4:3 植物照片、「为你挑中：[name]」（Baloo 2 24px）、来自 content.ts 的推荐语（例如：「皮实、对猫狗友好，中等光线也长得好——袖珍椰子经历过比我们更糟的日子。」）、Clay 色价格，以及两个操作：「查看 [name]」（跳转 ./plant.html?id=parlor-palm）和「重新测试」。
   布局：面板内 5/7 分栏，32px 内边距，选项卡为 3 列网格、16px 圆角。
   动效：步骤间以 12px 轻滑交叉淡入淡出（320ms）；三段式 Clay 进度条逐步填满；结果卡片以柔和弹簧上浮 16px。
4. **植物网格** — id='plants'。眉标「本周在售」与 H2「六款植物，不用瞎猜。」下方为筛选栏，包含三组 999px 圆角芯片（Clay Soft 填充、Bark 文字；激活态为 Leaf 填充、Cream 文字）：光照（全部、明亮、中等、弱光）、养护（全部、容易、适中），以及一个带 PawPrint 图标的「仅看宠物友好」开关芯片。六款植物精确数据：龟背竹（Monstera）——明亮、容易、非宠物友好、¥298（或默认示例价 $42）；琴叶榕（Fiddle-Leaf Fig）——明亮、适中、非宠物友好、$56；虎皮兰（Snake Plant）——弱光、容易、非宠物友好、$34；圆叶竹芋（Calathea Orbifolia）——中等、适中、宠物友好、$38；袖珍椰子（Parlor Palm）——中等、容易、宠物友好、$28；西瓜皮椒草（Watermelon Peperomia）——明亮、容易、宠物友好、$24。每张卡片包含：4:3 照片（16px 圆角）、植物名（Baloo 2 18px）、光照与养护标签芯片（12px）、宠物友好时展示赤陶色 PawPrint 徽章、价格（Nunito 700 Clay 色），以及指向 ./plant.html?id=…（对应各植物 slug）的「查看详情」链接。筛选时隐藏不匹配卡片，显示「显示 2 / 6 款植物」，任意筛选激活后出现「清除筛选」按钮。网格下方一行轻柔提示（Bark 14px）：「本周花台还有吊兰和绿萝，仅限到店选购。」
   布局：3 列网格（平板 2 列、手机 1 列），24px 间距，White 卡片（20px 圆角、18px 内边距、1px Rule 边框）。
   动效：筛选变化时植物通过 Motion layout 动画在 320ms 内平滑移位；卡片随滚动以 450ms、70ms 交错入场。
5. **养护指南** — Cream 底上并排三张养护卡片，每张在 Clay Soft 圆形底内嵌一枚 Leaf 色 lucide 图标：Sprout —「冬天少浇水」—「生长变慢，喝水也慢。每次浇水前先摸摸表层 2 厘米干没干。」；Droplets —「盘根时再换盆」—「春天如果看见根系从排水孔探头，换大一号盆就行——别跨级猛换。」；Wind —「每月擦擦叶面」—「一块微湿的软布擦掉灰尘，抵得上半瓶花肥。」标题用 Baloo 2 17px，正文用 Nunito 14px Bark 色，整行下方配一行说明：「来自我们花台的日常经验，并非植物学铁律。」
   布局：3 列网格，24px 间距，White 卡片（20px 圆角、24px 内边距）；移动端堆叠。
   动效：卡片随滚动以 450ms、70ms 交错入场。
6. **配送说明** — Clay Soft 填充的全宽圆角色带（24px 圆角），配 Leaf 色 Bike 图标。一行正文（Nunito 15px Ink 色，最大宽 62ch）：「每周二至周六，我们在店铺周边 [DELIVERY_RADIUS] 内亲手配送，满 $60 免运费——每盆植物都系好副驾安全带出发，并随盆附带专属养护卡。」落款（Baloo 2 16px Leaf 色）：「—— [SIGNER]，[BRAND]」。下方一行诚实小字（Bark 12px）：「本页为模板演示——不产生实际下单或配送。」
   布局：居中单栏，最大宽度 720px，内边距 40px。
   动效：随滚动淡入一次，时长 450ms。
7. **页脚** — 1px Rule 顶线，下方 Cream 底三栏布局：带花盆小图标的字标；含 MapPin 图标的「[CITY] 苔径 18 号」、含 Clock 图标的「周二至周六 9:00–18:00，周日 10:00–16:00」、含 Phone 图标的「(912) 555-0164」；缩小重复的导航锚点。底部一行小字（Bark 12px）：「本页所有植物、价格与承诺均为虚构示例。」并附可选的 [CREDIT] 链接。
   布局：三栏排布，移动端以 32px 间距纵向堆叠。
   动效：无——页脚保持静止。

### [BRAND] — 植物详情、养护卡与花盆搭配（`plant.html`）
1. **商品详情** — 读取 ?id= 参数；若 id 未知或缺失则渲染龟背竹（monstera）。6/6 分栏：左侧为 4:3 植物照片（24px 圆角、White 底、1px Rule 边框），下方一行图注（Bark 13px）：「拍自店内花台——你带回家的那一盆会有自己的脾气。」右侧栏：上方 Clay 色大写光照与养护眉标、植物名（Baloo 2 700 36px Ink 色）、价格（Nunito 700 20px Clay 色），紧接养护卡片——White 底 20px 圆角面板，内含三行来自 content.ts 的 Leaf 色 lucide 图标、标签与说明：Sun「光照 — 明亮散射光，靠近东窗最佳」、Droplets「浇水 — 每 7–10 天一次，表土干透再浇」、Droplet「湿度 — 普通家居湿度即可」。宠物安全状态以徽章展示：为 true 时显示赤陶色 PawPrint「宠物友好——啃两口也没关系（当然不推荐）」；为 false 时显示 Bark 色「请远离爱啃叶的宠物——非宠物友好」。下方「配一只合适的花盆」——两款可选花盆行（选中时带 Leaf 边框）：「6 寸素烧赤陶盆 — +$14」、「6 寸雾面鼠尾草釉盆 — +$18」；底部按钮实时显示合计金额：「加入我的植物清单 — $56」。点击后将 slug 写入 `${brandSlug}:wishlist`，并弹出带 Check 图标的行内提示：「已保存在当前设备——仅作演示清单，不会实际下单。」
   布局：6/6 分栏，栏间距 48px；移动端堆叠且照片居上。
   动效：切换花盆时价格以柔和弹簧轻弹（stiffness 200，damping 22）；顶部导航爱心弹跳；保存提示在 240ms 内上滑 12px 显现。
2. **相关植物** — 眉标「这些也很适合多数家庭」，展示三款相关植物（按当前植物之后的三个 slug 循环顺延）的紧凑卡片：4:3 照片、名称、价格、指向 ./plant.html?id=… 的「查看详情」链接。
   布局：3 列网格，24px 间距，卡片样式与主网格一致。
   动效：随滚动以 450ms、70ms 交错入场。

## 素材
- image：专为本模板制作的六张晴日植物摄影，可随模板一同分发。构建前请用 curl -L -o 逐一下载到 public/images/：https://media.vibefather.ai/assets/dac013c1-6154-4a3c-908e-5bc13ae3c0df/hero-monstera.webp -> public/images/hero-monstera.webp（首屏及龟背竹卡片/详情图；alt「明亮窗边赤陶盆中的大株龟背竹，奶油墙面上映着柔和叶影」）；https://media.vibefather.ai/assets/dac013c1-6154-4a3c-908e-5bc13ae3c0df/plant-fig.webp -> public/images/plant-fig.webp（琴叶榕；alt「高挑的琴叶榕伫立在明亮的室内角落」）；https://media.vibefather.ai/assets/dac013c1-6154-4a3c-908e-5bc13ae3c0df/plant-snake.webp -> public/images/plant-snake.webp（虎皮兰；alt「一缕窗光下木凳上赤陶盆里的虎皮兰」）；https://media.vibefather.ai/assets/dac013c1-6154-4a3c-908e-5bc13ae3c0df/plant-calathea.webp -> public/images/plant-calathea.webp（圆叶竹芋；alt「斑驳窗光下的圆叶条纹竹芋」）；https://media.vibefather.ai/assets/dac013c1-6154-4a3c-908e-5bc13ae3c0df/plant-palm.webp -> public/images/plant-palm.webp（袖珍椰子；alt「木架上枝叶轻盈的袖珍椰子」）；https://media.vibefather.ai/assets/dac013c1-6154-4a3c-908e-5bc13ae3c0df/plant-peperomia.webp -> public/images/plant-peperomia.webp（西瓜皮椒草；alt「窗台上陶盆里的小巧西瓜皮椒草」）。在 ASSETS.md 中为每张图标注署名：「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.」
- icon：仅使用 lucide-react：Sun、CloudSun、Moon、PawPrint、Droplets、Droplet、BellOff、Sprout、Wind、Bike、Heart、Check、MapPin、Clock、Phone、ArrowRight。线宽 2，尺寸 16-24px，颜色继承。字标前的花盆图标与 favicon 均为纯代码绘制 SVG。不得引入其他图标库。
- font：@fontsource/baloo-2（600、700）与 @fontsource/nunito（400、600、700），在 src/fonts.ts 中导入，使 Vite 将 woff2 字体打包进 dist/。切勿从 CDN 加载字体。

## 禁忌事项
- 无后端、无 API、无表单提交、无实际下单：购买与心愿单操作仅保存至 localStorage，并通过文案说明这是演示清单。
- 不使用真实植物店、配送品牌或植物营养液品牌；店铺名、植物名与价格均为虚构。
- 养护建议仅作通用示例指引——不做植物学保证、不诊断病虫害、不宣称农药或肥料功效。
- 照片仅展示盆栽与店铺细节——不出现人物、可读植物标牌或商标。
- 不使用具体日历日期和实时时钟：配送日固定为周二至周六模式，营业时间为固定示例字符串；站点绝不显示当天日期。
- 未携带查询参数访问 plant.html 时默认展示第一款植物，绝不出现空白或未找到状态。
- 全部资源自托管：字体通过 Fontsource，图标通过 lucide-react，图片下载至 public/images/——无 CDN 标签、无统计脚本。
- 静态构建：代码压缩、无 source map、dist/ 中不得包含 src/，一条命令 npm run build 完成多页构建，dist/ 内含真实 plant.html 且总大小低于 20 MB。
- 所有站内链接均指向明确文件（./index.html#plants、./plant.html?id=…），绝不指向裸目录。
- 尊重 prefers-reduced-motion：测试切换、弹簧效果和布局动画均转为即时变化。
- 在 1440×900 与 390×844 下零控制台报错运行；筛选器、测试、花盆搭配和心愿单均支持纯键盘操作并具备清晰的赤陶色焦点环。
- 除包含 [BRAND] 的简洁标题外不做额外 SEO 堆砌；站内绝不提及 VibeFather 或任何真实品牌；全部文案集中存于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/plant-shop-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
