> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 城市旅游指南网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为虚构的海滨小城 [BRAND] 打造一座明快鲜活的单页城市旅行指南。包含色彩缤纷的街景首屏、四大色块分类的玩法区块（吃、看、玩、松弛）、手绘街区地图与片区卡片、现成的 1/2/3 日游行程、按季节标注的节庆走马灯，以及可将心仪去处保存在本地浏览器中的行程清单抽屉。

- 目标受众：计划在 [BRAND] 停留几天的自由行旅人——[AUDIENCE]——以及需要杂志般阅读体验的目的地策划人与旅行创作者。
- 核心目标：让访客按心情挑选去处、认清各个街区、一键套用现成一日/多日路线并把想去的地方存进本地清单，使指南成为趁手工具而非呆板宣传册。
- 语气风格：阳光杂志笔调：具体、有态度、温暖真挚。每个去处配一句实在的点评，拒绝旅游局式套话。根据填入的变量重写全部点位、街区与节庆活动。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/fraunces (OFL)、@fontsource/karla (OFL)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 使用 Vite（base 设为 './'）、React 18、TypeScript 与 Tailwind CSS 3.4；vite.config 设置 base './' 与 build.sourcemap: false。
  - 将全部去处、街区、行程、节庆与页面文案集中存放在 src/content.ts 中并由变量值派生，改一处文件即可重塑整座城市指南。
  - 在 src/main.tsx 中导入 @fontsource-variable/fraunces（wght 600、900）与 @fontsource/karla（400、500、700），并在 tailwind.config.js 中映射为标题与正文字体。
  - 在 tailwind.config.js 中定义 Paper、Cream、Ink、Coral、Teal、Sunflower 色彩令牌；共用关键帧动画（marquee、pop、bob）写在 src/index.css 中。
  - 行程清单功能由 React 状态结合 localStorage 键名 trip-shortlist.v1 驱动；不引入路由库或状态管理库。
  - 街区地图、太阳徽记、指北针与 favicon 全部以原创内联 SVG 绘制；favicon 为 32px 向日葵黄方块配珊瑚红太阳。
  - 文档标题仅使用 [BRAND] 构成的简洁标题搭配上述 favicon；不堆砌其他元数据。

## 变量
- [BRAND] — 城市名称（默认：「晴屿港」）。虚构的海滨城市名，用于字标、首屏大标题、正文文案与页脚。
- [KNOWN_FOR] — 城市名片（默认：「柑橘果园、渔人码头与灯塔岬角」）。这座城最出名的风物，驱动首屏眉标、推荐点位与街区气质。
- [AUDIENCE] — 到访人群（默认：「周末漫游者、吃货与年轻亲子家庭」）。指南对话的目标旅行者，按此人群重写点位与路线。
- [SIGNATURE_EVENT] — 招牌节庆（默认：「万寿菊海湾灯船节」）。城市最具代表性的季节盛会，出现在节庆走马灯与行程推荐中。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/city-tourism-guide-website（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中保存在同一个内容文件中（例如 `src/content.ts`），按区块组织键名，便于日后不改动组件即可替换内容。

## 设计规范
### 色彩
- 暖纸白 Paper `#F8F1E0` — 温暖的纸张底色与留白区块。
- 乳霜白 Cream `#FFFDF4` — 纸底上的卡片表面、芯片与点位列表行。
- 炭墨黑 Ink `#2E2B25` — 标题、正文、「松弛」色块与页脚底色。
- 珊瑚橙红 Coral `#F0654A` — 「吃」色块、主行动按钮、节庆走马灯条带、计数徽章。
- 海湾青绿 Teal `#177E76` — 「看」色块、链接、行程序号圆圈、地图点位。
- 向日葵黄 Sunflower `#F4B942` — 「玩」色块、高亮徽章、太阳徽记、下滑提示箭头。

### 排版
- 展示字体 / 标题：Fraunces Variable (OFL)，字重 600/900
- 正文 / 界面文字：Karla (OFL)，字重 400/500/700

