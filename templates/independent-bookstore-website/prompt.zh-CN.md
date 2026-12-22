> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 独立书店网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
为 [CITY] 专注 [GENRE] 的独立书店 [SHOP] 构建单页网站。整站要散发纸墨书香：带虚构书名的店员推荐、以星期命名的常驻活动、读书会、三张店景实拍、一位 AI 生成的虚构书店人肖像、含实时「营业中」状态的营业时间，以及客户端确认的到店取书预订表单。单页 index.html 包含 #picks、#events、#club、#shop、#order 区块。所有交互均在浏览器本地完成，不向外部提交任何信息。

- 受众：宁愿翻逛书架也不愿刷信息流的邻里读者与选礼人（25–75 岁，一旦赢得信任便长期回头）。他们想了解今晚活动、本月读书会选书，以及无需注册账号就能委托找书的方式。
- 目标：填满取书预订清单与活动席位。十秒内让访客感受到书架氛围并看到订书入口；两分钟内读完一条店员推荐与一场活动。
- 语调：书店掌柜的闲谈口吻：温暖、有主见，一辈子只舍得用一次感叹号。虚构书目配上诚实的一句话书评，对电子书阅读器恰如其分地开一次冷玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/bitter (OFL-1.1)、@fontsource-variable/nunito-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 npm create vite@latest 的 react-ts 模板初始化。项目根目录仅一个 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：设置 base 为 './'，plugins 为 [react()]，build 为 { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。不要将 src/ 复制到 dist/。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」的所有色彩按 kebab-case 键名加入 theme.extend.colors（papercream、kraft、card、inkbrown、mocha、mustard、mustard-deep、forestrule、rule），字体族 display 为 ['Bitter', 'Georgia', 'serif']、sans 为 ['Nunito Sans Variable', 'system-ui', 'sans-serif']。设置 borderRadius DEFAULT 为 8px，并添加 maxWidth { container: '1120px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/bitter/500.css'、'@fontsource/bitter/700.css'、'@fontsource/bitter/500-italic.css' 与 '@fontsource-variable/nunito-sans'；在入口文件中导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（以类型化对象保存全部文案、推荐书单、活动、读书会、营业时间与图片路径）、src/lib/brand.ts（shopSlug 为 [SHOP] 转小写并将连续非字母数字替换为 '-'，emailDomain 为去掉连字符的 shopSlug + '.com'）、src/lib/storage.ts（带 try/catch 保护的 localStorage 读写，键名以 shopSlug + ':' 为前缀）、src/lib/useOpenNow.ts（依据营业时间表与客户端时钟计算当前是否营业）。
  - 状态管理：src/store/order.ts 为轻量外部存储（useSyncExternalStore），保存 { title, author, day, name, phone, sent } 并持久化至 localStorage 的 shopSlug + ':order'。
  - src/components/ 组件：Header.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx、TicketStub.tsx（代码绘制的活动票根齿孔边）；Hero.tsx、Picks.tsx（带上一页/下一页按钮的横向 scroll-snap 轮播与 PickCard.tsx）、Events.tsx（EventCard.tsx）、BookClub.tsx、ShopStrip.tsx（ShopPhoto.tsx）、BooksellerNote.tsx、OrderForm.tsx（DayChips.tsx、Confirmed.tsx）、HoursBlock.tsx（OpenNowPill.tsx）。由 src/pages/Home.tsx 组合渲染。
  - 首次构建前，使用 curl -L -o 按精确文件名将「素材」中的全部图片下载至 public/images/，构建过程不发任何网络请求。
  - 按「素材」制作 public/favicon.svg。index.html 设置 lang en、<meta name='theme-color' content='#F8F3E6'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>、<title>[SHOP] — [CITY] 的一家独立书店</title>。
  - 按「素材」在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张图片，总大小小于 10 MB。

## 变量
- [SHOP] — 书店名称（默认值：「折角书屋」）。虚构的书店名，用于字标、标题、页脚、邮箱（hello@ + 去连字符的 shopSlug + '.com'）及 localStorage 键名。绝不使用真实书店。
- [CITY] — 所在城市（默认值：「缅因州波特兰」）。书店所在城市，出现在标题、首屏、营业时间与页脚中。可用真实城市，但街道地址须虚构。
- [GENRE] — 主营特色（默认值：「小说、诗歌与稀奇古怪的地图」）。书店藏书最丰的品类，决定首屏文案、推荐书单风味与读书会调性。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/independent-bookstore-website（默认值：yes；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与视觉内容；布局、配色、字体与动效保持原样。
请将全部文案、图片路径与链接统一存放在单个内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 奶油纸 `#F8F3E6` — 全站页面背景。
- 牛皮纸 `#EFE7D2` — 交替区块背景（活动、读书会）、标签芯片与悬停填充。
- 书签白 `#FFFEF8` — 推荐卡片、活动票根、订书面板与确认卡。
- 深墨褐 `#3A2E22` — 标题、正文与图标颜色。
- 摩卡棕 `#7C6A55` — 次要文本、图注、眉标与打烊状态。
- 芥末黄 `#D9A420` — 唯一强调色：主按钮、活动日期块、读书会丝带、聚焦环与价格圆点。
- 深芥末 `#B8871A` — 悬停与按压态。
- 森林绿 `#5F7155` — 沉静的辅助色：营业中圆点、读书会藤纹与店员推荐丝带。
- 细线米 `#E1D8C2` — 1px 细线、卡片边框、输入框边框与票根齿孔线。

### 字体排版
- 展示：H1、H2、书名、活动名与字标——温润有纸感的粗衬线 Bitter：Bitter (OFL)，字重 500/700
- 正文与界面：正文、眉标、按钮、表单、图注；营业时间使用等宽数字：Nunito Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 clamp(42px, 6.2vw, 76px) Bitter 700、行高 1.05；H2 clamp(28px, 3.8vw, 44px) Bitter 700；书名 19px Bitter 700；导语 Nunito 400 17.5px / 1.65 90% 深墨褐；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Nunito 700 12px 大写字距 0.16em 摩卡棕；图注 13px 摩卡棕。按钮高 50px，Nunito 700 14px；主按钮芥末黄底配书签白字，次按钮 1px 深墨褐描边。输入框高 50px，1px 细线米边框、书签白底，聚焦为芥末黄边框。全局聚焦环：2px 芥末黄外框配 3px 偏移。
- 圆角：卡片、按钮、输入框与照片 8px；仅胶囊、营业圆点与推荐丝带使用 999px。
- 动效：缓动曲线：入场与轮播使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单状态切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。如翻纸般不疾不徐。
- 动效：Reveal：<Reveal> 包裹的区块初始 opacity 0、translateY(12px)，进入视口 15% 时以 750ms --ease-out 落位（Motion whileInView，viewport once）；同级元素错峰 75ms。
- 动效：首屏书架图在 2200ms 内从 1.04 轻缓缩放至 1.0；H1 上浮入场；一枚代码绘制的小书签在眉标旁滑入一次。
- 动效：推荐书单轮播采用横向 scroll-snap 配左右翻页箭头；卡片悬停上浮 3px 且封面微倾 2deg，店员姓名丝带淡入。
- 动效：活动票根进入视口时齿孔虚线绘出；悬停上浮 3px 且芥末黄日期方块提亮。
- 动效：读书会丝带尾端绘制一次；加入说明交叉淡变。
- 动效：订书表单中日期芯片选中后 150ms 填充芥末黄；校验不通过时轻晃 4px 并显示温和的行内提示；提交后在 320ms --ease-io 内切换为 Confirmed——代码绘制的书签印章滑入，显示「已记入清单！」「[NAME]，等《[TITLE]》一到柜台我们就发邮件通知你。」及可带入原信息的「修改订单」按钮，并持久化于 localStorage。
- 动效：链接类 .link-draw 在悬停与 focus-visible 时于 280ms 内绘出 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce 下关闭轮播吸附动画（仍可自由滚动）、倾斜、线条绘制与错峰入场，所有元素保持静止，仅保留颜色与边框悬停变化。在 index.css 中结合 CSS @media 并在组件中使用 Motion 的 useReducedMotion。
- 图像与视觉：六张风格统一的温暖实景摄影，专为本模板制作：琥珀店灯、木质书架、纸张质感（店内小猫可选）。图书封面仅呈现无字抽象艺术——生成的无字书脊与肌理封面绝不出现可读书名；店招同样不含可读文字。书店人肖像为 AI 生成的虚构人物（系围裙、正在理书、面带暖笑）作为示例店员照。绝不出现顾客面孔、可读标牌或商标。所有图片均采用 object-fit cover 并使用「素材」指定的 object-position，8px 圆角无阴影。图注为 Nunito 13px 摩卡棕。favicon、书签图形、票根齿孔、丝带与印章全部由代码绘制。图标仅用 lucide-react，描边宽度 1.75。

## 页面与区块
### 书店首页（`index.html`）
1. **内容文件与文案规范** — 以下文案按默认值编写（[SHOP] = 折角书屋，[CITY] = 缅因州波特兰，[GENRE] = 小说、诗歌与稀奇古怪的地图）。将所有字符串与列表集中于 src/content.ts 渲染。若变量变更，请同步重写首屏、全部六本推荐书（虚构书名/作者/一句话书评）、四场活动、读书会文案、店景图注与订书文案，使之贴合新书店并保持结构与数量不变。所有图书、作者与活动均为虚构，封面保持抽象无字。营业时间：周一至周五 10:00–19:00，周六 10:00–20:00，周日 11:00–16:00。基础信息：虚构地址「[CITY] 码头街 142 号」；电话 (207) 555-0178；预订图书于下个营业日备妥；读书会定于每月最后一个周四（以星期命名，绝不写具体日历日期）。六本推荐（书名 · 作者 · 书评 · 封面）：《灯塔守望人的账簿》艾达·贝尔韦瑟（虚构）「一场安静的风暴；这本账簿做到了灯塔做不到的事」picks-1.webp；《折叠地图的九种方法》托马斯·雷耶斯（虚构）「一本讲制图学的书居然如此好笑，简直犯规」picks-2.webp；《水下果园》格温·哈（虚构）「跨越代际、潮润难忘」picks-3.webp；《立交桥的小神明》阿尔菲·奥塞（虚构）「早高峰神话学，坐公交时读效果最佳」picks-4.webp；《启程野外指南》玛格丽特·韦尔（虚构）「会先检票、但还是让你上车的诗集」picks-5.webp；《星期二侦探社》J. W. 斯特朗（虚构）「暖融融的推理小说，破案关键是一块司康」picks-6.webp。四场活动：「周四 · 朗读会：艾达·贝尔韦瑟」「直接选读《账簿》手稿，晚 7 点开场，早点来占座」；「周六 · 故事时间（3–8 岁）」「恶龙、小点心与温和的小混乱，上午 10:30」；「每月末周四 · 读书会」「本月选书见下方；新面孔优先坐最好那把椅子」；「周六深夜 · 诗歌与黑胶之夜」「带一张唱片，带一首诗，晚 8 点」。读书会本月选书：《水下果园》——「十四章，一口屏住的长气；我们来聊聊结局、那片水域，以及格温·哈究竟算不算仁慈。」
   布局：无
   动效：无
2. **页眉** — 左侧：字标「[SHOP]」（Bitter 700 19px），下方「独立书店 · [CITY]」（10px 大写摩卡棕），链接 ./index.html。右侧导航（Nunito 600 14px）：「店员推荐」→ #picks、「书店活动」→ #events、「读书会」→ #club、「逛逛小店」→ #shop；配紧凑芥末黄按钮「预订图书」→ #order。800px 以下保留字标与订书按钮。
   布局：顶部吸顶，高 72px，95% 奶油纸背景模糊，底部细线米边框。
3. **首屏** — 双栏布局。左侧：眉标「小说 · 诗歌 · [CITY]」；H1「这些书架」/「*记得你。*」导语（最大宽度 500px）：「[SHOP] 满架都是 [GENRE]——由真正读过的人亲口推荐，你客气问一句，我们还会用牛皮纸仔细包好。」主按钮「预订到店取书」→ #order，次按钮「本周书店活动」→ #events；信任短行：「下个营业日备妥」「免费牛皮纸包装」「店猫很亲人（示例）」。右侧：shop-stacks.webp (4:3)，图注「补货中的小说墙」。
   布局：奶油纸背景，顶部内边距 104px；左占 6 列，右占 5 列偏移 1 列。
4. **店员推荐** — 区块 id='picks'。眉标「店员推荐」与 H2「六本总被我们重新摆上台的书。」横向 scroll-snap PickCards 轮播：封面（3:4，抽象艺术无可读书名）、书名、虚构作者、斜体 Bitter 一句话书评，以及森林绿店员姓名丝带（「艾达推荐」风格，店员名：艾达、山姆、普里娅、欧文、罗莎、阿俊）。说明：「全部书名均为本模板虚构——带你的书单来，我们很乐意礼貌地跟你争论一番。」
   布局：奶油纸背景。轮播卡片宽 260px、间距 16px、scroll-snap；右上角设翻页箭头；640px 以下原生手势滑动。
5. **书店活动** — 区块 id='events'。眉标「常驻日程」与 H2「四个周而复始的夜晚。」将 EventCards 做成票根造型（带星期首字的芥末黄日期方块、齿孔裁切边、活动名与简介），呈现上述四场活动。说明：「按周或按月循环举行——在柜台留下邮箱即可收到通知；它像书中好章节一样，珍贵而不频繁。」
   布局：牛皮纸背景。2×2 票根网格、间距 20px；票根为书签白卡片配右侧代码绘制齿孔边，悬停上浮 3px。
6. **读书会** — 区块 id='club'。眉标「读书会 · 每月最后一个周四」与顶部带丝带的卡片：复用 picks-3.webp 作为本月选书封面，展示书名、作者与读书会导语；附注「新朋友直接来就行，除了读完书没有任何作业；那把好椅子真的坐着很舒服。」
   布局：奶油纸背景；宽幅书签白卡片，左侧 3:4 封面（宽 200px），右侧文字；左上角代码绘制森林绿丝带。
7. **书店角落** — 区块 id='shop'。眉标「小店一隅」与 H2「三个角落。」ShopStrip 三张实拍与图注：shop-counter.webp「柜台——所有好书推荐发生的地方」；shop-nook.webp「阅读角——一把扶手椅，和很有主见的书单」；shop-window.webp「临街橱窗——新书永远面向街道」。其旁放置 BooksellerNote：3:4 肖像 bookseller-pru.webp 配说明「普鲁，看店掌柜（虚构书店人）」及一段话：「向普鲁打听 [GENRE]，她会径直带你走到书架前；若是问她『有没有像某本书那样感觉的书』，她会眯起眼睛想两秒，然后准确找出来。」
   布局：牛皮纸背景。三张 4:3 照片三列排列、间距 16px；桌面端右侧 4 列并排掌柜手记（肖像 + 文字），900px 以下堆叠。
8. **订书表单与页脚** — 区块 id='order'。眉标「到店取书预订」与 H2「告诉我们书名，剩下的交给我们去找。」书签白卡片上的 OrderForm：书名输入框（占位提示「书名——新书旧书都行，我们尽量帮你找」）、作者输入框（选填）、DayChips（接下来三个营业日，以星期命名）、姓名与电话；主按钮「加入取书清单」附说明「仅保存在当前浏览器——真实网站会发邮件给书店，此处不会发送任何数据。」Confirmed 确认态：书签印章、「已记入清单！」、「[NAME]，等《[TITLE]》一到柜台我们就发邮件通知你。」、回显所选取书日，以及预填原内容的「修改订单」按钮，持久化至 localStorage。表单旁放置含 OpenNowPill 的 HoursBlock。页脚（深墨褐底、奶油纸字）：字标、「独立书店 · [CITY]」、「码头街 142 号」、tel: 链接 (207) 555-0178、hello@ + emailDomain；底行「© [SHOP]。所有书名均为虚构；店猫是真实的（示例）。」并附可选 [CREDIT] 链接。
   布局：奶油纸背景；表单占 7 列，营业时间占 4 列偏移 1 列；页脚三段式单行配底部细行。

## 素材
- image：最终素材清单（共 6 个文件）：https://media.vibefather.ai/assets/28a1cac7-db84-41c5-aa4a-f2aad6035253/shop-stacks.webp → public/images/shop-stacks.webp（首屏；alt「暖色灯光下的木质书架与满满藏书」）；.../covers-sheet.webp → public/images/covers-sheet.webp（3×2 六宫格抽象图书封面艺术图——每格独特肌理与配色，完全不含可读文字；轮播通过 object-position 裁切展示每一格）；.../shop-counter.webp（alt「摆着牛皮纸包好图书的木质书店柜台」）；.../shop-nook.webp（alt「配有一把扶手椅与一盏阅读灯的安静阅读角」）；.../shop-window.webp（alt「面向街道陈列新书的书店橱窗，书脊无可读文字」）；.../bookseller-pru.webp（alt「手捧图书的虚构书店人普鲁」）。编写 ASSETS.md 列出全部六张图片及字体与图标行。
- icon：仅使用 lucide-react：BookOpen、CalendarDays、ArrowLeft、ArrowRight、Check、Clock、Phone、Mail。描边宽度 1.75，尺寸 16–24px，颜色继承。书签图形/印章、票根齿孔、丝带与 favicon 均以 SVG 代码绘制。public/favicon.svg：viewBox 0 0 32 32，#3A2E22 填充的 32×32 圆角矩形（rx 7）内绘芥末黄（#D9A420）书签图形。不设其他徽标，书店名始终以纯文字排版呈现。
- font：安装 @fontsource/bitter 与 @fontsource-variable/nunito-sans，按「技术栈」配置在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包至 dist/。

## 禁忌事项
- 无后端、无表单提交、无 API 请求：取书订单仅保存于浏览器 localStorage 并如实告知；tel: 链接由电话数字生成。
- 本单页所有站内链接均为锚点（./index.html#picks、#events、#club、#shop、#order）外加页脚 mailto 链接。
- 严禁出现真实图书、作者、出版社或封面画作：全部书名须虚构，封面保持抽象无字，不出现出版社标志或印记。
- 全部资源自托管：字体经由 Fontsource，图标使用 npm 包或内联 SVG，图片下载至 public/images/。禁用 CDN <script> 或 <link> 标签、Google Fonts 及任何统计脚本。
- 生产构建：开启压缩、无 sourcemap、不将 src/ 复制到 dist/，一条命令 npm run build 完成构建，dist/ 小于 10 MB。
- 书店人肖像须为 AI 生成的虚构人物而非任何真人；不出现顾客面孔；所有照片中均不得有可读标牌或书脊文字。
- 任何位置不出现日历日期或年份；活动以星期命名循环，取书日芯片显示星期名，网站永不显示今天日期。
- 除可选页脚署名链接外，站内绝不提及 VibeFather 或其他真实品牌；全部文案均为原创虚构内容。
- 遵循 prefers-reduced-motion：轮播仍可滚动，关闭倾斜、绘制与错峰入场，所有元素静止呈现，保留色彩与边框悬停效果。
- 页面在 1440×900 桌面端与 390×844 移动端均零控制台报错；轮播、芯片与表单均支持纯键盘操作并配清晰聚焦环。
- 保持独立书店的温暖口吻：杜绝 lorem 占位符与连锁书店腔调；每条推荐、活动与营业时间统一存于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/independent-bookstore-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
