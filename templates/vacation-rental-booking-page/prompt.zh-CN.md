> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 度假屋预订页

请严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为位于 [REGION]、可住 [SLEEPS] 人、每晚 $[NIGHTLY] 起的独栋私密木屋 [BRAND] 构建一个单页直订网站。站点须具备真实直订页面的完整体验：带灯箱的实景图库、清晰分组的设施清单、展示每晚房价（平日/周末）并以删除线标出已订区间的双月可订日历、随日期/人数/周租优惠实时更新的价格明细、入住须知、带手绘小地图的虚构周边地标指南，以及在客户端生成预订编号确认的预订申请表单。全站仅单一页面 index.html，包含锚点区块（#cabin、#calendar、#rules、#area、#book）。一切完全在浏览器本地运行，不向任何服务器提交数据。

- 目标受众：28–55 岁计划周末或整周出行的家庭与好友小团体，会在大型平台与房东直订页之间比价。习惯手机优先浏览，对隐性平台费用敏感，厌恶虚假可订日历；他们渴望看到真实的每日房价、坦诚的入住规则与五分钟内走完的预订路径。
- 核心目标：在不收取平台手续费的前提下促成直订申请。十秒内让访客看到黄昏时的木屋全貌、可住人数与起订房价；两分钟内即可算出所选日期的准确总价。
- 语气风格：温暖而实在，宛如房东贴在冰箱门上的便签。短句为主，写明精确数字（英里、分钟、美元），杜绝「静谧栖居」「避世桃源」等陈词滥调，也不使用感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/bitter (OFL-1.1)、@fontsource-variable/work-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。项目根目录仅设一个 HTML 页面：index.html（入口为 src/main.tsx）。
  - vite.config.ts：配置 base './'、plugins [react()]、build { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。切勿将 src/ 复制进 dist/。
  - 通过 PostCSS 使用 Tailwind 3.4（tailwindcss + postcss + autoprefixer），content 为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」里的全部颜色以短横线键名（cream、bark、linen、card、timber、moss、pine、clay、rust、rule）加入 theme.extend.colors，并配置 fontFamily display ['Bitter', 'Georgia', 'serif']、sans ['Work Sans Variable', 'system-ui', 'sans-serif']。将 borderRadius DEFAULT 设为 12px，并添加 maxWidth { container: '1200px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/bitter/500.css'、'@fontsource/bitter/600.css' 与 '@fontsource-variable/work-sans'；在入口文件中引入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（强类型存放每一条文案、数字、设施、规则、周边点位、费用与图片路径）、src/lib/brand.ts（brandSlug = 将 [BRAND] 转小写并把连续非字母数字字符替换为 '-'，brandInitials = 各词首字母大写，emailDomain = 去除连字符的 brandSlug + '.com'）、src/lib/storage.ts（使用 try/catch 包裹的安全 localStorage 读写，键名前缀为 brandSlug + ':'）、src/lib/calendar.ts（monthGrid(year, month) 日期格；rate(date) = 周末（周五/周六）为 [NIGHTLY]+30，其余为 [NIGHTLY]；由固定虚构区间表生成的确定性已订区间，刷新后保持一致；quote(start, end, guests) → { nights, nightlySum, cleaning 95, serviceRate 0.12, weeklyDiscount 0.10（满 7 晚生效）, total }，全部金额按整美元计算）。
  - 状态管理：src/store/booking.ts 为轻量外部 store（useSyncExternalStore），保存 { start, end, guests, name, email, note, reference } 及 submitted 标志，并持久化至 localStorage 键 brandSlug + ':request'。在日历上选定起止日期即写入 store，表单与价格明细同步读取。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx；Hero.tsx、Gallery.tsx（Lightbox.tsx）、TheCabin.tsx（AmenityGroup.tsx）、CalendarSection.tsx（MonthView.tsx、DayCell.tsx、PriceBreakdown.tsx）、HouseRules.tsx、AreaGuide.tsx（MiniMap.tsx 内联 SVG、GuideSpot.tsx）、BookingForm.tsx（GuestsStepper.tsx、RequestCard.tsx）、FaqStrip.tsx。src/pages/Home.tsx 将它们与 Header 和 Footer 组合。
  - 首次构建前，使用 curl -L -o 按「素材」中给出的精确文件名将全部图片下载至 public/images/。构建过程本身不发起任何网络拉取。
  - 按「素材」说明编写 public/favicon.svg。index.html 设置 lang、`<meta name='theme-color' content='#F7F3E9'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>` 与 `<title>[BRAND] — [REGION] · 可住 [SLEEPS] 人</title>`。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 仅包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张图片，总体积控制在 10 MB 以内。

## 变量
- [BRAND] — 木屋名称（默认值：「铁杉谷木屋」）。虚构的物业名称，用于标题、首屏、页脚、邮箱（hello@ + 去连字符的 brandSlug + .com）、localStorage 键名与预订编号前缀（如 HH-4021）。绝不使用真实房源或短租品牌名。
- [REGION] — 所在地区（默认值：「卡茨基尔山区」）。木屋所在区域，用于首屏眉标、周边指南与页脚。地区名可为真实地理区域，但指南中的湖泊、步道与小镇均保持虚构。
- [SLEEPS] — 最多入住人数（默认值：「8」）。纯数字形式的最大接待人数，驱动首屏信息条、人数步进器上限与卧室床型说明（「三间卧室最多可住 [SLEEPS] 人」），建议保持在 2–10 之间。
- [NIGHTLY] — 平日基础每晚房价（默认值：「185」）。纯数字形式的平日基础房价（美元）。周末（周五/周六）按 +30 计算；连住 7 晚及以上享 9 折周租优惠；清洁费 95，服务费 12%。全部价格均由此数值派生。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/vacation-rental-booking-page（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图像说明。布局、色彩、字体和动效保持不变。
请将所有文案、图片路径和链接统一存放在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 奶油米白 `#F7F3E9` — 全站主页面背景。
- 树皮浅棕 `#EFE8D9` — 交替区块背景（木屋设施、周边指南），以及行与芯片的悬停底色。
- 卡片暖白 `#FDFBF5` — 卡片表面（日历面板、价格明细、入住须知、表单、图库图注）与输入框填充色。
- 原木深棕 `#4A3A2C` — 标题与正文文本、主描边按钮与图标颜色。
- 松针深绿 `#2E3B2E` — 页脚背景、照片暗角遮罩（rgba(46,59,46,x)）与深色日历顶栏。
- 苔藓橄榄 `#6E7F5E` — 辅助文字、眉标、图注、可订日期房价与周末价强调色。
- 陶土暖橙 `#B5652F` — 唯一主强调色：主按钮、选中日期填充、总价数字、焦点环与地图定位针。
- 深陶土棕 `#97521F` — 主按钮悬停色与选中日期区间的起止边缘。
- 铁锈红褐 `#8C4A3C` — 已订日期删除线色、规则警示图标与「起价」标注。
- 细线亚麻 `#DFD6C3` — 1px 发丝分隔线、卡片边框、输入框边框与日历网格线。

### 排版
- 展示字体：H1、H2、H3、木屋名称、总价、每日房价与字标：Bitter (OFL)，字重 500/600
- 正文与界面：正文、眉标、按钮、导航、表单字段、图注与全部金额运算（font-variant-numeric tabular-nums）：Work Sans (OFL)，字重 400/500/600

### 布局与动效
- 间距：采用 8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，栏间距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号层级：H1 clamp(44px, 6.4vw, 88px) Bitter 600、行高 1.02；H2 clamp(32px, 4.2vw, 54px) Bitter 600、行高 1.08；H3 24px Bitter 600；导语 Work Sans 400 18px/1.7 原木深棕 88%；正文 Work Sans 400 16px/1.7（最大行宽 64ch）；眉标 Work Sans 600 12px 全大写、字距 0.16em 苔藓橄榄，前接一条 24px × 2px 陶土暖橙短线并留 12px 间距；图注 Work Sans 400 13px 苔藓橄榄。按钮高 50px，左右内边距 26px，Work Sans 600 14px、字距 0.04em；主按钮陶土暖橙底配卡片暖白字，次按钮 1px 原木深棕描边配原木深棕字；小号按钮高 38px。输入框高 50px，1px 细线亚麻边框、卡片暖白底、16px Work Sans，聚焦时边框变陶土暖橙。全局焦点环：2px 陶土暖橙轮廓线配 3px 偏移。
- 圆角：卡片、输入框、芯片、照片、日历面板与预订确认卡统一使用 12px。仅胶囊标签、人数步进按钮与地图定位针使用 999px。
- 动效：缓动曲线：显现与日历过渡采用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；月份切换与表单切换采用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。全站不使用弹性回弹。
- 动效：显现动效：由 <Reveal> 包裹的区块从不透明度 0、translateY(16px) 起步，露出 15% 时（Motion whileInView，viewport once）以 700ms --ease-out 平缓就位，同级元素通过 index 属性交错 80ms。
- 动效：首屏照片：加载时在 2400ms 内以 --ease-out 从 1.06 缩放至 1.0；随页面滚动平移 0% 至 10%（Motion useScroll，offset ['start start', 'end start']），同时标题块渐隐至 0.3。H1 从 translateY(24px) 以 140ms 交错升起。「每晚 $[NIGHTLY] 起」最后滑入并伴随一条 2px 细下划线绘制。
- 动效：图库：悬停时照片上移 6px 且图注条略微加深；点击打开灯箱（82% 不透明度松针深绿遮罩、图片最高 82vh、卡片暖白图注、X 关闭、方向键与 Escape 导航），伴随 240ms 淡入与 8px 缩放落定。
- 动效：日历：切换月份时在 280ms 内以 --ease-io 水平滑动 24px（AnimatePresence mode 'wait'）。悬停日期格时房价数字上浮 2px。选定入住日填充陶土暖橙；选定退房日后以 15% 不透明度的陶土暖橙圆角色带串联整段区间；点击已订日期格以 4px 横向微颤拒绝选中。价格明细逐行重绘（每行上移 8px 淡入、交错 60ms），总价在 500ms 内滚动计数至新数值。
- 动效：价格明细：当入住晚数达到 7 晚时，周租优惠行显现并绘制一枚苔藓橄榄勾选图标。
- 动效：入住须知：每条规则显现时伴随其图标一次性描边绘制（stroke-dashoffset），彼此交错 80ms。
- 动效：手绘小地图：进入视口时道路线条在 800ms 内绘制完成，随后定位针轻柔落下，周边点位以 100ms 交错弹出。
- 动效：预订表单：人数步进器数字变化时在 240ms 内轻度脉动 1.0→1.15→1.0；提交后表单滑出、RequestCard 以 320ms --ease-io 上浮 16px 滑入；预订编号（brandInitials + '-' + 四位数字）在 700ms 内逐字键入显现。
- 动效：顶部栏：位于首屏上方时透明并配卡片暖白文字；滚动超过 40px 后在 250ms 内过渡为 94% 不透明度奶油米白、backdrop-filter blur(10px)、原木深棕文字与 1px 细线亚麻底边；右侧始终保留小巧的陶土暖橙「立即预订」→ #book 按钮。
- 动效：链接：.link-draw 在悬停与 focus-visible 时，于 300ms 内将一条 1px currentColor 下划线宽度从 0% 延展至 100%。
- 动效：prefers-reduced-motion: reduce — 禁用首屏缩放与视差、H1 上浮、小地图描边、数字滚动、逐字键入、拒绝微颤与滑动切换（直接呈现静止态）；保留颜色与边框悬停反馈。在 index.css 使用 CSS @media 并在组件中结合 Motion 的 useReducedMotion。
- 视觉图像：仅采用真实纪实风格摄影，温润木质氛围，全部六张照片专为本模板以统一风格制作：黄昏提灯暖光与清晨薄雾、原木与苔藓色调、纪实编辑质感与细腻颗粒。画面中绝不出现人物——仅呈现外景、室内空间、门廊与湖畔码头，无任何可读文字或徽标。每张照片均采用 object-fit cover 及「素材」中指定的 object-position、12px 圆角、无阴影；落在奶油米白底上的照片配 1px 细线亚麻描边。照片下方配 Work Sans 13px 苔藓橄榄图注。代码绘制元素：favicon、纯文字字标、手绘小地图、价格胶囊、勾选圆圈与分隔线。图标仅使用 lucide-react，描边宽度统一为 1.5。

## 页面与区块
### 度假木屋预订页（`index.html`）
1. **内容文件与文案规范** — 下文所有文案均基于默认值编写（[BRAND] = 铁杉谷木屋，[REGION] = 卡茨基尔山区，[SLEEPS] = 8，[NIGHTLY] = 185）。将每一段文字、数值与列表都放入 src/content.ts 并从中渲染。若任意变量值发生变更，请同步重写全部标题、设施、规则、周边点位、费用说明与常见问题，使其贴合新房源且真实可信，同时保持相同的结构与条目数量（4 组各 4 项设施、6 条规则、5 处周边点位、5 条常见问题）。所有地点与数字均为虚构。贯穿全站的房源事实：最多可住 [SLEEPS] 人（三间卧室：两间大床房、一间四人高低铺房）；两间卫浴；柴火炉与踢脚线电暖；高速卫星 Wi-Fi；地址「空谷路尽头，[REGION]」；下午 4 点入住、上午 11 点退房；欢迎携带狗狗（最多两只，不上沙发——虽然它们从不听话）；谢绝派对、室内禁烟；晚 10 点至早 8 点保持安静；免费提供木柴；房价：平日每晚 $[NIGHTLY]、周末（周五/周六）$[NIGHTLY]+30、连住 7 晚及以上 9 折、清洁费 $95、服务费 12%；示例已订区间（虚构且稳定）：当月与次月的 1–4 日和 15–18 日，外加来自固定种子列表的两个周末区间。
   布局：不适用
   动效：不适用
2. **顶部导航栏** — 左侧为字标「[BRAND]」（Bitter 600 19px），下方副行「独栋木屋 · [REGION]」（Work Sans 600 10px 全大写、字距 0.2em），链接至 ./index.html。右侧导航（Work Sans 500 14px）：「木屋设施」→ #cabin、「房态与价格」→ #calendar、「入住须知」→ #rules、「周边指南」→ #area，以及小巧的陶土暖橙「立即预订」→ #book 按钮。
   布局：顶部固定，高 76px，与主容器对齐，首屏上透明、滚动超过 40px 后转为实底。820px 以下隐藏导航项，仅保留字标与「立即预订」。
3. **首屏** — 全出血照片 hero-cabin.webp。眉标（卡片暖白）：「独栋木屋 · [REGION]」。两行 H1 标题：「置身林间，*信号满格。*」导语（88% 不透明度卡片暖白，最大宽度 560px）：「土路尽头的一栋原木小屋：可住 [SLEEPS] 人、三间卧室、一只爱噼啪作响的柴火炉，想要烟火气时开车二十分钟就能进镇。」首屏底部信息条（90% 不透明度卡片暖白底配发丝边框）：「可住 [SLEEPS] 人」·「2–7 晚起订」·「宠物友好」·「每晚 $[NIGHTLY] 起」（起价以陶土暖橙标注），各项以圆点分隔。移动端信息条自然折行：「每晚 $185 起」独占一行且不被截断，「2–7 晚起订」与「宠物友好」顺延至下方。
   布局：高 92svh、最低 640px。照片 object-position 50% 58%。遮罩为 linear-gradient(180deg, rgba(46,59,46,0.40) 0%, rgba(46,59,46,0.06) 40%, rgba(46,59,46,0.85) 100%)。文案锚定于左下角，距信息条上方 120px。信息条绝对定位于底部 24px、与容器对齐、高 56px、12px 圆角并带背景模糊。
4. **实景图库** — 区块眉标「先睹为快」，H2 标题「六张实拍，没有广角滤镜。」六张照片拼贴及图注：hero-cabin.webp（复用）「黄昏时分，从篝火圈回望木屋」；living-fire.webp「屋里的暖意大多靠这只柴火炉」；kitchen-pine.webp「松木台面，配顺手的厨刀」；loft-bed.webp「高低铺卧室可睡四人」；porch-morning.webp「山谷晨雾漫过门廊」；lake-dock.webp「空谷湖木栈道，出门十分钟即达」。点击任意照片打开支持键盘导航的灯箱。以精心编排的 12 列网格布局：一张跨 8 列的大图搭配 2×2 或 3 列等宽行（每张 4 列），无空白缺格、无多余细线，六张照片全部完整展示，每格在奶油米白底上配 1px 细线亚麻边框并具备悬停上移 6px 效果。
   布局：奶油米白背景。6 列拼贴排布：第 1 与第 4 项跨两行（3:4 比例），其余为 4:3 比例；间距 12px、圆角 12px。900px 以下改为 2 列 4:3 网格。
5. **木屋设施** — 区块 id='cabin'。眉标「木屋详情」，H2 标题「屋里究竟有什么。」导语：「三间卧室最多可住 [SLEEPS] 人——两间大床房，外加一间孩子们会抢着睡的高低铺房。两间卫浴、一间名副其实的玄关换鞋室，以及 1,400 平方英尺的原木空间。」四组卡片暖白面板配 Lucide 图标：「舒适起居」— Flame「柴火炉，含足量木柴」、Thermostat「每个房间均配踢脚线电暖」、Wifi「高速卫星 Wi-Fi，视频会议无压力」、Armchair「真的会让人读着书睡着的阅读椅」；「厨房装备」— UtensilsCrossed「燃气灶、锋利厨刀与铸铁锅」、Refrigerator「双门大冰箱与卧式冰柜」、Coffee「手冲咖啡套装与一台声音洪亮的磨豆机」、Dishwasher「洗碗机（真机器，不是指房客）」；「户外空间」— Trees「八英亩林地与一片开阔谷地」、FlameKindling「围炉篝火圈配阿迪朗达克木椅」、Dog「半英亩围栏草坪供狗狗撒欢」、CarPort「可停三辆车，冬季有人清雪」；「实用细节」— WashingMachine「洗衣机与烘干机」、FirstAid「急救箱与马桶搋子，都放在一眼找到的地方」、KeyRound「密码锁自助入住，无需交接钥匙」、Phone「手机信号一格，刚好清净」。
   布局：树皮浅棕背景。2×2 卡片网格（间距 24px），每组为 4 行图标清单（图标置于 40px 奶油米白圆角方块内，文字为 Work Sans 15px）。900px 以下纵向堆叠。
6. **房态日历与价格明细** — 区块 id='calendar'。眉标「房态与价格」，H2 标题「每一天都明码标价。」左侧为双月日历面板（桌面端并排展示当月与次月，移动端支持左右切换）——每个日期格下方标注当晚房价（Work Sans 12px tabular-nums，周末价以苔藓橄榄加粗），已订区间用铁锈红褐删除线划去并附「已预留」提示，过往日期置灰；先点选入住日、再点选退房日即绘制入住区间；左右箭头翻月。日历下方图例：「周末价 $[NIGHTLY]+30」苔藓橄榄点、「已预留」铁锈红褐删除线、「已选」陶土暖橙填充。右侧为吸顶 PriceBreakdown 卡片：实时更新明细行「3 晚 × $185 — $555」、「清洁费 — $95」、「服务费（12%）— $78」，满 7 晚时才出现优惠行「周租优惠（7 晚及以上）— −$74」，分隔线下方为「总计 — $654」（Bitter 600 34px 陶土暖橙）与「按 6 位房客计算」说明；未选日期时的空状态提示「请在左侧日历挑选日期」并配指向左侧的箭头。明细卡片下方附注：「此处展示的房价、费用与已订时段均为演示示例数据」。
   布局：奶油米白背景。日历面板占 7 列，落在带 1px 细线亚麻边框、24px 内边距的卡片暖白面板上；价格明细占 4 列并右偏 1 列，距顶部 100px 吸顶。月历为 7 列网格配 1px 细线亚麻网格线，桌面端日期格高 64px。1024px 以下改为上下堆叠，取消明细吸顶。
7. **入住须知** — 区块 id='rules'。眉标「入住须知」，H2 标题「简明几条约定。」六条规则卡片（图标、主规则一行、补充说明一行）：Clock「下午 4 点入住 / 上午 11 点退房」—「入住当天上午会以短信发送门锁密码。」；Dog「欢迎狗狗：最多两只，不上沙发」—「规矩立在这里，但它们照旧会跳上去，我们也早已看开。」；Volume2「晚 10 点至早 8 点保持安静」—「我们的邻居真是猫头鹰，字面意义上的。」；Cigarette「室内禁止吸烟」—「门廊备有铁皮烟灰缸，仅限户外吸烟。」；Users「最多入住 [SLEEPS] 人，谢绝派对」—「[SLEEPS] 位好友共进晚餐再好不过，六十人的三十岁派对山谷可受不住。」；Trash2「垃圾投进防熊垃圾箱」—「箱盖带有卡扣，黑熊们对垃圾袋很有想法。」
   布局：树皮浅棕背景。采用 2×3 卡片网格（间距 24px），每张为带 1px 细线亚麻边框、20px 内边距的卡片暖白面板：规则标题 Work Sans 600 16px 原木深棕，补充说明 14px 苔藓橄榄。860px 以下纵向堆叠。
8. **周边指南** — 区块 id='area'。眉标「周边去处」，H2 标题「四面八方，都在二十分钟车程内。」左侧为 MiniMap（内联 SVG：蜿蜒通向木屋定位针的空谷路、西北侧湖泊轮廓、东南侧小镇路网、东侧虚线步道与指北箭头；使用细线亚麻线条、松针深绿填充与陶土暖橙定位针）。右侧为五个 GuideSpot（地名 Bitter 20px、说明 Work Sans 15px、车程胶囊）：「空谷湖」—「游泳、划独木舟，或者单纯坐在木栈道上发呆。」—「10 分钟」；「蕨类环线步道」—「三英里平缓山径，趁第二杯咖啡前走完刚好。」—「5 分钟」；「髓石杂货铺」—「土鸡蛋、鱼饵、好面包，还有一只脾气古怪的店猫。」—「12 分钟」；「青石小馆」—「全天供应早餐，点不点招牌薯饼是一道难题。」—「18 分钟」；「唐森镇」—「农夫市集摊、精酿酒馆，还有一家你不知怎的会去两次的五金店。」—「20 分钟」。
   布局：奶油米白背景。地图占 5 列落在卡片暖白上；周边点位占 6 列右偏 1 列，以列表呈现并用发丝线分隔。900px 以下上下堆叠，地图居前。
9. **预订申请表单** — 区块 id='book'。眉标「提交预订」，H2 标题「申请你的入住日期。」单张卡片暖白面板内含：同步自日历的日期展示行（「周五 3 日 – 周一 6 日」或带跳转至 #calendar 链接的「前往日历选择日期」）；1–[SLEEPS] 人数步进器 GuestsStepper；姓名输入框；邮箱输入框；备注文本域（占位提示「还有什么需要告诉我们的——带狗、带娃还是晚间聚餐计划？」）；主按钮「发送预订申请」；底部说明「此处不会产生任何扣款——本演示仅将申请保存在你的浏览器中，正式页面会将其以邮件发送给房东。」提交通过（需选定日期、姓名与有效邮箱）后切换为 RequestCard：「申请已提交」勾选圆圈（苔藓橄榄色描边绘制）、逐字键入显现「预订编号 [HH-4021]」、摘要行（日期 · 人数 · 估算总价）、「我们通常在一天内回复——多数时候不到一小时」以及返回预填表单的「修改申请」按钮。全部状态持久化于 localStorage。
   布局：奶油米白背景配顶部树皮浅棕色带。面板最大宽度 640px、内边距 32px、1px 细线亚麻边框。RequestCard 以 320ms 滑动切换入场。480px 以下内边距缩至 20px。
10. **常见问题与页脚** — 常见问题：页脚上方排布五条紧凑手风琴问答：「通往木屋的路会清雪吗？」—「会的——空谷路由镇里清雪，屋前车道由我们负责，上午 9 点前清理完毕。」；「需要四驱车吗？」—「车道是碎石路面，平常任何车型都能开；遇上暴风雪另当别论，届时我们会提前告知。」；「Wi-Fi 够远程办公吗？」—「开视频会议没问题，批量下载整张互联网就不行了。毕竟是卫星网络，天气也会有脾气。」；「可以提前入住吗？」—「只要前后房态允许，下午 1 点免费提前入住，当天上午发消息确认即可。」；「退订政策怎么算？」—「入住前 14 天全额退款，7 天内退还一半——演示页把话说在前面，免得你到处猜测。」页脚（松针深绿背景）：字标、「独栋木屋 · [REGION]」、hello@ + emailDomain、锚点链接「木屋设施 / 房态日历 / 入住须知 / 周边指南 / 立即预订」，以及底部一行「© [BRAND]。房东亲手搭建，房东亲手打扫」。
   布局：常见问题置于奶油米白底的 720px 容器内；页脚上下内边距 72px、4 列排布，底部声明位于发丝分隔线下方。

## 素材
- 图像：专为本模板制作的实景摄影（可随模板自由分发）。请用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/eb6490c4-e224-4b05-a360-faec81890dba/hero-cabin.webp → public/images/hero-cabin.webp（首屏、图库 1；object-position 50% 58%；alt「黄昏时分深色树林中亮着暖灯的一栋原木小屋」）；https://media.vibefather.ai/assets/eb6490c4-e224-4b05-a360-faec81890dba/living-fire.webp → public/images/living-fire.webp（图库；alt「点着柴火炉、摆有羊毛沙发与整齐木柴的木屋客厅」）；https://media.vibefather.ai/assets/eb6490c4-e224-4b05-a360-faec81890dba/kitchen-pine.webp → public/images/kitchen-pine.webp（图库；alt「配有松木台面、铸铁锅与燃气灶的木屋厨房」）；https://media.vibefather.ai/assets/eb6490c4-e224-4b05-a360-faec81890dba/loft-bed.webp → public/images/loft-bed.webp（图库；alt「铺有四张带被褥床位的木饰面高低铺卧室」）；https://media.vibefather.ai/assets/eb6490c4-e224-4b05-a360-faec81890dba/porch-morning.webp → public/images/porch-morning.webp（图库；alt「清晨薄雾中摆着两把摇椅的带顶木门廊」）；https://media.vibefather.ai/assets/eb6490c4-e224-4b05-a360-faec81890dba/lake-dock.webp → public/images/lake-dock.webp（图库；alt「黄昏时分伸向平静湖面的木栈道」）。共计六个文件。
- 图像：在项目根目录编写 ASSETS.md，包含字段为路径、来源 URL、作者、许可证的表格——六张照片各占一行（来源「media.vibefather.ai，专为本模板制作」、作者「VibeFather」、许可证「随本模板分发」），另加 @fontsource/bitter 与 @fontsource-variable/work-sans (OFL-1.1) 及 lucide-react (ISC) 对应行。绝不使用图库网站（Unsplash、Pexels、Pixabay）或含有人物与可读品牌的图片替换这些照片。
- 图标：仅使用 lucide-react：Flame、FlameKindling、Thermostat、Wifi、Armchair、UtensilsCrossed、Refrigerator、Coffee、Dishwasher、Trees、Dog、CarPort、WashingMachine、FirstAid、KeyRound、Phone、Clock、Volume2、Cigarette、Users、Trash2、CalendarDays、ChevronLeft、ChevronRight、X、Check、ArrowRight、MapPin。统一描边宽度 1.5、尺寸 16–24px、颜色继承。手写 public/favicon.svg：viewBox 0 0 32 32，32×32 圆角 rx 8 的 #2E3B2E 矩形底，内部为卡片暖白（#FDFBF5）小屋图形（三角屋顶 + 方形屋身）配陶土暖橙（#B5652F）小窗圆点。不再绘制其他徽标：木屋名称始终以纯文字排印呈现。
- 字体：按项目配置说明安装 @fontsource/bitter 与 @fontsource-variable/work-sans 并在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包进 dist/。
- 图像：代码绘制元素包括手绘小地图（道路、湖泊、小镇路网、步道、定位针）、价格胶囊、图例圆点、勾选圆圈、日期格状态与 favicon。不再添加其他位图、插画或地图瓦片。

## 禁忌事项
- 无后端、无表单提交接口、无任何 API 请求：日历选期、价格明细与预订申请仅存在于浏览器本地（localStorage）；不扣费也不外发任何信息，并在表单中明确说明。
- 本单页内的全部链接均为页内锚点（./index.html#cabin、#calendar、#rules、#area、#book）。
- 全部资源自托管：字体通过 Fontsource，图标使用 npm 包或内联 SVG，图片下载至 public/images/。禁用 CDN `<script>` 或 `<link>` 标签、禁用 Google Fonts、禁用统计分析。
- 生产构建产物须压缩混淆、无 source map、不将 src/ 复制进 dist/，单条命令 npm run build 即可完成，且 dist/ 总大小小于 10 MB。
- 严禁出现真实房源、第三方短租平台或其徽章；严禁使用含有人物、人脸或手部的照片；任何画面中不得出现可读文字或徽标；湖泊、步道、杂货铺与小镇均保持虚构。
- 日历展示的每日房价与已订时段均为清晰标注的示例数据；不映射任何真实房源日历，且页面绝不显示「今天」的日期（月视图从当前月起展示，但绝不高亮当日）。
- 除可选页脚署名链接外，严禁在站点内提及 VibeFather 或任何其他品牌；所有文案均为原创简体中文。
- 全局遵循 prefers-reduced-motion：禁用视差、描边绘制、数字滚动、逐字键入、错误微颤与滑动过渡，仅保留颜色与边框悬停效果。
- 站点须在 1440×900 桌面端与 390×844 移动端下零控制台错误运行；日历与表单须完整支持纯键盘操作，每个交互元素均具备清晰的焦点环。
- 保持文案具体实在：杜绝 lorem 假文与「静谧避世桃源」式陈词滥调；每一项房价、费用、距离与车程均须来自 src/content.ts。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/vacation-rental-booking-page · CC BY-NC 4.0（非商业用途；商业用途需 VibeFather Pro 许可） · 申请移除：https://vibefather.ai/takedown