### 布局与动效
- 间距：杂志节奏：桌面端区块上下内边距 96px、移动端 64px，统一 1200px 容器，网格间距 32px，吸顶导航高 72px；首屏占满 92vh。
- 圆角：利落编辑感：彩色区块与照片 0px 直角，芯片与输入框 4px，仅胶囊按钮与计数徽章使用 999px。
- 动效：滚动显现：区块与卡片通过 Motion whileInView 在 0.5s 内淡入并上浮 24px，卡片间交错 60-80ms。
- 动效：节庆走马灯以 38s 线性循环向左滚动，悬停与聚焦时暂停，在 prefers-reduced-motion 下呈静态展示。
- 动效：行程清单反馈：加号按钮以 150ms 缩放弹跳翻转为勾选图标，并弹出「已加入行程清单」轻提示；计数徽章在每次数量变化时轻弹。
- 动效：卡片悬停：色块内照片缩放至 1.04，色块标题上移 4px；在 prefers-reduced-motion 下全部保持平稳。
- 图像风格：六张同色调暖金阳光街拍——彩墙街巷、露天市集、白墙灯塔、静水港湾、松林海湾、老城广场——无可读招牌、无商标，人物仅限远景或背影。其余元素均由代码绘制：同色系手绘墨线 SVG 城市地图、太阳徽记、指北针与 favicon。

## 页面与区块
### [BRAND] 城市指南与行程规划（`index.html`）
1. **顶部导航栏** — 左侧字标：[BRAND] 采用 Fraunces 900，旁配一枚 SVG 手绘向日葵黄小太阳徽记。中间导航：怎么玩、逛街区、现成路线、四季节庆。右侧：「行程清单」胶囊按钮，默认在未收藏任何去处时隐藏，存入第一站后显现并带珊瑚红计数徽章。移动端导航折叠为菜单按钮，点击展开 Paper 面板呈现同等锚点并在选择后自动收起。
   布局：72px Paper 背景吸顶页眉；滚动超过 24px 后浮现 1px ink 底线与 4px 阴影。共用 1200px 容器。锚点为 ./index.html#things、#districts、#itineraries 与 #events。
   动效：底线与阴影随滚动淡入；首次收藏点位时「行程清单」胶囊下滑显现。
2. **彩色街景首屏** — 全幅出血 hero-street.webp，底部三分之一向上过渡暖纸色 Paper 渐变。眉标（Karla 700 大写 Teal 色）：「一座以 [KNOWN_FOR] 闻名海滨小城的独立漫游指南」。城市名 [BRAND] 以 Fraunces 900（clamp 96px 至 180px，Ink 色）撑满画面宽度。副行：「42 处好去处、6 个宝藏街区、1 座很值得爬的灯塔。」两个主按钮：珊瑚红胶囊「先从完美一日游开始」与炭墨描边胶囊「按心情逛点位」。左下角三枚乳霜白数据芯片：「42 处点位」、「6 个街区」、「3 条路线」。
   布局：92vh 高度，照片铺满覆盖；标题块压在左下方暖纸渐变上确保清晰不与天空打架；移动端芯片行折行排在副行下方。Alt 文本：「一条通向大海的缤纷海岸街巷，两侧错落着珊瑚红、青绿与鹅黄色外墙建筑」。
   动效：加载时标题在 0.7s 内淡入并上浮 32px；数据芯片按 80ms 交错入场；底部边缘一枚纤细向日葵黄下滑箭头轻轻起伏。
