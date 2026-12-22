> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 活动场地网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值；其余所有内容保持不变。

## 简介
为位于 [CITY] 的活动场地 [VENUE] 构建单页网站——以 [STYLE_NOTE] 著称，扩音宵禁时间为 [CURFEW]。整站核心在于直观展示空间实力：包含三个独立厅室及容量表、可交互式座位平面图（宴会/课桌/酒会三种模式实时重绘）、六图空间画廊、三档租赁套餐、纯客户端运行的档期查询表单、一位场地经理肖像（AI 生成的虚构人物）以及后勤保障信息条。单页结构为 index.html，包含区块锚点（#spaces、#plan、#gallery、#packages、#enquire）。全部交互在浏览器端运行，不向任何服务器提交数据。

- 目标受众：在周日下午筛选三处备选场地的新人与企业活动策划师。他们会逐项对比容纳人数、小时租金与满场实景照——而交互式平面图直接回答「我的 120 位宾客坐得下吗」。
- 核心目标：促成档期咨询。访客在十秒内即可看到布置妥帖的主厅与咨询 CTA；两分钟内即可切换平面图模式并确认宾客人数。
- 语气风格：东道主式的从容笃定：精确数字、温暖细节，杜绝婚庆行业的甜腻套话；顺带针对宵禁时间来一句冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 'motion/react' 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource-variable/jost (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。项目根目录放置单个 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。不得将 src/ 复制进 dist/。
  - 通过 PostCSS 集成 Tailwind 3.4，content 为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部颜色以短横线命名键加入 theme.extend.colors（gallerywhite、linen、card、charcoal、charcoal-deep、ink、stonegray、champagne、champagne-deep、rule、good），设置 fontFamily display ['Cormorant Garamond', 'Georgia', 'serif']、sans ['Jost Variable', 'system-ui', 'sans-serif']；将 borderRadius DEFAULT 设为 4px，并添加 maxWidth { container: '1240px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/cormorant-garamond/500.css'、'@fontsource/cormorant-garamond/600.css'、'@fontsource/cormorant-garamond/500-italic.css' 与 '@fontsource-variable/jost'；从入口文件导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（存放带类型的全部文案、容量、套餐、时间、规格与图片路径）；src/lib/brand.ts（venueSlug 为 [VENUE] 转小写并将连续非字母数字字符替换为 '-'，emailDomain 为去除连字符的 venueSlug + '.com'，phoneDigits 用于 tel: 链接）；src/lib/storage.ts（带 try/catch 保护的 localStorage 读写，键名以 venueSlug + ':' 为前缀）；src/lib/layouts.ts（layoutFor(spaceSlug, mode) → { tables, rows, capacity, dancefloor }——供 SVG 平面图使用的确定性排座计算逻辑）。
  - 状态管理：src/store/enquiry.ts 为轻量外部存储（useSyncExternalStore），保存 { space, mode, guests, window, type, name, email, sent } 并持久化至 localStorage 键 venueSlug + ':enquiry'。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx；Hero.tsx、Spaces.tsx（SpaceCard.tsx 内含 CapacityTable.tsx）、FloorPlan.tsx（ModeSwitch.tsx、PlanSVG.tsx、CapacityReadout.tsx）、Gallery.tsx（Lightbox.tsx）、Packages.tsx（TierCard.tsx）、ManagerNote.tsx、EnquiryForm.tsx（GuestsStepper.tsx、WindowChips.tsx、SentCard.tsx）、Logistics.tsx。src/pages/Home.tsx 组合上述组件。
  - FloorPlan 为手写内联 SVG：每个厅室均按比例绘制（主厅为带夹层线的长方仓房，画廊厅为 L 形，会客厅为小矩形）；切换模式时桌块平滑移动（Motion layout，400ms 滑动），CapacityReadout 动态计数至新容量；底部图例清晰标明 10 人圆桌宴会、课桌横排与鸡尾酒会圆桌组。
  - 首次构建前，使用 curl -L -o 按「素材」中列出的精确文件名将全部图片下载至 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」说明创建 public/favicon.svg。index.html 设置 lang en、<meta name='theme-color' content='#FAF8F4'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>、<title>[VENUE] — [CITY] 活动场地</title>。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张图片，总体积控制在 10 MB 以内。

## 变量
- [VENUE] — 场地名称（默认：「铸造礼堂」）。虚构的场地名称，用于字标、标题、页脚、邮箱（events@ + 去除连字符的 venueSlug + .com）及 localStorage 键名。严禁使用真实场地名。
- [CITY] — 所在城市（默认：「罗德岛州普罗维登斯」）。场地所在城市，用于标题、首屏、后勤指引与页脚。可使用真实城市，街道必须虚构。
- [STYLE_NOTE] — 风格特色（默认：「工业仓房采光与悠长晚宴」）。一句凝练短语，点出场地最受青睐的特质，驱动首屏导语与一项套餐说明。
- [CURFEW] — 扩音宵禁时间（默认：「午夜 12 点」）。扩音音乐截止时间（如「午夜 12 点」「晚 11 点」），用于后勤保障条与一句克制的冷幽默说明，保持简短。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/event-venue-website（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图片说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后直接替换内容而无需修改组件。

## 设计规范
### 色彩
- 画廊白 `#FAF8F4` — 全站主页面背景。
- 亚麻米 `#F0EBE1` — 交替区块背景（空间、套餐）、筹码与悬停填充。
- 卡片白 `#FFFFFF` — 空间卡片、套餐卡片、咨询面板与灯箱边框。
- 炭黑 `#2B2926` — 标题与正文主色、页脚背景及照片叠层（以 rgba(43,41,38,x) 形式使用）。
- 深炭黑 `#1E1C1A` — 悬停表面与首屏遮罩深色。
- 石岩灰 `#6E6A61` — 次要文字、图注、眉标与禁用状态。
- 香槟金 `#C2A265` — 唯一主强调色：主按钮、容量数字、选中模式、焦点环与平面图桌块填充。
- 深香槟 `#A3853F` — 悬停与按下状态。
- 细线砂 `#E2DCCF` — 1px 分割线、卡片边框、输入框边框与平面图网格线。
- 森林绿 `#3E8E6D` — 档期勾号、提交成功标记与后勤图标。

### 字体排印
- 展示字体：H1、H2、H3、厅室名称、容量数字与字标——画廊般优雅的 Cormorant Garamond：Cormorant Garamond (OFL)，字重 500/600
- 正文与界面字体：正文、眉标、按钮、表单与图注；容量与时长采用等宽数字：Jost (OFL)，字重 400/500/600

### 布局与动效
- 间距：采用 8px 基础单位。容器最大宽度 1240px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 108px、1024px 以下 80px、640px 以下 62px——让画廊式留白自然舒展。字号阶梯：H1 clamp(46px, 6.8vw, 88px) Cormorant 500、行高 1.04；H2 clamp(30px, 4vw, 50px) Cormorant 500；H3 22px Cormorant 600；容量数字 Cormorant 600 34px 香槟金等宽数字；导语 Jost 400 17.5px / 1.65 炭黑 88%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Jost 600 12px 大写 letter-spacing 0.2em 石岩灰；图注 13px 石岩灰。按钮：高 52px，Jost 600 13.5px 大写 letter-spacing 0.08em。主按钮：香槟金填充、炭黑文字。次按钮：1px 炭黑/40% 边框。输入框：高 50px，1px 细线砂边框，卡片白填充，聚焦时切换为香槟金边框。全站焦点环统一为 2px 香槟金外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、筹码与照片统一 4px——建筑般利落。仅胶囊标签、模式筹码与人数步进器使用 999px。
- 动效：缓动曲线：入场与画廊使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；平面图模式切换与表单切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。沉着从容。
- 动效：入场显现：包裹在 <Reveal> 中的模块从 opacity 0、translateY(12px) 起步，当 12% 进入视口时以 750ms --ease-out 落定（Motion whileInView，viewport once）；同级元素交错延迟 70ms。
- 动效：首屏：布置妥帖的主厅照片在 2400ms 内由 1.04 缩放至 1.0，同时遮罩提亮 4%；H1 上移 16px 并交错 140ms；承诺语下方绘出一条香槟金细线。
- 动效：平面图模式：圆桌与排座平滑滑向新位置（Motion layout，400ms --ease-io）；舞池/舞台色块交叉淡入淡出；CapacityReadout 在 450ms 内平滑计数至新人数；模式筹码在 150ms 内填充为香槟金。
- 动效：容量表：数字不做跳跃动画；行悬停时填充亚麻米并滑出一条 2px 香槟金细线。
- 动效：画廊：悬停时照片微放大至 1.03 且图注向上淡入；点击打开 Lightbox 灯箱（炭黑 88% 遮罩，支持键盘方向键与 Escape，关闭后焦点返回触发项）。
- 动效：档期咨询：人数步进器在数值变更时轻弹；档期筹码选中时填充香槟金；校验失败时轻晃 4px 并显示行内提示；提交后切换至 SentCard（320ms --ease-io）——代码绘制的香槟金「已入档」印章轻柔缩放显现，展示「谢谢你，[NAME]。」、「我们会在一天内回复真实可用档期。」、厅室/模式/人数回显，以及预填返回的「修改咨询信息」。持久化至 localStorage。
- 动效：链接：.link-draw 在悬停与 focus-visible 时于 280ms 内绘出 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 平面图模式瞬时切换，关闭全部缩放、计数与交错动画；所有元素以静止态呈现；保留颜色与边框悬停效果。在 index.css 中使用 CSS @media，并在组件内配合 Motion 的 useReducedMotion。
- 图像与视觉：六张风格统一的实景摄影，专为本模板制作：柔和自然光下的挑高工业仓房空间，呈空场或活动布场状态——餐桌铺设整齐、座椅排布有序，画面中无宾客、无正脸、无任何可读招牌或供应商商标。场地经理肖像为 AI 生成的虚构人物（四十多岁、身着亚麻西装的亲切东道主），供真实场地日后替换为自家经理照片。每张照片按「素材」指定的 object-position 使用 object-fit cover，4px 圆角、无阴影。图注采用 Jost 13px 石岩灰。代码绘制元素包括：favicon、交互平面图（厅室、餐桌、舞池、图例）、印章、筹码与容量表。图标仅使用 lucide-react，描边宽度 1.75。

## 页面与区块
### 活动场地（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[VENUE] = 铸造礼堂，[CITY] = 罗德岛州普罗维登斯，[STYLE_NOTE] = 工业仓房采光与悠长晚宴，[CURFEW] = 午夜 12 点）。将所有文案与数字集中存入 src/content.ts 并从中渲染。若任意变量变化，请同步改写首屏、三个厅室与容量、套餐、后勤指引与咨询文案，使之契合新场地且真实可信，同时保持相同结构与数量（3 个厅室 × 3 组容量、3 档套餐、4 项后勤、6 条画廊图注）。所有容量、套餐与场地事实均为虚构。基础信息：虚构地址「[CITY] 埃迪院 88 号」；电话 (401) 555-0161；活动开放周二至周日；扩音音乐至 [CURFEW]，原声不插电随时可行；后巷货门进场并配货运电梯；40 车位自有停车场外加路边泊位；无障碍平层入口与直达夹层的客梯。厅室清单（名称 · 面积 · 宴会/剧院/酒会容量 · 简介）：「主厅」——「4,800 平方英尺，22 英尺挑高」——「180 / 240 / 320」——「整栋仓房的核心：钢桁架、串灯与绵延整晚的长桌宴」；「画廊厅」——「2,300 平方英尺 L 形」——「80 / 110 / 150」——「通透明亮的转角采光厅，适合仪式与从容晨会」；「会客厅」——「900 平方英尺」——「30 / 40 / 60」——「餐前酒会、演职员休息厅或深夜余兴场」。三档套餐：「主厅裸场」——「$450/小时，4 小时起订」——「场地、桌椅与货运电梯一应俱全，其余由你自由发挥」；「半托管方案」——「$700/小时，5 小时起订」——「精选合作餐饮名录、当日统筹协调员与进撤场协助班组」；「全托管主理」——「$1,100/小时，6 小时起订」——「餐饮、吧台团队、花艺引荐、衣帽寄存，以及在问题被你察觉前就妥善化解的驻场负责人」。后勤信息：停车「建筑后方 40 车位停车场，晚 6 点后路边亦可停泊」；无障碍「平层无台阶入口、直达夹层电梯、无障碍洗手间」；进撤场「后巷卸货门、货运电梯、8 小时宽裕进撤场窗口」；声响规定「扩音设备开放至 [CURFEW]，原声乐器不限时——邻居签字同意过，那封信我们至今留着」。
   布局：n/a
   动效：n/a
2. **页眉** — 左侧字标「[VENUE]」（Cormorant 600 21px）上方配小行「活动场地 · [CITY]」（10px 大写石岩灰），链接至 ./index.html。右侧导航（Jost 500 13px 大写舒展字距）：「厅室空间」→ #spaces、「平面排座」→ #plan、「实景画廊」→ #gallery、「租赁套餐」→ #packages，以及小巧香槟金按钮「查询档期」→ #enquire。780px 以下仅显示字标与查询按钮。640px 以下隐藏副标且 CTA 保持单行（使用更短标签「咨询」或减小内边距）；首屏顶部按页眉高度留足上边距，确保眉标绝不被页眉遮压。
   布局：顶部吸顶，高度 72px，画廊白/95% 毛玻璃底配细线砂边框。
3. **首屏** — 全幅铺满 hall-set.webp（88svh，最小 600px），叠加柔和炭黑渐变。眉标（骨瓷白 75%）：「活动场地 · [CITY]」。双行 H1：「为一场」/「*悠长从容的欢聚留出空间。*」。导语（骨瓷白 85%，最大宽 520px）：「[VENUE] 拥有三间承载 [STYLE_NOTE] 的厅室——容量明明白白印在页上，平面图一键可切，档期咨询一日内必复。」主按钮「查询档期」→ #enquire，照片上的次按钮「查看平面图」→ #plan。底部炭黑/70% 信息条：「最多容纳 320 位宾客」·「配有货运电梯便捷进场」·「扩音开放至 [CURFEW]」。文案区下方叠加自左向右的炭黑渐变遮罩（或将遮罩提至约 55%），保证正文在明亮窗景前清晰可读；导语限制最大行宽，斜体下半句绝不与背景照片冲突。
   布局：照片 object-position 50% 55%；炭黑渐变 0.5→0.15→0.85；文案锚定于左下距底 116px 处。
4. **厅室空间** — 区块 id='spaces'。眉标「三处厅室」，H2「容量，一清二楚。」三张 SpaceCard（4:3 照片、名称、面积与挑高行、香槟金等宽数字排布的宴会/剧院/酒会容量表、一句话说明）依次呈现清单内容。收紧导语措辞（去掉生硬的悬停引导语）；每张厅室卡附带小链接「在平面图中查看此厅」，点击即切换至对应厅室的平面图；移动端改为轻触提示而非悬停提示。
   布局：亚麻米背景。三栏 24px 间距；容量行以细线分隔，排座模式标签使用小型大写样式。
5. **交互式平面图** — 区块 id='plan'。眉标「虚拟平面排座」，H2「120 位宾客坐得下吗？没问题——亲自看看。」FloorPlan 包含：厅室选择器（三枚筹码）、ModeSwitch（宴会圆桌 / 课桌排座 / 鸡尾酒会）、所选厅室的 PlanSVG（桌椅与酒会圆桌组平滑滑入新布局：10 人圆桌配舞池、带过道的课桌排、配吧台的鸡尾酒圆桌组），以及动态计数的 CapacityReadout（如「宴会模式：180 席 · 20×20 舞池」）；下方图例解释各类色块。附注：「平面图仅供规划参考；您的专属协调员会精确核对到每一张座椅。」
   布局：画廊白背景。平面图面板最大宽 980px，卡片白底配细线砂边框；厅室筹码在上、模式筹码在下；图例使用小型大写样式。
6. **实景画廊** — 区块 id='gallery'。眉标「布场与空景」，H2「三处厅室，六重视角。」六图拼接画廊配图注：hall-set.webp（复用）「主厅，140 人晚宴布场」；hall-empty.webp「同一座主厅，静待你的构想」；gallery-ceremony.webp「画廊厅，80 人日光仪式」；mezzanine.webp「夹层回廊，俯瞰全场」；parlor-bar.webp「会客厅，餐前鸡尾酒时光」；detail-trusses.webp「钢桁架、串灯与 [STYLE_NOTE]」。点击开启 Lightbox 灯箱。使用显式 grid-template-areas（或规整 3×2 网格）重构六图布局：每个网格单元填满、各行齐整，杜绝因竖图导致的空白缺口或孤立半行，有意识地平衡横竖构图。
   布局：亚麻米背景。3×2 拼接画廊 16px 间距（竖图按需跨行）；悬停时图注向上淡入。
7. **套餐与经理寄语** — 区块 id='packages'。眉标「租赁方案」，H2「三种方式包下这里。」TierCard（32px 香槟金 Cormorant 价格、起订时长行、4–5 项附香槟金勾号的包含内容）按清单呈现；中间档位以香槟金边框与「最受欢迎」筹码突出。旁侧为 ManagerNote：manager-wren.webp 肖像（3:4），图注「伦·奥卡福，场地经理——虚构东道主」，附语：「伦会亲自跟进每一份咨询——告诉她预计人数与活动氛围，她会直言推荐哪间厅最合适，以及是否值得加订夹层。」每档套餐增加一行「最适合」说明（或紧凑卡片高度），避免配置项与「查询档期」按钮之间出现约 200px 的空洞留白；三张卡片底部刻意对齐。
   布局：画廊白背景。三档套餐 24px 间距，中档微抬；经理寄语在桌面端占 4 栏并列其侧（1000px 以下堆叠）。
8. **档期咨询、后勤与页脚** — 区块 id='enquire'。眉标「查询档期」，H2「轻点三下，得到实在回复。」卡片白 EnquiryForm 包含：厅室筹码（三选一）、GuestsStepper（20–320 人）、WindowChips（「本月」/「未来 1–3 个月」/「先了解一下」）、活动类型下拉（婚礼 / 企业活动 / 生日庆典 / 其他）、姓名与邮箱；主按钮「发送档期咨询」，附注「仅保存于当前浏览器——真实页面将发信给伦，此处不会对外发送数据。」SentCard 确认卡：「已入档」印章、「谢谢你，[NAME]。」、「我们会在一天内回复真实可用档期——春季热门日期手慢无。」、厅室/人数回显与预填返回的「修改咨询信息」。LogisticsStrip：四项带森林绿图标的后勤保障。页脚（炭黑底配骨瓷白文字）：字标、「[CITY] 埃迪院 88 号」、(401) 555-0161 tel: 链接、events@ + emailDomain；底部行「© [VENUE]。所有容量皆以舒适入座为准，而非纸面极限。」使用自定义 lucide 箭头美化活动类型下拉框；增设一行实时回显（如「主厅 · 120 位宾客 · 宴会模式可容 180 人」）将表单与厅室数据紧密联动；表单与上方筹码在视觉上保持一体衔接。
   布局：咨询表单位于亚麻米区块（面板最大宽 640px）；后勤信息为下方细线界定的四列横排；页脚为三栏加底部版权行。

## 素材
- 图像：专为本设计制作的模板摄影图（可随模板免费再分发）。请用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/ea242f9a-b922-492b-a5cb-36c6905b9310/hall-set.webp → public/images/hall-set.webp（首屏、画廊；object-position 50% 55%；alt「摆满长餐桌并点亮串灯的主厅晚宴布场」）；https://media.vibefather.ai/assets/ea242f9a-b922-492b-a5cb-36c6905b9310/hall-empty.webp → public/images/hall-empty.webp（画廊；alt「拥有钢桁架与高大采光窗的空场主厅」）；https://media.vibefather.ai/assets/ea242f9a-b922-492b-a5cb-36c6905b9310/gallery-ceremony.webp → public/images/gallery-ceremony.webp（画廊、空间卡；alt「自然光中排好仪式座椅的画廊厅」）；https://media.vibefather.ai/assets/ea242f9a-b922-492b-a5cb-36c6905b9310/mezzanine.webp → public/images/mezzanine.webp（画廊；alt「俯瞰主厅的夹层回廊」）；https://media.vibefather.ai/assets/ea242f9a-b922-492b-a5cb-36c6905b9310/parlor-bar.webp → public/images/parlor-bar.webp（空间卡、画廊；alt「配有小吧台与休闲座椅的会客厅」）；https://media.vibefather.ai/assets/ea242f9a-b922-492b-a5cb-36c6905b9310/manager-wren.webp → public/images/manager-wren.webp（经理寄语；alt「虚构场地经理伦·奥卡福的肖像」）。共计六张图片。
- 图像：在项目根目录编写 ASSETS.md 表格，列明 path、source URL、author、license——每张照片占一行（source 为 'media.vibefather.ai, made for this template'，author 为 'VibeFather'，license 为 'Distributed with the template'），并补充 @fontsource/cormorant-garamond 与 @fontsource-variable/jost (OFL-1.1) 以及 lucide-react (ISC)。任意照片中不得出现宾客正脸——空间均为静景或布场实拍；经理肖像遵循人像规则，为 AI 生成的虚构人物；画面无可读招牌或供应商商标。
- 图标：仅使用 lucide-react：Users、LayoutGrid、Armchair、UtensilsCrossed、GlassWater、Car、Accessibility、Truck、Volume2、Check、Plus、Minus。描边宽度 1.75，尺寸 16–24px，继承文字颜色。平面图（厅室、桌椅、舞池、图例色块）、「已入档」印章、筹码与 favicon 均为代码绘制 SVG。public/favicon.svg：viewBox 0 0 32 32，32×32 rx 5 矩形填充 #2B2926，中央为香槟金（#C2A265）桁架与圆桌图形（两道交叉直线悬于小圆上方）。不使用其他 Logo：场地名始终以字体排印呈现。
- 字体：按配置说明安装 @fontsource/cormorant-garamond 与 @fontsource-variable/jost，并在 src/fonts.ts 中导入。Vite 会自动将 woff2 文件打包进 dist/。
- 图像：代码绘制内容包括交互式平面图（三厅室、宴会/课桌/酒会布局、舞池与吧台、图例）、印章、筹码、容量表与 favicon。除上述六张照片外不引入其他位图、插画或地图瓦片。

## 禁忌事项
- 严禁搭建后端、提交表单或请求任何 API：档期咨询仅保存在浏览器本地（localStorage）并如实告知；tel: 链接由纯数字电话号码生成。
- 本单页内全部链接均为锚点（./index.html#spaces、#plan、#gallery、#packages、#enquire）外加页脚 mailto 链接。
- 照片中不得出现宾客正脸或可辨识的真实活动——空间均为静景或雅致布场照；经理肖像为 AI 生成的虚构人物而非任何真实个人；不得出现供应商商标或可读招牌。
- 全部资源自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，图片下载至 public/images/。不使用任何 CDN <script> 或 <link> 标签、Google Fonts 或第三方分析统计。
- 生产构建需经压缩、不生成 source maps、不将 src/ 复制进 dist/，仅需单条命令 npm run build，且 dist/ 体积控制在 10 MB 以下。
- 严禁出现真实场地、餐饮商或设备租赁公司；容量与套餐均为虚构，且在厅室卡片、平面图与套餐间保持完全一致。
- 全站不出现具体日期或年份；档期筹码均为相对月份短语；站点绝不显示今日公历日期。
- 除可选的页脚署名链接外，站内任何位置不得提及 VibeFather 或其他真实品牌；全部文案均为原创自然表达。
- 严格尊重 prefers-reduced-motion：平面图模式瞬时切换，关闭缩放、数字跳动与交错显现；所有元素以静止态呈现；保留颜色与边框悬停效果。
- 页面须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；厅室/模式筹码、人数步进器、下拉选择与表单均须支持纯键盘操作并具备清晰焦点环。
- 文案保持专业克制、言之有据：杜绝 lorem 占位文，杜绝「梦幻魔力之日」式浮夸词；每项容量、时长与起订标准均集中维护于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/event-venue-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
