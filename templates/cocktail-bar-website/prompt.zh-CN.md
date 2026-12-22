> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 鸡尾酒吧网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值；其余所有内容保持不变。

## 简介
为位于 [CITY][NEIGHBORHOOD]的鸡尾酒吧 [BAR] 构建一个双页网站——酒单以 [SPIRITS] 为基底，每周营业六晚。整站氛围需如双眼刚适应幽暗房间时的体感：琥珀烛光首屏呈现承诺与订座 CTA、按基酒分组且坦诚直白的酒单、调酒师倾倒的视觉锚点照片、三幅空间摄影、四个固定主题之夜，以及纯客户端运行的包场咨询与订座流程。页面包括 index.html 与 visit.html。全部交互均在浏览器端运行，不向任何服务器提交数据。

- 目标受众：下班后物色今晚去处的酒客，以及提前规划聚会的周末小团体：25–45 岁，手机在手，反感喧哗叫卖的场所。他们想感受空间氛围、确认酒品水准，并在三步点击内订好座位。
- 核心目标：填满每晚席位与包场档期。访客在十秒内即可沉浸于空间氛围并看到「预订座位」；两分钟内即可浏览完酒单并查看每周主题夜。
- 语气风格：低声笃定，杯酒之间透出冷幽默。写明真实原料与真实时间，杜绝「调酒艺术之旅」式空话；在无酒精酒单处开一句自嘲玩笑，再巧妙反转。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 'motion/react' 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/oswald (OFL-1.1)、@fontsource-variable/karla (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。项目根目录放置两个真实 HTML 页面：index.html（入口 src/main-home.tsx）与 visit.html（入口 src/main-visit.tsx）。
  - vite.config.ts：base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), visit: resolve(__dirname, 'visit.html') } } }。不得将 src/ 复制进 dist/。
  - 通过 PostCSS 集成 Tailwind 3.4，content 为 ['./index.html', './visit.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部颜色以短横线命名键加入 theme.extend.colors（noir、coal、candle、amberglow、bone、ash、brass、rule），设置 fontFamily display ['Oswald', 'Arial Narrow', 'sans-serif']、sans ['Karla Variable', 'system-ui', 'sans-serif']；将 borderRadius DEFAULT 设为 4px，并添加 maxWidth { container: '1140px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/oswald/400.css'、'@fontsource/oswald/600.css' 与 '@fontsource-variable/karla'；两个入口文件均导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（存放带类型的全部文案、酒品、价格、主题夜、营业时间、空间图注与图片路径）；src/lib/brand.ts（barSlug 为 [BAR] 转小写并将连续非字母数字字符替换为 '-'，emailDomain 为去除连字符的 barSlug + '.com'，phoneDigits 用于 tel: 链接）；src/lib/storage.ts（带 try/catch 保护的 localStorage 读写，键名以 barSlug + ':' 为前缀）；src/lib/useOpenNow.ts（结合营业时间表与客户端时钟计算当前是否营业）。
  - 状态管理：src/store/booking.ts 为轻量外部存储（useSyncExternalStore），保存 { kind: 'table' | 'hire', party, day, area, occasion, capacity, name, email, sent } 并持久化到 localStorage 键 barSlug + ':request'。两个表单共用同一存储，确认卡片从中读取状态。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx；首页组件：Hero.tsx、MenuBoard.tsx（SpiritGroup.tsx、DrinkRow.tsx）、BartenderAnchor.tsx、RoomStrip.tsx（RoomPhoto.tsx）、Events.tsx（NightCard.tsx）、TrustStrip.tsx；到店页组件：HoursBlock.tsx（OpenNowPill.tsx）、TableBooking.tsx（PartyStepper.tsx、DayChips.tsx、AreaPicker.tsx）、HireForm.tsx、RequestCard.tsx（共用确认卡）。src/pages/Home.tsx 与 Visit.tsx 组合上述组件；两页均渲染 Header 与 Footer。
  - 首次构建前，使用 curl -L -o 按「素材」中列出的精确文件名将全部图片下载到 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」说明创建 public/favicon.svg。两个 HTML 文件均设置 lang en、<meta name='theme-color' content='#12100D'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>。标题分别为：index.html `<title>[BAR] — [CITY][NEIGHBORHOOD]鸡尾酒吧</title>`，visit.html `<title>预订与到店 — [BAR]</title>`。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张图片，总体积控制在 10 MB 以内。

## 变量
- [BAR] — 酒吧名称（默认：「琥珀厅」）。虚构的酒吧名，用于字标、标题、页脚、邮箱（hello@ + 去除连字符的 barSlug + .com）及 localStorage 键名。严禁使用真实酒吧名。
- [CITY] — 所在城市（默认：「路易斯安那州新奥尔良」）。酒吧所在城市，用于标题、首屏眉标、交通指引文案与页脚。可使用真实城市，街道必须虚构。
- [NEIGHBORHOOD] — 所在街区（默认：「仓库区」）。街区名称，用于标题、首屏文案与主题夜介绍。
- [SPIRITS] — 招牌基酒（默认：「金酒, 黑麦威士忌, 龙舌兰」）。三个以逗号分隔的基础烈酒，驱动酒单中的三组烈酒分类（外加无酒精组）、首屏介绍与其中一个主题之夜。严格保持三种。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/cocktail-bar-website（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图片说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后直接替换内容而无需修改组件。

## 设计规范
### 色彩
- 曜夜黑 `#12100D` — 两个页面的主背景色。
- 炭煤灰 `#1C1915` — 交替区块背景、卡片、酒单底槽与悬停填充。
- 烛影棕 `#262019` — 照片叠层（以 rgba(38,32,25,x) 形式使用）、输入框填充与筹码标签。
- 琥珀光 `#E0A458` — 唯一主强调色：价格、订座 CTA、选中筹码、烛光圆点、焦点环与黄铜细线。
- 骨瓷白 `#EDE6D8` — 主要文字：标题、正文与酒品名称。
- 烟灰 `#9C9184` — 次要文字、图注、眉标与不可用状态。
- 黄铜金 `#B08A4F` — 沉静的辅助色：区块分隔线、分组标签、小型大写细节与星标填充。
- 暗线褐 `#322C24` — 1px 细分割线、卡片边框、输入框边框与酒单隔线。

### 字体排印
- 展示字体：H1、H2、酒品名、价格、字标与主题之夜——修长窄体 Oswald，舒展字距：Oswald (OFL)，字重 400/600
- 正文与界面字体：正文、眉标、按钮、表单与图注；价格与营业时间采用等宽数字：Karla (OFL)，字重 400/600/700

### 布局与动效
- 间距：采用 8px 基础单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 104px、1024px 以下 76px、640px 以下 60px——让暗调空间缓缓呼吸。字号阶梯：H1 clamp(48px, 7.5vw, 104px) Oswald 600 大写 letter-spacing 0.02em、行高 0.96；H2 clamp(30px, 4vw, 52px) Oswald 600 大写；酒名 Oswald 400 21px；价格 Oswald 600 18px 琥珀光等宽数字；导语 Karla 400 17.5px / 1.7 骨瓷白 88%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Karla 700 11px 大写 letter-spacing 0.26em 烟灰；图注 12.5px 烟灰。按钮：高 52px，Karla 700 13.5px 大写 letter-spacing 0.1em。订座主 CTA：琥珀光填充、曜夜黑文字。次按钮：1px 骨瓷白/35% 边框、骨瓷白文字。输入框：高 50px，烛影棕填充，1px 暗线褐边框，骨瓷白文字，聚焦时切换为琥珀光边框。全站焦点环统一为 2px 琥珀光外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、筹码与照片统一 4px——深沉而利落。仅胶囊标签、烛光圆点与人数步进器按钮使用 999px。
- 动效：缓动曲线：入场使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单切换与筹码使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。如双眼适应暗光般舒缓淡入——持续 700–900ms，绝不生硬跳切。
- 动效：入场显现：包裹在 <Reveal> 中的模块从 opacity 0、translateY(12px) 起步，当 12% 进入视口时以 800ms --ease-out 落定（Motion whileInView，viewport once）；同级元素交错延迟 80ms。
- 动效：首屏：房间照片在 1600ms 内从 60% 淡入至完全清晰，同时由 1.04 缩放至 1.0；H1 双行文字上移 18px 并交错 150ms；小巧的烛光圆点轻脉一次（琥珀色，2000ms，减弱动态下关闭）。
- 动效：酒单行：悬停时一条 1px 黄铜金细线从左侧滑出，价格由烟灰点亮为琥珀光；酒品一句话介绍右缩进 2px。
- 动效：调酒师锚点照：滚入视口时照片的黄铜画框绘制一次；图注最后交叉淡入。
- 动效：空间摄影带：照片随滚动以不同速率产生 4% 视差（逐帧 useScroll）；图注随各自画幅同步淡入。
- 动效：主题之夜：夜场卡片以 60ms 交错入场；星期筹码在悬停时填充为琥珀光。
- 动效：订座与咨询：人数步进器在计数变化时轻弹；日期筹码填充琥珀光；区域选择器交叉淡入淡出迷你平面草图；提交后表单面板以 300ms --ease-io 滑动切换至 RequestCard，附带一枚代码绘制的琥珀色烛焰印章，闪烁两次后静止。
- 动效：链接：.link-draw 在悬停与 focus-visible 时于 300ms 内绘出 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 所有元素以静止终态渲染；烛焰印章保持静态；颜色与边框悬停反馈保留。在 index.css 中使用 CSS @media，并在组件内配合 Motion 的 useReducedMotion。
- 图像与视觉：六张风格高度统一的氛围感实景摄影，专为本模板制作：烛火与单盏琥珀灯照亮的昏暗空间、折射微光的酒具、无标酒瓶与深色皮质卡座。其中一张锚点照片展示工作中的调酒师——为 AI 生成的虚构人物（正在倾倒酒液、神情专注温和），供真实酒吧日后替换为自家员工照。全站不出现任何顾客正脸、可读文字或商标（酒瓶标签留白）。每张照片均按「素材」指定的 object-position 使用 object-fit cover，4px 圆角、无阴影；位于曜夜黑背景上的照片加 1px 暗线褐细框。图注采用 Karla 12.5px 烟灰。代码绘制元素包括：favicon、烛光圆点、烛焰印章、筹码、迷你平面草图与星标填充。图标仅使用 lucide-react，描边宽度 1.75。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[BAR] = 琥珀厅，[CITY] = 路易斯安那州新奥尔良，[NEIGHBORHOOD] = 仓库区，[SPIRITS] = 金酒, 黑麦威士忌, 龙舌兰）。将所有文案、价格与列表集中存入 src/content.ts 并从中渲染；两页共用同一份内容文件。若任意变量变化，请同步改写首屏、全部十二款酒品、主题夜、空间图注、包场与订座文案，使之契合新酒吧且真实可信，同时保持相同结构与数量（4 组酒单 × 3 款酒、4 个主题夜、3 张空间照、3 个区域、5 条信任/包场事实）。所有酒品、员工与主题夜均为虚构。基础信息：虚构地址「[CITY] 图皮图拉斯巷 912 号」；电话 (504) 555-0186；营业时间 周二至周四 17:00–01:00，周五至周六 17:00–02:00，周日 16:00–23:00，周一休业；始终欢迎直接到店；订座保留 15 分钟；无最低消费；支持刷卡；包场容量：卡座 12 人、吧台区 24 人、全场 60 人。酒单（分组 · 酒名 · 一句话风味 · 价格）：金酒组：「庭院走神」——「接骨木花、黄瓜与一缕莳萝——装进杯里的夏夜门廊」$15；「末班渡轮」——「金酒、干味美思、橄榄卤汁，认真调给懂的人」$14；「杜松与烟」——「金酒、正山小种糖浆、柠檬——碟形杯里的篝火」$16。黑麦威士忌组：「仓库酸酒」——「黑麦威士忌、蜂蜜、柠檬，浮一层马尔贝克——我们的明信片」$15；「回心转意」——「黑麦威士忌、阿玛罗、苦精——献给正在变好的决定」$16；「木桶准则」——「黑麦威士忌、德梅拉拉糖、橙味苦精——本厅的握手礼」$14。龙舌兰组：「低云蔽日」——「银标龙舌兰、椰香、青柠、海盐——暗夜里的一片海滩」$15；「狼烟信号」——「梅斯卡尔、西柚、微辣——延迟十秒抵达的回音」$16；「日落特快」——「微陈龙舌兰、味美思、焦香橙皮——总让人连点两杯的收尾」$15。无酒精组：「指定代驾」——「无醇蒸馏植物液、汤力水、西柚——零酒精，满分诚意」$10；「公开秘密」——「烘焙大麦、菊苣、橙皮——老客也会争相点单的清醒之选」$10；「白噪静谧」——「气泡水、酸葡萄汁、百里香——安静，且以此为傲」$9。主题之夜（星期 · 名称 · 简介）：「周三 · 黑胶周中夜」——「黑胶唱机直出，不用播放列表，点歌看吧台心情」；「周四 · 有理盲品」——「五杯盲品套装，猜对赢取全场吹牛权」；「周五 · 深夜三重奏」——「九点起连演两场；请礼貌克制盖过乐声的闲聊」；「周日 · 缓缓打烊」——「一位调酒师，只做经典款，十点最后点单」。
   布局：n/a
   动效：n/a
2. **页眉（全站共用）** — 左侧为字标「[BAR]」（Oswald 600 20px 大写 letter-spacing 0.14em），链接至 ./index.html。右侧导航（Karla 600 13px 大写 letter-spacing 0.08em）：「酒单」→ ./index.html#menu、「空间」→ ./index.html#room、「主题夜」→ ./index.html#nights、「到店」→ ./visit.html，以及一枚小巧的琥珀光按钮「预订座位」→ ./visit.html#book。760px 以下仅显示字标与订座按钮。
   布局：顶部吸顶，高度 68px，曜夜黑/88% 毛玻璃底，暗线褐下边框。
3. **首屏** — 全幅铺满 hero-room.webp（92svh，最小 620px）。眉标（骨瓷白 70%）：「鸡尾酒 · [NEIGHBORHOOD] · [CITY]」。双行 H1：「待双眼」/「*适应暗光。*」。导语（骨瓷白 80%，最大宽 500px）：「一间地下酒厅、四十支蜡烛，与以 [SPIRITS] 为底的酒——没有吵闹歌单，没有最低消费，也没有指指点点的着装要求。」主按钮「预订座位」→ ./visit.html#book，照片上的次按钮「翻看酒单」→ #menu。首屏底部的炭煤灰/70% 信息条展示：「周二至周日 17:00 起营业」·「欢迎随时到店」·「订座保留 15 分钟」。
   布局：照片 object-position 50% 60%；叠加曜夜黑 0.5→0.15→0.92 渐变遮罩；文案锚定于左下距底 120px 处。
4. **酒单** — 区块 id='menu'。眉标「精选酒单」，H2「十二款，慢慢挑。」双栏排布：左侧为 MenuBoard——四个 SpiritGroup（金酒 / 黑麦威士忌 / 龙舌兰 / 无酒精 分组标题采用 Oswald 600 13px 舒展字距黄铜金），每组含三条 DrinkRow（酒名 + 一句话风味 + 价格）；右侧为 BartenderAnchor：bartender-pour.webp（3:4，黄铜细框），图注「马吕斯正在倒酒——一位虚构的调酒师」，下方附注：「告诉他你偏爱的风味；第二轮时他就会端出一杯有名字的作品。」酒单底部加一行说明：「价格已含关于冰块的全部协商。无酒精酒单同样以礼相待。」
   布局：曜夜黑背景。酒单占 7 栏，分组间以暗线褐细线分隔（24px 间距）；锚点照占 4 栏、偏移 1 栏、吸顶 top 96px。1024px 以下改为上下堆叠，锚点照置于酒单之后并以 3:2 比例展示。
5. **空间** — 区块 id='room'。眉标「厅内空间」，H2「三处落座之地。」带视差的 RoomStrip 照片：room-booths.webp「卡座区——深色皮座、微弱烛光与认真交谈」（4:3）；room-backbar.webp「吧台后墙——四十支无标酒瓶，只忠于风味本身」（4:3）；room-terrace.webp「露台——一串暖灯与随风而来的河岸气息」（4:3）。每张配一枚小型黄铜金编号（'01'、'02'、'03'）。
   布局：炭煤灰背景。三栏 20px 间距；每张图下方配 Karla 12.5px 烟灰图注及黄铜金编号；照片 4px 圆角、1px 暗线褐细框。
6. **主题夜与信任承诺** — 区块 id='nights'。眉标「每周如常」，H2「四个夜场，循环上演。」NightCard 包含星期筹码（Oswald 600）、主题名与简介。下方在炭煤灰底上放置 TrustStrip：三项附带琥珀光勾选图标的承诺——「始终欢迎直接到店」；「无最低消费，无存酒套路」；「刷卡、现金、AA 结账皆无怨言」。收尾一句居中显示：「周日我们早早打烊；蜡烛也有家人要陪。」
   布局：曜夜黑背景。2×2 网格 20px 间距卡片，炭煤灰底配暗线褐边框；信任条为上下细线界定的三列横排；收尾句居中位于下方 40px。
7. **页脚** — 曜夜黑底配暗线褐顶边框。三栏排布：1）字标 +「[BAR]」位于「鸡尾酒 · [NEIGHBORHOOD] · [CITY]」之上；2）「找到我们」：「[CITY] 图皮图拉斯巷 912 号」、(504) 555-0186 tel: 链接、hello@ + emailDomain；3）「营业时间」：周二至周四 17:00–01:00，周五至周六 17:00–02:00，周日 16:00–23:00，周一休业。底部版权行：「© [BAR]。冰块清澈见底，冷笑话未必。」
   布局：上下内边距 64px，三栏布局，底部行位于骨瓷白/10% 分割线下方 32px。768px 以下垂直堆叠。

### 到店与预订（`visit.html`）
1. **题头与营业时间** — 实底页眉。眉标「预订与到店」，H1「拾级而下。」导语：「2 至 8 人订座、12 至 60 人包场，以及一条点到为止的入场准则：『举止得体即可。』」HoursBlock 包含 OpenNowPill（依据营业时间表动态呈现如「营业中 · 制冰至凌晨 1 点」样式）及整周时间表，当日行以琥珀光高亮；附注：「订座保留 15 分钟；烛光沙漏宽容，但终有尽头。」
   布局：曜夜黑背景，顶部内边距 136px、底部 48px，底部加细分割线；营业时间区块最大宽 640px，以暗线褐细线分行。
2. **预订座位** — 区块 id='book'。眉标「预订一席」，H2「轻点三下，留好卡座。」炭煤灰底的 TableBooking 面板包含：PartyStepper（2–8 人）；DayChips（未来 7 个营业日，按星期命名，周一禁用并标注「店休日」）；AreaPicker 配手绘风格 SVG 迷你平面草图（三分区）——「卡座区（皮座、低光）」/「吧台区（近看调酒）」/「露台区（视天气开放）」；姓名与邮箱输入框；主按钮「提交订座请求」，下方说明「仅保存于当前浏览器——真实门店将通过短信确认，此处不会对外发送数据。」
   布局：炭煤灰区块；面板最大宽 620px、内边距 28px、暗线褐边框、4px 圆角；平面草图位于选择器旁占 5 栏；760px 以下上下堆叠。
3. **包场咨询与确认卡片** — 眉标「整厅包场」，H2「包下这片夜色。」HireForm 包含：人数容量下拉（「卡座区 · 最多 12 人」/「吧台区 · 最多 24 人」/「全场 · 最多 60 人」）；活动场景输入框（占位符「生日、发布会、MV 拍摄——这三样我们办过两样」）；无具体日期的档期筹码（「本月」/「下月」/「先了解一下」）；姓名与邮箱；次按钮「发送包场咨询」。两个表单共用 RequestCard 确认卡：琥珀色烛焰印章闪烁两次后静止，标题「请求已收到。」（Oswald 28px），回显摘要（如「4 人订座 · 周五 · 卡座区」或「包场 · 全场 · 本月」），附语「我们会在一天内回复——通常还会附上一个比你原先设想更妙的主意。」以及预填返回的「修改我的请求」按钮。持久化至 localStorage。
   布局：曜夜黑背景；包场表单占 6 栏，共用 RequestCard 位于两个表单下方（300ms 交叉淡入）；1024px 以下垂直堆叠。
4. **交通指引** — 三行带图标的克制提示：MapPin「图皮图拉斯巷 912 号——花店旁的楼梯向下，循着那盏琥珀灯泡」；TrainFront「距老城区仅两站电车，再步行片刻刚好酝酿酒兴」；Car「晚七点后路边可停；酿酒厂后方的停车场更宽裕」。收尾句居中：「轻叩一声。如果门内传来马吕斯的回叩，就是这扇门。」
   布局：炭煤灰区块；各行以细线分隔、最大宽 720px；收尾句位于下方 48px。

## 素材
- 图像：专为本设计制作的模板摄影图（可随模板免费再分发）。请用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/886249a6-bf32-4601-8683-a27771ad5375/hero-room.webp → public/images/hero-room.webp（首屏；object-position 50% 60%；alt「烛火与单盏琥珀灯照亮的昏暗鸡尾酒吧大厅」）；https://media.vibefather.ai/assets/886249a6-bf32-4601-8683-a27771ad5375/bartender-pour.webp → public/images/bartender-pour.webp（酒单锚点图；alt「正在倾倒酒液的虚构调酒师马吕斯」）；https://media.vibefather.ai/assets/886249a6-bf32-4601-8683-a27771ad5375/room-booths.webp → public/images/room-booths.webp（空间 1；alt「烛光中的深色皮质卡座」）；https://media.vibefather.ai/assets/886249a6-bf32-4601-8683-a27771ad5375/room-backbar.webp → public/images/room-backbar.webp（空间 2；alt「琥珀灯光下的无标酒瓶吧台后墙」）；https://media.vibefather.ai/assets/886249a6-bf32-4601-8683-a27771ad5375/room-terrace.webp → public/images/room-terrace.webp（空间 3；alt「挂着单串暖灯的小露台」）；https://media.vibefather.ai/assets/886249a6-bf32-4601-8683-a27771ad5375/glassware.webp → public/images/glassware.webp（酒单旁饰细节，可选小图条；alt「折射琥珀光线的碟形杯与古典杯」）。共计六张图片。
- 图像：在项目根目录编写 ASSETS.md 表格，列明 path、source URL、author、license——每张照片占一行（source 为 'media.vibefather.ai, made for this template'，author 为 'VibeFather'，license 为 'Distributed with the template'），并补充 @fontsource/oswald 与 @fontsource-variable/karla (OFL-1.1) 以及 lucide-react (ISC)。严禁替换为图库照片或含顾客正脸、可读标签及商标的图片——调酒师肖像遵循人像规则，为 AI 生成的虚构人物。
- 图标：仅使用 lucide-react：Martini、Wine、GlassWater、Music、FlaskConical、MapPin、TrainFront、Car、Clock、Check、Plus、Minus、ArrowRight。描边宽度 1.75，尺寸 16–24px，继承文字颜色。烛光圆点、烛焰印章、迷你平面草图、黄铜编号与 favicon 均为代码绘制 SVG。public/favicon.svg：viewBox 0 0 32 32，32×32 rx 5 矩形填充 #12100D 并加 1px #B08A4F 边框，中央为琥珀光（#E0A458）烛焰图形位于短骨瓷白烛芯线之上。不使用其他 Logo：酒吧名始终以字体排印呈现。
- 字体：按配置说明安装 @fontsource/oswald 与 @fontsource-variable/karla，并在 src/fonts.ts 中导入。Vite 会自动将 woff2 文件打包进 dist/。
- 图像：代码绘制内容包括烛光圆点、烛焰印章、迷你平面草图、黄铜编号、筹码与 favicon。除上述六张照片外不引入任何其他位图，不使用插画或地图瓦片。

## 禁忌事项
- 严禁搭建后端、提交表单或请求任何 API：两个表单仅保存在浏览器本地（localStorage）并如实告知用户；tel: 链接由纯数字电话号码生成。
- 每个内部链接都必须指向明确文件名（./index.html、./index.html#menu、./index.html#room、./index.html#nights、./visit.html、./visit.html#book）——绝不指向裸目录。
- 全部资源自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，图片下载到 public/images/。不使用任何 CDN <script> 或 <link> 标签、Google Fonts 或第三方分析统计。
- 生产构建需经压缩、不生成 source maps、不将 src/ 复制到 dist/，仅需单条命令 npm run build，且 dist/ 体积控制在 10 MB 以下。
- 严禁出现真实酒吧、真实烈酒品牌或对应酒瓶；照片中的酒瓶标签保持空白；调酒师肖像为 AI 生成的虚构人物而非任何真实个人；全站不出现顾客正脸或可读招牌文字。
- 全站不出现具体日期或年份；主题夜按星期循环命名；日期筹码仅显示星期名而不显示公历日期；站点绝不显示今日公历日期。
- 除可选的页脚署名链接外，站内任何位置不得提及 VibeFather 或任何其他真实品牌；全部文案均为原创自然表达。
- 严格尊重 prefers-reduced-motion：关闭脉冲、闪烁、视差与交错淡入；所有元素直接以静止态呈现；保留颜色与边框悬停效果。
- 站点须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；步进器、筹码、区域选择器与两个表单均须支持纯键盘操作，并具备清晰的琥珀光焦点环。
- 保持低声克制、言之有物的文案风格：杜绝 lorem 占位文，杜绝「调酒艺术之旅」式浮夸词；每款酒品、价格与主题夜均集中维护于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/cocktail-bar-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