3. **四大色块玩法** — 标题：「四种打开方式。」副标题：「看到心动的就点一下加号，行程清单替你记着。」2x2 满色块网格，每块含 Fraunces 900 分类标题、一张照片与五个具体去处。吃（Coral 底，eat-market.webp）：炭火鱼籽摊（Roe & Embers）— 码头吧台现烤沙丁鱼；万寿菊甜点屋（The Marigold Room）— 站着趁热吃的焦糖蛋挞；鱼市早排档（Fish Market Row）— 早上七点开卖的金枪鱼脆玉米饼；露帕小馆（Casa Lupa）— 柑橘腌渍海味样样出彩，直接点小盘；9 号码头咖啡（Pier 9 Coffee）— 坐在海堤边喝一杯冰橙香咖啡。看（Teal 底，see-lighthouse.webp）：灯塔岬角（Lighthouse Point）— 118 级台阶，每一步都值回票价；老罐头厂壁画群（The Old Cannery Murals）— 九面墙，九位本地画师；海盐博物馆（Museum of Salt）— 小巧、奇趣、恰到好处；茴香街果园拱门（The Grove Gate）；日落时分的青口礁石（Mussel Rocks）— 记得带件毛衣。玩（Sunflower 底，do-harbor.webp）：清晨港湾划皮划艇 — 镜面海面与出海渔船同行；周六船坞市集 — 越早去越好逛；晴角低潮赶海 — 仅限退潮时段；沿海岸绿道骑行，从码头一路骑到灯塔；海鸥湾夜泳 — 勇敢又痛快。松弛（Ink 底配 Cream 字，relax-cove.webp）：无花果林吊床草坪；在 9 号码头慢慢吃一顿两小时午饭；8 号到 10 号码头之间的海堤长椅；顺着悬崖石阶慢走下到贝壳滩；傍晚海滨散步 — 全城人都在外头，没人赶时间。每个点位行右侧配圆形 Plus 按钮，点击收藏后切换为 Check。
   布局：1200px 下 2x2 网格，移动端单列；色块紧贴排布且采用直角；每块左上放 4:3 照片、右侧排点位列表，移动端列表堆叠于照片下方；点位行高 56px，以 Cream 细线分隔。
   动效：色块通过 whileInView 以 80ms 交错入场；悬停照片缩放至 1.04；点击加号以 150ms 弹跳转为勾选，并弹出「已加入行程清单」轻提示。
4. **街区导览：手绘地图与片区卡** — 标题：「六个街区，步行四十分钟就能串完。」左侧：手绘风格虚构城市 SVG 地图——曲折海岸线、港湾与码头栈桥线、纤细墨线街道、代表各片区的向日葵黄圆点、小巧指北针以及纸纹填充；悬停点位圆点时抬起对应地名标签。右侧：四张 Cream 底片区卡片。码头区（The Pier Quarter）— 鱼摊、渡轮汽笛，还有全城最棒的晨间散步；最适合：第一天清晨、吃海鲜、看人来人往。万寿菊老城（Marigold Old Town）— 彩色百叶窗、袖珍小广场、总在排队的蛋挞店；最适合：悠闲午后、挑手信、吃意式冰淇淋。灯塔岬角（Lighthouse Point）— 海风、观景台，以及通往青口礁石的 118 级台阶；最适合：看日出、促膝长谈、拍大片。无花果林（Fig Grove）— 整座城最绿的一隅：吊床、市集棚屋、周日野餐；最适合：带娃、乘凉、发呆放空。
   布局：桌面端两栏，左侧地图占 55%，右侧堆叠卡片占 45%；地图必须是原创内联 SVG，绝不使用瓦片地图或第三方地图嵌入；每张片区卡列出三枚与地图圆点同色系的「最适合」标签芯片。
   动效：区块进入视口时地图圆点轻搏一次；卡片以 70ms 交错显现；悬停某张片区卡时地图上对应的圆点柔和放大。
5. **现成行程：一日、两日或三日** — 标题：「抄作业路线。」副标题：「每一站都可以一键加入你的行程清单。」顶部标签行切换三套方案。完美一日游：清晨海鸥湾金色阳光下游泳；万寿菊甜点屋吃蛋挞；鱼市早排档吃金枪鱼脆饼；午后凉爽时段逛罐头厂壁画；登 118 级台阶上灯塔岬角；炭火鱼籽摊吃烤沙丁鱼；加入全城傍晚海滨散步。慢节奏周末（2 日）：第 1 天 — 市集早饭、港湾划艇、吊床草坪小憩、9 号码头晚餐；第 2 天 — 老城小广场闲逛、海盐博物馆、沿悬崖台阶下贝壳滩、青口礁石看日落。深度玩透 [BRAND]（3 日）：第 1 天同上；第 2 天 — 晴角赶海、果园拱门、冰淇淋一条街；第 3 天 — 海岸绿道骑行、周六船坞市集、再去灯塔看一眼海。每个点位仅标注时段标签（清晨、正午、日落时分、入夜后）——绝不写具体钟点——每行末尾配同款 Plus-to-Check 收藏按钮。
   布局：吸顶标签行（1 日游、2 日游、3 日游）置于三栏之上；仅显示当前选中路线，滚动时标签行吸附顶部；移动端同款标签切换堆叠列；每条带编号的点位行高 48px，配青绿色序号圆圈。
   动效：切换天数时 0.3s 交叉淡入淡出；列表项入场时序号圆圈填入 Teal 色；收藏按钮弹跳与「四大色块玩法」一致。
6. **四季节庆走马灯** — 全宽 Coral 珊瑚红色带。以 Fraunces 900 Cream 字样循环滚动：「春 — [SIGNATURE_EVENT]，两百盏纸灯船顺港湾飘行；夏 — 海盐与柑橘节，满街鲜榨果香；秋 — 慢鱼长桌宴，一整排餐桌摆上码头；冬 — 果园灯海夜市；平时 — 周日码头露天音乐会。」条带边缘固定一行小号 Karla 说明：「四季节庆示例——永不标注具体日期。」
   布局：位于行程与页脚之间的 64px 条带；内容复制两份无缝循环；底部小字置于滚动轨道之外。
   动效：走马灯以 38s 线性循环向左滚动，悬停与聚焦时暂停，在 prefers-reduced-motion 下静态呈现。
7. **行程规划：底部吸顶条与清单抽屉** — 只要收藏了至少一个点位，页面底部即浮现吸顶状态条：「行程清单 — 共 n 站」及「打开清单」按钮。点击后从右侧滑出 Cream 底抽屉：点位按所属分类色点分组展示，每项带「移除」按钮，另附「全部清空」链接与诚实说明：「仅保存在当前浏览器——不会上传到任何地方。」空状态提示：「还没收藏任何去处——点击任意加号即可开始。」收藏计数全站实时同步，并经由 localStorage（键名 trip-shortlist.v1）在刷新后保留。
   布局：固定底栏（移动端为左右留白 24px 的悬浮卡片）；抽屉宽 420px 靠右滑出并配半透明遮罩，支持按 Esc、点遮罩或点关闭按钮退出，打开时锁定键盘焦点。
   动效：底栏在 0.4s 内上浮入场；抽屉以 0.35s ease-out 滑入；移除某站时其行高平滑折叠收起。
8. **页脚** — Ink 深底、Cream 浅字。大号 Fraunces 900 [BRAND] 字标，下方简介：「一份由当地居民亲手走过、拍下并写就的独立城市指南。」地址：「[BRAND] 码头区海港线 14 号」。细线分隔的小字行：「行程清单仅保存在你的浏览器中；活动仅标示季节而非日期。」重复核心锚点：怎么玩、逛街区、现成路线、四季节庆。末尾放置可选 [CREDIT] 链接。
   布局：居中单栏，约 96px 高；小字行置于一条细分隔线之下。

## 素材
- image：专为本设计制作的模板摄影图，可随模板自由分发。请使用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/2337ccac-0ba1-428e-b01b-fb6bb80dab95/hero-street.webp → public/images/hero-street.webp（首屏；alt「一条通向大海的缤纷海岸街巷，两侧错落着珊瑚红、青绿与鹅黄色外墙建筑」）；https://media.vibefather.ai/assets/2337ccac-0ba1-428e-b01b-fb6bb80dab95/eat-market.webp → public/images/eat-market.webp（吃区块；alt「挂着纸灯笼的露天市集，摆满柑橘木箱与新鲜渔获」）；https://media.vibefather.ai/assets/2337ccac-0ba1-428e-b01b-fb6bb80dab95/see-lighthouse.webp → public/images/see-lighthouse.webp（看区块；alt「伫立在青绿海面上方的白墙珊瑚红灯室灯塔」）；https://media.vibefather.ai/assets/2337ccac-0ba1-428e-b01b-fb6bb80dab95/do-harbor.webp → public/images/do-harbor.webp（玩区块；alt「木码头旁如镜面般的港湾水面上停泊着皮划艇与小帆船」）；https://media.vibefather.ai/assets/2337ccac-0ba1-428e-b01b-fb6bb80dab95/relax-cove.webp → public/images/relax-cove.webp（松弛区块；alt「宁静海湾里的条纹遮阳伞与挂在松树间的吊床」）；https://media.vibefather.ai/assets/2337ccac-0ba1-428e-b01b-fb6bb80dab95/plaza-oldtown.webp → public/images/plaza-oldtown.webp（街区；alt「彩色百叶窗环绕的老城小广场与大树下的露天咖啡桌」）。
- image：在项目根目录编写 ASSETS.md，以表格列出 path、source URL、author、license——每张照片占一行（source 为 media.vibefather.ai, made for this template；author 为 VibeFather；license 为 Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template），另附 @fontsource-variable/fraunces 与 @fontsource/karla (OFL-1.1) 以及 lucide-react (ISC) 的条目。照片中不得出现可辨认人脸、可读招牌或商标。
- icon：仅使用 lucide-react (ISC) 绘制界面描边图标：Plus、Check、X、MapPin、ArrowRight、ArrowDown、Compass、Sun（线宽 2，尺寸 18-24px，颜色继承）。城市地图、太阳徽记、指北针、走马灯分隔符与 favicon 均为本模板原创手绘内联 SVG；不得引入其他图标库或品牌标识。
- font：安装 @fontsource-variable/fraunces 与 @fontsource/karla，并按「技术栈」在 src/main.tsx 中导入；Vite 会将 woff2 文件打包进 dist/。切勿从 fonts.googleapis.com 或任何 CDN 加载字体。
- image：纯代码绘制：手绘墨线街区地图（海岸线、码头、街道、点位圆点、指北针、纸纹）、分类太阳徽记、下滑箭头与 favicon 均为原创内联 SVG。除六张照片外不引入其他位图，不使用地图瓦片或第三方嵌入式地图服务。

## 禁忌事项
- 不得照搬或影射任何真实旅游指南、旅游局、真实城市、地标、博物馆、商家或节庆；城市、街道、点位、活动与地图全部为虚构。
- 摄影中不得出现可辨认正脸、可读招牌、品牌 Logo 或可识别商品；无论在图片还是 alt 文本中，人物均仅限远景或背影。
- 页面任何位置都不得出现具体日期、年份、钟点时间或日期选择器；活动只以季节示例标注，行程只用时段词。
- 不把行程清单做成在线服务：无账号、无云同步、无邮箱收集、无预订、无支付；仅使用 localStorage 并在界面醒目标注「仅保存在当前浏览器」。
- 不添加后端、服务端代码、API 路由、数据库、鉴权、表单提交、第三方 API 或统计分析；全站以纯静态文件运行。
- 不使用图库网站、占位图服务、外链图片、CDN 脚本、CDN 样式表或外部字体链接；仅使用下载到 public/images/ 的六张生成照片与代码绘制 SVG。
- 不加载商业字体或来自 Google / Adobe CDN 的字体；仅通过 Fontsource 自托管 Fraunces 与 Karla。
- 不向 dist/ 输出 source map 或 src/，dist/ 总大小不超过 20 MB，不使用绝对资源路径，不修改固定构建命令 npm run build。
- 不使用裸目录站内链接；单页保持为 index.html 搭配 ./index.html# 锚点。
- 不堆砌 SEO 元数据、Open Graph 标签、JSON-LD、sitemap 或堆砌关键词的标题；包含 [BRAND] 的简洁标题与 favicon 即足够。
- 不留死控件：每一个加号、勾选、移除、清空、关闭抽屉、切换标签与移动菜单都必须有真实本地响应；走马灯悬停暂停，全部动效遵循 prefers-reduced-motion。
- 在 1440x900 与 390x844 下严禁控制台报错、横向溢出或小于 44px 的点击目标。

---
— Prompt by VibeFather · https://vibefather.ai/t/city-tourism-guide-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
