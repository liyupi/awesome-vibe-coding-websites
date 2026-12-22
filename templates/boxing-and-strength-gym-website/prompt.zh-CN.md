> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 拳击与力量健身房网站

请严格按照以下描述构建本网站。将 [VARIABLES] 替换为你自己的内容；其余所有设计、结构与交互保持不变。

## 简介
为位于 [CITY]、面向 [AUDIENCE] 教授 [DISCIPLINE] 的精品拳馆 [BRAND] 打造的双页网站。整体视觉硬朗粗粝、富有力量感：近黑底色与混凝土灰搭配单一血橙信号强调色、巨幅窄体全大写展示标题、带有颗粒感与双色调调色的沙袋/拳套/战绳/拳台与壶铃实景摄影（绝不出现人脸），以及斜纹警示胶带分隔带。第 1 页（index.html）为纵深单页结构：首屏、课程类型、今日开课条、带月卡 / 10 次课包切换的会员定价、字母徽章教练团队、训练成果与会员感言、带表单校验与页内票据确认态的免费体验课预约表单、新手 FAQ 以及到访指南带。第 2 页（timetable.html）为支持筛选的周课表（桌面端按星期 × 时段矩阵呈现，移动端切换为日期标签列表）并配有右侧滑入式课程详情抽屉。全站纯静态前端实现。

- 目标受众：[CITY] 对拳击充满好奇但又不敢轻易走进格斗拳馆的 [AUDIENCE]，以及用手机随时查看今晚课程的在籍会员。他们最关心每节课的训练内容、是否适合自身水平、具体收费以及如何免费试训。
- 核心目标：把心怀顾虑的访客转化为已预约的免费体验课学员。首屏、课程卡片、课表详情抽屉与定价方案全部导向免费试训表单；FAQ 与教练卡片打消受伤或不合群的担忧。次要目标：让周课表成为会员按课程类型与难度等级查找课程的最快入口。
- 语调风格：硬核外表下藏着简短、直接而温暖的口吻，宛如一位靠谱的教练：全大写祈使句标题、平实干脆的正文短句、实在的具体数字（时间、价格、公斤数、满员人数），不用浮夸广告词、不搞格斗叫嚣、不用感叹号，绝不嘲笑新手。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/anton (OFL-1.1)、@fontsource-variable/archivo (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 搭配 react-ts 模板初始化项目。项目根目录包含两个真实 HTML 页面：index.html（入口 src/main-home.tsx）与 timetable.html（入口 src/main-timetable.tsx）。不引入路由库。
  - vite.config.ts：base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), timetable: resolve(__dirname, 'timetable.html') } } }。切勿将 src/ 复制进 dist/。
  - 通过 PostCSS 运行 Tailwind 3.4（tailwindcss + postcss + autoprefixer），content 为 ['./index.html', './timetable.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 的 theme.extend.colors 中使用短横线小写键名添加全部「设计规范」色彩（ink、coal、concrete、slab、dust、chalk、signal、signal-deep），fontFamily 设为 display ['Anton', 'Impact', 'sans-serif']、sans ['Archivo Variable', 'system-ui', 'sans-serif']、mono ['JetBrains Mono', 'ui-monospace', 'monospace']。将 borderRadius DEFAULT 设为 0。
  - 在 src/fonts.ts 中引入 '@fontsource/anton/400.css'、'@fontsource-variable/archivo'、'@fontsource/jetbrains-mono/400.css' 和 '@fontsource/jetbrains-mono/500.css'；在两个入口文件中引入 src/fonts.ts 和 src/index.css。
  - src/index.css 存放 Tailwind 层、缓动曲线自定义属性（--ease-cut、--ease-out）、.duo/.grain/.tape/.reveal-cut 工具类、跑马灯关键帧动画及 prefers-reduced-motion 覆盖规则。
  - 文件结构：src/content.ts（全部文案与数据）、src/lib/schedule.ts、src/lib/useCountUp.ts、src/lib/useQueryState.ts（通过 replaceState 读写 URL 查询参数）、src/lib/useOpenNow.ts、src/lib/validate.ts（体验课表单校验规则）。
  - 组件位于 src/components/：Header.tsx、MobileMenu.tsx、SectionHead.tsx、Mask.tsx（标题行遮罩）、Reveal.tsx、DuoPhoto.tsx（img + .duo + .grain 容器并含 alt）、Tape.tsx、Marquee.tsx、Hero.tsx、ClassCards.tsx、Intensity.tsx、TodayStrip.tsx、Pricing.tsx、PlanCard.tsx、Coaches.tsx、Monogram.tsx、Results.tsx、TrialForm.tsx、TrialTicket.tsx、Faq.tsx、Visit.tsx、BlockMap.tsx（内联 SVG）、Footer.tsx、timetable/（Masthead.tsx、FilterBar.tsx、WeekGrid.tsx、DayList.tsx、ClassDrawer.tsx、Rules.tsx）。src/pages/Home.tsx 与 src/pages/Timetable.tsx 负责组合渲染；体验课表单读取 ?class 与 ?plan，周课表页面读取 ?type、?level 与 ?class。
  - 首次构建前，使用 curl -L -o 将「素材」中列出的全部图片按给定精确文件名下载至 public/images/。构建过程本身绝不发起任何网络请求。
  - public/favicon.svg 按「素材」所述手写绘制。两个 HTML 文件均设 lang zh-CN（或按站点语言设 en）、<meta name='theme-color' content='#0C0C0B'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>。标题：index.html '<title>[BRAND] — [CITY][DISCIPLINE]</title>'，timetable.html '<title>周课表 — [BRAND]</title>'。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 内仅包含 index.html、timetable.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与八张图片。体积控制在 8 MB 以内。

## 变量
- [BRAND] — 拳馆名称（默认："灰砖拳击俱乐部"）。虚构拳馆名，2–4 个词。以 Anton 大写作为字标（页眉、页脚、标题）；英文名首两词首字母构成预约参考号前缀（CB-）。
- [DISCIPLINE] — 馆内教授的训练项目（默认："拳击与力量训练"）。驱动首屏、六大课程类型及简介、教练专长、跑马灯、训练成果、会员感言及 FAQ 回答。若更换项目（如泰拳、自由搏击、摔跤、壶铃竞技），请全部重写并保持六大课程类型与每周 34 节课的结构。
- [CITY] — 所在城市（默认："加州奥克兰"）。用于首屏眉标与导语、到访区块、页脚及页面标题。请同步改写地址、电话格式、货币单位与时区；街道名称保持虚构。
- [AUDIENCE] — 训练人群定位（默认："工作繁忙的成年人，从零基础新手到业余拳手"）。塑造首屏导语、体验课表单安抚文案、会员感言（职业与年龄背景）及 FAQ。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/boxing-and-strength-gym-website 的小型 "Template by VibeFather" 署名链接（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语调和结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持原样。
将所有文案、图片路径和链接集中在一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 焦墨黑 `#0C0C0B` — 页面底色、滚动后的导航栏底色、抽屉与表单卡片背景、信号橙表面上的文字颜色。
- 煤灰黑 `#151513` — 交替区块背景（跑马灯、定价、到访区块、馆规）、卡片背景、输入框底色及已满员课程底色。
- 混凝土灰 `#232320` — 抬升面板底色：今日开课条、体验课区块、课表课程格子、字母徽章块与街区地图块。
- 石板灰 `#36352F` — 所有 1px 边框与分割线、空强度格、容量条轨道及虚线空单元格。
- 灰尘灰 `#8E8B82` — 弱化文字：辅助标签、图注、课表格子中的教练姓名、小字说明及「已满」状态。
- 粉笔白 `#EDEAE3` — 主文字与大标题；正文采用 80% 透明度的粉笔白。
- 信号橙 `#FF4F1F` — 全站唯一强调色（血橙）：主按钮、激活胶囊与标签页、双行标题的第二行、强度条、警示胶带斜纹、错误提示、焦点环及今日标记。
- 深信号橙 `#D63A0F` — 信号橙按钮与胶囊的悬停及按压状态。

### 字体排版
- 展示字体：H1、H2、H3、字标、价格、计数器、字母徽章、课程时间、卡片课程名（'Anton' 字体，英文始终大写）：Anton (OFL)，字重 400
- 正文字体：正文、导航、按钮、胶囊、表单输入框、FAQ、感言（'Archivo Variable' 字体；按钮与胶囊字重 600–700，大写且字距 0.06em）：Archivo (OFL)，字重 400/500/600/700
- 等宽字体：眉标、区块序号、数据标签、余位与满员标签、单课折算价格、预约编号、营业时间表（'JetBrains Mono' 字体，大写，字距 0.1em）：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：8px 基准网格单位。容器最大宽度 1360px 居中，左右内边距桌面端 40px、平板 24px、640px 以下 20px。12 列网格，间距 24px。区块上下内边距桌面端 128px，768px 以下 88px。首页每个区块统一采用 SectionHead：通栏 1px 石板灰横线，下方 20px 为等宽序号（'01'，JetBrains Mono 500 13px，信号橙）、紧邻等宽标签（'课程体系'，13px，字距 0.16em，70% 粉笔白）及可选的右对齐等宽计数；H2 顶部外边距 40px。字号梯度：H1 Anton clamp(76px, 13.5vw, 212px) 行高 0.86；H2 Anton clamp(52px, 7.4vw, 120px) 行高 0.9，每个 H2 均为两行且第二行为信号橙；H3 Anton 40px 行高 1；正文 Archivo 400 17px/1.6（768px 以下 16px），最大宽度 62ch；导语 Archivo 400 20px/1.5 85% 粉笔白。按钮：高 54px、左右内边距 26px、Archivo 700 14px 大写、字距 0.08em；主按钮为信号橙底焦墨黑字，悬停变深信号橙并位移 translate(-2px, -2px) 且附加硬边粉笔白阴影 box-shadow 4px 4px 0 #EDEAE3，按下时阴影与位移复位；次按钮为 1.5px 粉笔白边框、粉笔白字，悬停变粉笔白底焦墨黑字。全站焦点环统一为 2px 信号橙描边、偏移 3px。
- 圆角规范：全站严格直角（0）：卡片、照片、按钮、胶囊、输入框、抽屉与票据均无圆角。仅有的圆形元素为脉动状态圆点与地图定位光环。
- 动效规范：缓动函数：--ease-cut cubic-bezier(0.7, 0, 0.2, 1) 用于遮罩、擦拭与数值切换（利落干脆）；--ease-out cubic-bezier(0.2, 0.7, 0.2, 1) 用于照片缩放。
- 动效规范：标题行遮罩（Mask.tsx）：H1 与 H2 在 content.ts 中以行数组存储；每行置于 overflow-hidden 区块内，当标题 30% 进入视口时，内部 span 以 80ms 错峰在 700ms --ease-cut 内由 translateY(110%) 上升至 0（Motion whileInView，仅一次）。
- 动效规范：硬切显现（.reveal-cut / Reveal.tsx）：区块初始为 clip-path inset(0 0 100% 0) 与 translateY(24px)，15% 进入视口时在 560ms --ease-cut 内切显至 inset(0) 与 0，仅一次；列表项按索引错峰。
- 动效规范：警示条擦入：每条 Tape 分隔带在进入视口时自左向右擦拭显现（clip-path inset(0 100% 0 0) → inset(0)，600ms --ease-cut）。
- 动效规范：数字滚动计数（useCountUp，requestAnimationFrame）：首屏统计与训练成果的数字部分在 40% 进入视口时于 1200ms 内按 easeOutExpo 从 0 跳增至目标值（仅一次）；千位分隔符与后缀（'%'、'+'）保持不动，使用 tabular-nums 防止宽度抖动。
- 动效规范：跑马灯：38s 匀速 translateX(0 → -50%) 无限循环，悬停暂停。
- 动效规范：照片悬停：在 overflow-hidden 画框内 500ms --ease-out 缩放 1 → 1.05。首屏照片加载时从 1.08 缓缩至 1。
- 动效规范：定价数值滚动切换、详情抽屉弹簧滑入、标签页滑动与票据掉落动画严格按各自区块描述实现。
- 动效规范：prefers-reduced-motion: reduce — 关闭遮罩、切显、擦拭、视差、照片缩放、跑马灯、脉动及计数滚动（直接显示终值）；抽屉与菜单改为 120ms 直接淡入淡出；关闭平滑滚动。保留颜色悬停变化。
- 图像与视觉风格：仅使用真实摄影，绝不用插画：六张专为本模板拍摄制作的照片（挂满重沙袋的仓库拳馆地面、拳台一角、缠护手带、摆动的重沙袋、配镁粉的壶铃、木凳上的拳套与跳绳），外加两张公有领域 / CC0 实景照片（复古黑色拳击手套、盘绕的粗战绳）。绝不出现人脸，除手部与前臂外不出现人物，绝无装备品牌商标。每张照片通过 DuoPhoto.tsx 统一进行双色调处理：容器底色 #0C0C0B；img 应用 filter grayscale(1) contrast(1.3) brightness(0.78)；::before 叠层背景 #FF4F1F、mix-blend-mode color、opacity 0.22（在中灰调注入信号橙色偏）；再叠一层 .grain 胶片颗粒：内联 SVG data-URI 使用 feTurbulence（type fractalNoise、baseFrequency 0.85、numOctaves 3、stitchTiles stitch），220px 平铺、mix-blend-mode overlay、opacity 0.22、pointer-events none。全站统一 object-fit cover。教练仅以排版字母徽章呈现。其余视觉元素全部用代码绘制：警示胶带斜纹（repeating-linear-gradient -45deg 信号橙/焦墨黑 16px）、票据缺口、强度条、CSS ✕ 分隔符、街区地图与 favicon。图标仅用 lucide-react，stroke-width 2，尺寸 14–20px。

## 页面与区块
### 首页 (`index.html`)
1. **内容文件与文案规则** — 下文所有文案基于默认值编写（[BRAND] = 灰砖拳击俱乐部 / Cinderblock Boxing Club，[DISCIPLINE] = 拳击与力量训练，[CITY] = 加州奥克兰，[AUDIENCE] = 工作繁忙的成年人，从零基础新手到业余拳手）。将两页全部字符串、数字、列表、课程、排班、教练、价格、感言、FAQ 解答、图片路径与替代文本集中定义于带类型的 src/content.ts 中并由其驱动渲染。若任一变量值发生变化，请同步改写每一处标题、课程类型、课程名称、教练专长、价格说明、成果、感言与 FAQ，确保契合新拳馆与训练项目并保持真实可信，同时保留相同结构、数量和大致篇幅：维持六大课程类型、每周 34 节课、三档会员方案、六位教练、三条感言与八道 FAQ。双字母预约编号前缀 = [BRAND] 英文前两词首字母（CB）。字标由纯字体排印 [BRAND]，不绘制图形 Logo。所有人物、数字与街道均为虚构。地址：铸造街 2210 号，加州奥克兰 94607（Foundry Row 与 Tallow St 交口）。电话 (510) 555-0172。邮箱 hello@cinderblockboxing.com。前台值守营业时间：周一至周四 05:45–21:30、周五 05:45–19:30、周六 08:30–13:00、周日 08:30–11:30。时区 America/Los_Angeles。六大课程类型（id · 名称 · 难度 · 强度 1–5 · 时长 · 一句话简介 · 需自带物品），两页共用：'fundamentals' · 基础拳击（Fundamentals） · 新手入门 · 2 · 60 分钟 ·「小班拆解站姿、抱架、步法与六大基础拳法。每个人都是从这里起步。」·「饮用水、毛巾、护手带（首月免费借用）。」；'bag-rounds' · 重袋回合（Bag Rounds） · 全员可报 · 4 · 45 分钟 ·「十二个三分钟重沙袋回合，教练全场喊出组合拳。热汗淋漓、节奏响亮、强度可调。」·「护手带与 12–16 oz 拳套（墙上有公用拳套可借）。」；'pad-lab' · 手靶精研（Pad Lab） · 进阶 · 3 · 60 分钟 ·「双人互持手靶对练：你喂靶、你出拳，教练逐回合纠正细节。打磨时机感与防守意识。」·「护手带、拳套，以及对搭档的耐心。」；'sparring' · 实战对抗（Sparring） · 高阶 · 5 · 75 分钟（周六 90 分钟）·「经教练考核通过后方可参加的可控技术实战，由教练匹配对手。必须佩戴护头与护齿。」·「护齿、护头、16 oz 实战拳套，以及教练签核。」；'iron-hour' · 钢铁一小时（Iron Hour） · 全员可报 · 3 · 60 分钟 ·「小队杠铃与壶铃力量训练：深蹲、髋铰链、推举与负重行走，按六周周期科学编排。」·「平底训练鞋或赤脚，喜欢记录重量的话带一本笔记本。」；'engine' · 体能引擎（Engine） · 全员可报 · 5 · 45 分钟 ·「战绳、雪橇、跳绳与自重循环体能课。练到第三回合依然像第一回合一样稳。」·「水，多带点水。」。难度顺序：新手入门、全员可报、进阶、高阶。满员人数：每节 16 人（实战对抗 12 人）。每周排课表（星期 · 时间 · 课程 id · 教练 id · 已约/上限），精确 34 节课，同时渲染首页「今日开课」条与周课表页：周一：06:00 engine km 11/16；07:15 fundamentals mr 9/16；12:15 bag-rounds pa 14/16；17:30 fundamentals mr 16/16（已满）；18:45 pad-lab tw 12/16；20:00 iron-hour do 8/16。周二：06:00 iron-hour do 10/16；07:15 bag-rounds pa 13/16；12:15 engine km 7/16；17:30 bag-rounds km 15/16；18:45 sparring tw 10/12；20:00 fundamentals ic 11/16。周三：06:00 engine km 12/16；07:15 fundamentals ic 6/16；12:15 iron-hour do 9/16；17:30 fundamentals mr 14/16；18:45 pad-lab pa 13/16；20:00 bag-rounds km 9/16。周四：06:00 iron-hour do 11/16；07:15 bag-rounds pa 10/16；12:15 engine km 8/16；17:30 pad-lab tw 15/16；18:45 sparring tw 12/12（已满）；20:00 engine km 6/16。周五：06:00 engine km 9/16；07:15 fundamentals ic 8/16；12:15 bag-rounds pa 12/16；17:30 iron-hour do 13/16；18:45 bag-rounds mr 16/16（已满）。周六：09:00 fundamentals mr 15/16；10:15 pad-lab pa 11/16；11:30 sparring tw 9/12（90 分钟，'开放实战'）。周日：09:00 iron-hour do 7/16；10:15 bag-rounds ic 10/16。课程场次 id = '<day>-<去掉冒号的时间>'（例如 'mon-1745'）。结束时间 = 开始时间 + 时长。余位 = 上限 − 已约；为 0 时显示「已满 · 加入候补」，≤ 2 时显示「仅剩 2 席」。六位教练（id · 姓名 · 职务 · 专长 · 执教年限 · 一句话简介）：mr · 马可·鲁埃拉斯（Marco Ruelas） · 主教练 · 步法、基础入门、反架站姿 · 14 ·「亲手搭建了新手课程体系。在把你的脚下步法调顺之前，绝不让你乱出拳。」；pa · 普莉娅·阿南德（Priya Anand） · 教练 · 重袋回合、手靶训练、组合拳 · 8 ·「全馆喊口令最响亮的人，而且记得住每位会员最顺手的组合拳。」；tw · 托马什·维日巴（Tomasz Wierzba） · 拳台教练 · 实战对抗、防守技术、拳台策略 · 11 ·「负责每一场实战课，按体重、水平与脾气精准配对。」；do · 迪·奥卡福（Dee Okafor） · 力量主管 · 杠铃、壶铃、关节灵活度 · 9 ·「编写六周周期的钢铁一小时课表。前竞技力量举选手，手上常年沾着镁粉。」；km · 科菲·门萨（Kofi Mensah） · 体能教练 · 体能引擎、战绳与雪橇、运动恢复 · 6 ·「精心编排体能引擎，让你每一周的最后一回合都比上周更从容。也是战绳墙的强迫症整理员。」；ic · 伊内斯·卡尔德隆（Inés Calderón） · 教练 · 基础拳击、动作细节、晨间课程 · 5 ·「带教 07:15 早起战队与周二晚间新手班。耐心、精准，对抱架防守绝不妥协。」。字母徽章 = 英文名首字母 + 姓首字母（MR、PA、TW、DO、KM、IC）。
   布局：无可视化输出。src/content.ts 导出带类型对象：gym、nav、hero、marquee、classTypes、sessions、coaches、plans、results、quotes、trial、faq、visit、footer、images。src/lib/schedule.ts 导出辅助函数：sessionsFor(day)、endTime(session)、spotsLabel(session)、todayKey()（按访客本地时钟返回周一至周日键值 'mon'…'sun'）。
2. **顶部导航栏** — 左侧字标：14px 信号橙方块紧接 Anton 22px 大写粉笔白 [BRAND]（字距 0.02em），链接至 ./index.html。中右侧导航链接（Archivo 600 14px 大写，字距 0.08em）：「课程」（./index.html#classes）、「课表」（./timetable.html）、「价格」（./index.html#pricing）、「教练」（./index.html#coaches）、「问答」（./index.html#faq）。右侧：主按钮「免费体验」（./index.html#trial）。在 timetable.html 页面，「课表」链接呈信号橙色并带 2px 信号橙下划线。1024px 以下显示：字标 + 小号「免费体验」按钮 + 44px 菜单按钮（Lucide Menu / X）。移动端菜单为全屏焦墨黑面板，五个导航项以 Anton 48px 大写纵向堆叠，每项前带信号橙等宽序号 '01'–'05'，底部以 JetBrains Mono 13px 灰尘灰展示地址与电话；按 Escape 或点击链接关闭菜单，展开时锁定页面滚动。
   布局：顶部固定定位，高度 72px（768px 以下 64px），全宽，内置容器 flex space-between，z-index 40。首屏顶部透明；滚动超过 40px 后变为 92% 焦墨黑底、backdrop-filter blur(10px) 与 1px 石板灰底边框。在 timetable.html 始终保持滚动后实底状态。
   动效：背景与边框过渡 200ms。移动端菜单以 clip-path inset(0 0 100% 0) → inset(0) 在 420ms --ease-cut 内切入，菜单项以 50ms 错峰上升 24px。导航链接悬停时，2px 信号橙下划线在 180ms 内自左向右 scaleX(0 → 1) 展开。
3. **首屏 (#top)** — 背景摄影 gym-floor.webp 经 .duo 双色调与 .grain 颗粒处理，叠加自左向右从 88% 焦墨黑至 10% 焦墨黑的梯度遮罩确保文字清晰可读。眉标（JetBrains Mono 13px 大写，字距 0.16em，信号橙）：「● [CITY] · 拳击与力量 · 始于 2017」（圆点以 8px 信号橙方块呈现）。三行 H1 主标题：「挥出」/「你的第一记」/「重拳。」— 最后一行「重拳。」为信号橙。导语（Archivo 400 20px，85% 粉笔白，最大宽度 46ch）：「面向奥克兰忙碌成年人的拳击与力量课程。每班限额十六人，每回合教练跟场指导，首节体验完全免费。」双按钮：主按钮「预约免费体验」（文字后配 Lucide ArrowRight 18px）→ #trial；次按钮描边款「查看周课表」→ ./timetable.html。下方统计行含四项数据，以 1px 石板灰竖线分隔，每项数值为 Anton 44px、标签为 JetBrains Mono 12px 大写灰尘灰：'34'「每周课程」；'16'「每班上限」；'06'「驻场教练」；'首节'「免费体验」。右下角配一枚根据课表实时计算的等宽徽章：展示今日尚未开始且有余位的下一节课，如「今晚 18:45 · 手靶精研 · 余 4 席」（17:00 起标「今晚」，此前标「今日」）；若今日已无课或全满，则显示次日首节有余位课程，如「明日 06:00 · 钢铁一小时 · 余 6 席」。
   布局：min-height 100svh（最小 680px），内容底对齐且底部内边距 72px，容器 1360px，左右内边距 40px（640px 以下 20px）。12 列网格：文字占第 1–9 列。H1 Anton clamp(76px, 13.5vw, 212px)，行高 0.86，大写，字距 -0.01em，粉笔白。导语 margin-top 28px，按钮组 margin-top 36px 间距 12px，统计行 margin-top 56px（640px 以下 2×2 网格）。实时开课徽章在 ≥1024px 时绝对定位 bottom 72px right 40px，更窄屏隐藏。照片 object-position 35% 50%。
   动效：加载时照片在 1800ms --ease-out 内从 1.08 缩至 1；H1 每行在 overflow-hidden 遮罩内自 150ms 起以 80ms 错峰在 700ms --ease-cut 内由 translateY(110%) 升起；眉标、导语、按钮与统计行随后以 60ms 错峰淡入上移 16px。统计数字从 0 滚动计数（见「设计规范」动效）。徽章状态点脉动（opacity 1 → 0.35，1.2s 无限循环）。
4. **警示胶带分隔带与课程跑马灯** — 一条斜纹警示胶带，紧接滚动跑马灯，轮播六大课程名与「免费体验」、「拳套免费借」、「16 人小班」，字体 Anton 56px 大写，实心粉笔白与描边镂空（color transparent，-webkit-text-stroke 1.5px 60% 粉笔白）交替排布，每项之间以 CSS 两条交叉旋转杠绘制的 20px 信号橙「✕」分隔（非字符符号）。
   布局：警示胶带高 18px、全宽，background repeating-linear-gradient(-45deg, #FF4F1F 0 16px, #0C0C0B 16px 32px)，旋转 -1.5deg 且 X 轴缩放 1.04 避免边缘露白，上下外边距 -9px。跑马灯：煤灰黑背景，上下内边距 22px，overflow hidden，单轨道内复制两遍列表，间距 40px，标记 aria-hidden，另附面向屏幕阅读器的 visually-hidden 纯文本课程列表。
   动效：轨道 38s 匀速平移 -50% 无限循环；悬停时通过 animation-play-state 暂停。减弱动态模式下取消动画，列表居中分两行静置。
5. **课程体系 (#classes)** — SectionHead：信号橙等宽序号 '01'、标签「课程体系」、右侧计数「6 类课程 · 每周 34 节」。H2「六种练法」/「彻底燃尽体能。」（第二行信号橙）。导语「每节课均限额、带教并可按能力分级调整。从基础拳击起步，自由组合其他课程，按你的卡种频率想来就来。」按 classTypes 顺序展示六张卡片，每张包含：对应摄影图（fundamentals → hand-wraps.webp、bag-rounds → heavy-bag.webp、pad-lab → bench-gloves.webp、sparring → ring-corner.webp、iron-hour → kettlebells.webp、engine → heavy-ropes.jpg）配 .duo + .grain；照片左上角等宽编号 '0n / 06'；下方依次为 Anton 34px 大写课程名、难度与时长胶囊行（如 '60 MIN'）、强度指示条（灰尘灰 11px 等宽标签「强度」配五枚 18×6px 刻度条，实心为信号橙、空心为石板灰）、Archivo 16px 80% 粉笔白一句话简介；底部栏左侧显示按课表动态汇总的每周节数（如基础拳击「每周 7 节」），右侧为文字链接「查看时间 →」跳转 ./timetable.html?type=<id>。
   布局：焦墨黑背景，区块上下内边距 128px（768px 以下 88px）。SectionHead 遵循「设计规范」间距。H2 与导语呈两栏头部：H2 占第 1–7 列，导语占第 9–12 列底对齐。卡片网格 margin-top 64px：3 列间距 20px（1024px 以下 2 列，640px 以下 1 列）。卡片：煤灰黑底、1px 石板灰边框、直角；照片比例 4/3（object-fit cover）；正文区内边距 24px；胶囊行上下外边距 16px；简介桌面端保底 3 行高。整张卡片不作为链接，仅「查看时间 →」可点击。
   动效：卡片按索引 80ms 错峰执行硬切显现。悬停时边框变信号橙，照片在框内 500ms --ease-out 放大至 1.05，「→」向右移动 4px，同时卡片顶边自左向右展开一条 4px 信号橙色条（scaleX 0 → 1，260ms）。
6. **今日开课条** — 让拳馆显得实时运转的紧凑横带。左侧：信号橙等宽 13px 标签「今日 · <当日完整星期>」与 Anton 40px H3「今日课程」。右侧：横向滚动展示由 schedule（todayKey()）生成的今日排班票据，每张票据含：Anton 32px 开课时间 '17:30'、Archivo 600 16px 课程名、13px 灰尘灰教练名、等宽 12px 余位标签（「余 7 席」、信号橙「仅剩 2 席」、灰尘灰「已满」且时间加删除线）。按本地时钟已结束的今日场次降为 40% 透明度并标「已结束」。末尾放一枚链接卡片「完整周课表 →」跳转 ./timetable.html。若当日无排课（默认数据不会出现），显示「休整日。明日 06:00 见。」。
   布局：混凝土灰背景配上下 1px 石板灰边框，上下内边距 40px。容器采用 flex：左块定宽 280px，右块 flex 1 且 overflow-x auto、scroll-snap-type x mandatory、间距 12px、配极细定制滚动条。票据宽 200px、内边距 18px、焦墨黑底、1px 石板灰边框，左侧边缘以 repeating-linear-gradient（混凝土灰与透明交替）绘制 6px 宽垂直虚线撕票孔。768px 以下左块堆叠于横条上方。
   动效：票据按 50ms 错峰显现。悬停时 160ms 内上浮 -4px 且边框变信号橙。
7. **会员定价 (#pricing)** — SectionHead '02'「会员方案」，右侧「免入会费」。H2「选好你的」/「训练回合数。」（第二行信号橙）。居中分段切换开关：「月度会员」/「10 次课包」（role radiogroup，方向键可切换）。三张方案卡片（方案名 · 月费 · 月卡权益 · 用于折算单课价的每周频次 · 课包价 · 课包规则 · 权益列表）：「非高峰时段」· $99/月 · 工作日 16:00 前及周末不限次上课 · 3 · $120 · 10 节非高峰课程，3 个月内有效 · ['16:00 前全部课程类型', '周末全部课程', '首月免费借用拳套与护手带', '每年最多可冻结 4 周']；「全时段畅练」（推荐方案，标签「最多人选」）· $149/月 · 全时段不限次上课 · 6 · $160 · 10 节全时段课程，3 个月内有效 · ['每周全部 34 节课程', '经教练评估后可参加实战课', '每月免费带一位朋友体验一次', '每年最多可冻结 4 周']；「全时段 + 私教指导」· $259/月 · 不限次团课外加每月两节 30 分钟私教课 · 6 · $240 · 10 节团课外加两节 30 分钟私教课，3 个月内有效 · ['包含全时段畅练全部权益', '任选教练两节一对一私教课', '定制六周书面力量训练课表', '满员课程优先候补席位']。每张卡片展示：方案名（Anton 28px 大写）、价格（Anton 72px）配单位后缀（'/月' 或 '/ 10 节课'，等宽 13px 灰尘灰）、额度说明行，随后是以信号橙 '=' 开头的等宽 13px 单课折算行：月卡模式下按 price / (weeklyVisits × 4) 四舍五入至美分展示，如「= 每周练 3 次折合 $8.25 / 节」（99/12 = 8.25，149/24 = 6.21，259/24 = 10.79）；次卡模式下按 price / 10 展示，如「= 折合 $12.00 / 节，永不自动续费」（12.00、16.00、24.00）。其下为带信号橙 Lucide Check 16px 的权益列表，以及底部按钮「免费试训起步」（推荐卡为主按钮，其余为描边按钮），链接至 #trial 并在哈希前携带 ?plan=<id>（如 ./index.html?plan=anytime#trial）。卡片下方 14px 灰尘灰脚注：「月度会员按月自动延续：提前 30 天在前台或发邮件即可取消。10 次课包永不自动续费。学生及一线应急人员凭有效证件享月卡 85 折。」
   布局：煤灰黑背景，上下内边距 128px。切换开关 margin 48px auto 0、宽 360px（480px 以下 100%）、高 52px、1px 石板灰边框、两等分单元格，绝对定位的 50% 宽度信号橙滑块置于激活文案下方；激活项为焦墨黑字配信号橙底，未激活为 70% 粉笔白。卡片网格 margin-top 48px：3 列间距 20px、align-items stretch（1024px 以下堆叠，移动端推荐卡置顶）。卡片：焦墨黑底、1px 石板灰边框、内边距 32px、纵向弹性布局、按钮顶底（margin-top auto、全宽）。推荐卡片采用 2px 信号橙边框、桌面端上移 translateY(-12px)，「最多人选」标签挂在顶边（top -14px、left 32px、等宽 12px 信号橙底焦墨黑字、内边距 4px 10px）。脚注 margin-top 32px，居中，最大宽度 70ch。
   动效：切换滑块以弹簧物理动效在两格间滑动（stiffness 500、damping 38）。切换模式时，价格、单位后缀与单课折算行在 overflow-hidden 容器内借助 AnimatePresence mode 'popLayout' 执行纵向翻滚：旧值向上滑出（y -100%，opacity 0），新值自下滚入（y 100% → 0），220ms --ease-cut。卡片按 80ms 错峰显现。
8. **教练团队 (#coaches)** — SectionHead '03'「教练团队」，右侧「6 位教练 · 累计 53 年执教经验」（年限总和由数据动态计算）。H2「站在你角落的」/「都是真正在乎你的人。」（第二行信号橙）。展示六张教练卡片：字母徽章方块（Anton 88px 粉笔白首字母居混凝土灰底，右下角斜跨一条 10px 宽警示胶带斜纹）、信号橙等宽 12px 大写职务、Anton 30px 大写姓名、灰尘灰等宽 12px「14 年执教经验」、描边胶囊专长标签、Archivo 15px 80% 粉笔白简介，以及「主讲课程：」后接根据课表自动推导的所授课程名（例如「基础拳击 · 重袋回合」）。
   布局：焦墨黑背景，上下内边距 128px。3 列网格间距 20px（1024px 以下 2 列，640px 以下 1 列）。卡片：1px 石板灰边框、无底色；字母徽章块 1/1 比例全宽，叠加 10% 颗粒层；信息区内边距 24px。绝不使用教练照片或 AI 人像。
   动效：70ms 错峰显现。悬停时 220ms 内徽章方块底色由混凝土灰切为信号橙、字母由粉笔白切为焦墨黑，斜角警示带沿对角线滑动 12px。
9. **训练成果与会员感言 (#results)** — 通栏色带以 35% 透明度的 .duo 风格 ring-corner.webp 作底，上覆焦墨黑遮罩。SectionHead '04'「训练成果」。四枚横向计数器（数值 Anton clamp(64px, 8vw, 120px) 粉笔白，标签等宽 12px 大写灰尘灰，每项数值上方配一枚 32×4px 信号橙短杠）：'412'「活跃会员」；'86%'「坚持训练满 6 个月」；'11,600+'「自 2017 年累计授课」；'38'「完成首场业余拳赛的会员」。下方三张感言卡片（引语 Archivo 500 20px 粉笔白、左上角 40px 信号橙 Anton '“' 引号、信号橙等宽 13px 成果数据行、14px 灰尘灰署名与身份）：「刚进门时我连握拳都不会。十四个月后的今天，我每周打三次晚课，回家倒头就睡得像块石头。」·「减重 9 KG · 每周 3 节课」·「雷娜塔 V. — 2023 年入会，会计师」；「钢铁一小时在同一年里治好了我的腰背酸痛，还拉高了硬拉成绩。迪负责写课表，我只管准时到场练完。」·「9 个月硬拉 60 → 115 KG」·「乔纳 P. — 2022 年入会，厨师」；「在我真正准备好之前，托马什绝不让我上实战，准备好之后又帮我挑了最旗鼓相当的对手。人生第一场正式比赛打得像周六日常课一样踏实。」·「首场业余赛 · 点数获胜」·「露西亚 M. — 2021 年入会，护士」。卡片下方 13px 灰尘灰小字说明：「以上数据来自个体会员的真实训练记录；您的实际变化取决于训练频次与日常饮食。」
   布局：相对定位区块，上下内边距 136px，背景图绝对定位铺满并覆盖 80% 焦墨黑遮罩与颗粒层。计数器 4 列网格间距 24px（1024px 以下 2×2）。感言区 margin-top 80px：3 列间距 20px（1024px 以下堆叠），卡片 1px 石板灰边框、70% 焦墨黑底、内边距 32px。
   动效：40% 可见时计数器启动滚动（见「设计规范」动效）；信号橙短杠在其前自左向右擦入（scaleX 0 → 1，500ms）。感言卡片按 90ms 错峰显现。
10. **免费体验课预约表单 (#trial)** — SectionHead '05'「免费体验」，右侧「首节免费 · 无需绑卡」。左列：H2「你的第一回合」/「算我们的。」（第二行信号橙）；导语「挑一节课、简单留个信息，提前 15 分钟到馆即可。教练会在前台迎接你、帮你缠好护手带，并全程带完一整节课。」；清单配信号橙 Lucide Check 16px：「免费借用拳套与护手带」、「配备淋浴、储物柜与干净毛巾」、「无绑定合约、无需银行卡、绝不强行推销」；配图 bench-gloves.webp（.duo，比例 1/1）。右列：标题为「预约免费体验课」（Anton 32px）的表单卡片。字段依次为：名（必填，错误提示「请告诉我们怎么称呼您。」）；姓（必填，错误提示「请填写您的姓氏。」）；电子邮箱（必填，正则 /^[^\s@]+@[^\s@]+\.[^\s@]+$/，错误提示「请输入形如 name@example.com 的有效邮箱。」）；电话（选填，若填写须至少含 10 位数字，错误提示「请输入至少 10 位数字的电话号码，或留空。」）；「选择体验课程」下拉框，按星期使用 <optgroup> 分组列出全部未满员场次，选项格式如「周一 17:30 · 基础拳击 · 马可」（已满员场次不显示），必填，错误提示「请选择一节您想体验的课程。」；「拳击经验」三选一单选瓦片「从未出过拳」/「上过几节课」/「参加过实战或比赛」，必填，错误提示「请选择最符合您当前水平的一项。」— 若选中「从未出过拳」且所选课程为实战对抗或手靶精研，则显示一条信号橙边框行内提示：「大多数零基础朋友会从基础拳击起步。您可以保留当前选择，但我们更推荐周三 17:30 或周六 09:00。」（两个时间动态取自当前时刻之后最近两节未满员的基础拳击课）；「伤病情况或需要提前告知的事项」文本域（选填，上限 300 字符，带实时计数 '0 / 300'）；复选框「我已年满 16 周岁，并将在前台填写简短健康确认表。」（必填，错误提示「请勾选确认后再继续。」）。预填逻辑：若 URL 含 ?class=<session id>，自动预选对应场次；若含 ?plan=<id>，在提交按钮上方显示一行小字「意向方案：全时段畅练」（对应方案名）。通栏提交按钮「预约我的免费体验课」。校验机制：字段失焦时（首次触碰后）逐项校验，提交时全面校验；提交存在错误时自动聚焦首个无效字段，并在表单顶部以信号橙显示汇总提示：「请修正 2 处信息后再完成预约。」（动态计数）。校验通过提交后：按钮显示「正在预约…」与 14px 旋转图标持续 800ms，随后表单卡片切换为票据风格确认面板：信号橙等宽字「体验课已确认」、大写 H3「名额已留好，{FIRST NAME}。」、三列信息栏「课程」（如「基础拳击」）、「时间」（'周一 17:30–18:30'）、「教练」（'马可·鲁埃拉斯'）、JetBrains Mono 20px 预约参考号（'CB-' + 4 位随机数字）、提示文案「请提前 15 分钟到达铸造街 2210 号。带瓶水、穿运动鞋即可，其余装备我们备好。确认信已发往 {email}。」（实际不发送任何请求）。按钮「继续预约其他课程」可重置表单。
   布局：混凝土灰背景，上下内边距 128px。12 列网格：左列 1–5（H2、导语 margin-top 24px、清单 margin-top 28px 间距 12px、配图 margin-top 40px，1024px 以下隐藏照片）；右列 7–12 为表单卡片：焦墨黑底、1px 石板灰边框、内边距 40px（640px 以下 24px）。名与姓占两列同行（640px 以下堆叠）。标签 Archivo 600 13px 大写字距 0.06em 80% 粉笔白置于输入框上方；输入框高 52px、煤灰黑底、1px 石板灰边框、粉笔白 16px、左右内边距 16px、直角；聚焦态信号橙边框配 2px 信号橙外框偏移 2px；报错态信号橙边框，13px 信号橙提示配 Lucide AlertTriangle 14px，设 role alert、aria-invalid 与 aria-describedby。经验单选瓦片：3 等宽列（640px 以下堆叠），选中瓦片 2px 信号橙边框配粉笔白字，未选中灰尘灰字。票据确认面板：与表单卡片同宽、保底等高防止页面跳动，头部与三列信息间以 1px 虚线石板灰分隔，虚线左右两端用 radial-gradient 遮罩切出两个 24px 半圆撕票缺口。使用真实 <form noValidate> 并在 onSubmit 调用 preventDefault，不发送或存储任何数据。
   动效：错误提示向下滑展（height auto，180ms）。提交成功时表单淡出（150ms），票据自 y -24px 带轻微倾角 rotate(-1.5deg) → 0 且 opacity 0 → 1 在 420ms --ease-cut 内落下，随后一条 6px 信号橙警示带自左向右擦过票据顶边（scaleX 0 → 1，360ms）。
11. **新手常见问答 (#faq)** — SectionHead '06'「新手常见问答」。左侧：H2「开口之前」/「先看这里。」（第二行信号橙）与公有领域照片 black-gloves.jpg（.duo，比例 4/5，object-position 30% 50%）配等宽图注「公用借用拳套就挂在前台旁边的墙上。」。右侧八道手风琴问答：「我从没练过拳击，体能太差能开始吗？」→「完全可以。基础拳击就是为第一天设计的：技术优先、体能其次，每个动作都有降阶版本。大多数老会员刚来时也扛不完一个三分钟回合。」；「上课会被打到吗？」→「除非你自己主动申请，否则绝不会。基础拳击、重袋回合、手靶精研、钢铁一小时和体能引擎全都是无对抗课程。实战对抗纯属自愿，且必须经教练评估通过（通常需系统训练三到六个月后）才开放。」；「我该穿什么、带什么？」→「运动鞋或赤脚、方便伸展的运动服、水杯和毛巾。首月免费借用拳套与护手带；之后买一副自用 12–16 oz 拳套大约 $60。」；「每节课有多少人？」→「常规课上限十六人，实战课上限十二人，场上至少一位教练，工作日晚上基础拳击班配两位教练。」；「我今年 47 岁，这里是不是都是年轻人的地方？」→「我们的会员年龄跨度从 16 岁到 68 岁，中位年龄 34 岁，07:15 早班的成员反而更偏成熟且极其准时。」；「新手每周练几次合适？」→「前八周建议每周两到三次：两节基础拳击搭配一节钢铁一小时或体能引擎。」；「可以暂停或退卡吗？」→「月卡每年最多可免费冻结四周，提前 30 天通知即可取消。10 次课包永不自动续费，有效期三个月。」；「附近好停车吗？」→「Tallow Street 旁院内有十二个免费车位，进门内侧配有遮雨单车架，14 路公交直达 Foundry Row 与三街路口。」。
   布局：焦墨黑背景，上下内边距 128px。网格：左列 1–5 在 ≥1024px 时 sticky top 104px（H2 下接 margin-top 40px 配图），右列 7–12 为手风琴列表。每项带 1px 石板灰底边，通栏问题按钮上下内边距 24px、Archivo 600 19px 粉笔白，右侧 28px 方形开关内置 CSS 加号（两条 2px 杠）展开时变信号橙；答案 Archivo 16px/1.65 80% 粉笔白，padding 0 48px 24px 0。单选展开模式，默认展开第一题。按钮带 aria-expanded 与 aria-controls。
   动效：答案高度借助 AnimatePresence 在 280ms --ease-cut 内由 0 → auto 并伴随透明度变化；加号旋转 45° 变为叉号。
12. **到访指南带** — 三列信息：「馆址坐标」—「铸造街 2210 号」、「加州奥克兰 94607」、「入口在 Tallow St 一侧，认准带橙色斜纹的卷帘门」；「前台时间」— 以两列等宽表格展示内容文件中的四行时间，今日所在行高亮信号橙并附「今日」标签，另附按 America/Los_Angeles 实时计算的营业状态行「正在营业 · 直至 21:30」或「当前闭馆 · 周六 08:30 开门」；「致电或来信」—「(510) 555-0172」（tel: 链接）与「hello@cinderblockboxing.com」（mailto: 链接）。右侧为代码绘制的内联 SVG 街区地图：煤灰黑底上绘 8 块混凝土灰街区矩形，灰尘灰 10px 等宽街道标「FOUNDRY ROW」、「TALLOW ST」、「3RD ST」，拳馆所在街区填充斜纹警示带图案并置 12px 信号橙方块标记配文字「很快就在这里见」。
   布局：煤灰黑背景，1px 石板灰顶边框，上下内边距 88px。12 列网格：三列信息共占第 1–7 列（每列顶部配信号橙 12px 等宽标题），地图占第 8–12 列、比例 4/3、1px 石板灰边框。1024px 以下全部纵向堆叠，地图置底。
   动效：定位方块后方的圆环持续脉动扩散（scale 1 → 1.6，opacity 0.6 → 0，1.6s 无限循环）。
13. **页脚** — 顶部通栏警示胶带。巨幅大写字标 [BRAND] 采用 Anton clamp(64px, 12vw, 200px)、行高 0.85、粉笔白、末尾词为信号橙，自然折行。四列链接：「训练课程」（六大课程名 → ./timetable.html?type=<id>）；「俱乐部」（会员方案、教练团队、训练成果、新手问答 → ./index.html#<id>）；「来馆信息」（地址与电话）；「营业时间」（四行时间）。底部栏左侧：「© 2017–至今 [BRAND]。刻苦训练、碰拳致意、用完器械归位。」；若保留 [CREDIT]，右侧以灰尘灰 11px 等宽字显示小型署名链接。
   布局：焦墨黑背景，内边距 72px 0 32px。字标 margin-bottom 56px 并下接 1px 石板灰横线。4 列网格间距 32px（1024px 以下 2 列，640px 以下 1 列）；列标题信号橙 12px 等宽字，条目 Archivo 15px 80% 粉笔白。底部栏 margin-top 56px、padding-top 20px、1px 石板灰顶边、flex space-between，640px 以下堆叠。
   动效：字标行在进入视口时随标题行遮罩动画升起。

### 周课表 (`timetable.html`)
1. **顶部导航栏** — 与 index.html 共用同一 Header 组件，始终保持滚动后的实底状态，「课表」项处于激活态。
   布局：固定定位 72px。页面主体从 padding-top 72px 开始。
2. **课表页头** — 信号橙等宽 13px 眉标「周课表 · 34 节课程 · 周一至周日」（节数由课表数据动态计算）。H1「本周课表。」。导语：「34 节课程、六大类别、每班限额十六人。点击任意课程查看详情，并一键预约为您的免费体验课。」右侧：六大课程类型的竖排图例，每项配 28px 混凝土灰方块双字母代码（FU、BR、PL、SP、IH、EN）及强度条，用于对照解读紧凑课表网格中的缩写。页头下方为通栏 heavy-ropes.jpg 摄影带（.duo，桌面端 16/4、移动端 16/7，object-position 50% 40%），底边紧接一条警示胶带。
   布局：焦墨黑背景，内边距 64px 0 48px。网格：文字占第 1–7 列（H1 Anton clamp(72px, 12vw, 180px)，行高 0.86），图例占第 9–12 列，桌面端为 2×3 网格，1024px 以下转为横向滚动条。下方通栏摄影带 margin-top 48px。
   动效：加载时 H1 执行标题行遮罩动画；图例项按 40ms 错峰淡入；摄影带随滚动进度产生视差位移（图片从 0 移动至自身高度的 -8%，使用 Motion useScroll + useTransform）。
3. **筛选条** — 两组胶囊筛选器。「课程类型」（灰尘灰 11px 等宽标签）：「全部」及六大课程名。「难度等级」：「全部等级」、「新手入门」、「全员可报」、「进阶」、「高阶」。课程类型支持多选（点选任一类型自动取消「全部」；取消最后一个选中项时自动恢复「全部」）；难度等级为单选。右侧：等宽 13px 实时计数「当前显示 12 / 34 节」（aria-live polite），仅在激活筛选时显示带 Lucide X 14px 的文字按钮「清除筛选」。筛选条件通过 history.replaceState 实时同步至 URL 查询参数（?type=bag-rounds,engine&level=beginner），页面加载时自动读取，确保从首页跳转过来即处于预筛选状态。
   布局：吸顶 top 72px，z-index 30，95% 焦墨黑底配 backdrop-filter blur(8px)，1px 石板灰底边，上下内边距 16px。容器 flex wrap，行间距 12px 列间距 32px。胶囊高 36px、左右内边距 14px、1px 石板灰边框、Archivo 600 13px 大写字距 0.06em、75% 粉笔白；选中胶囊为信号橙底、焦墨黑字、信号橙边框；按钮设 aria-pressed。768px 以下每组为单行横向滚动（overflow-x auto、no wrap），计数移至下方。
   动效：胶囊背景与文字色过渡 140ms；按压时在 80ms 内缩放至 0.96。计数数字如定价页般纵向滚动切换（220ms）。
4. **周课表网格（桌面端 ≥1024px）** — 八列结构：一列时间轴加周一至周日。列头：Anton 28px 星期简称（'周一'）与灰尘灰等宽 11px 节数（'6 节课'）；今日所在列头高亮信号橙、带 3px 信号橙下划线及「今日」标签，且今日整列主体背景为煤灰黑。行结构：按课表中 9 个不重复开课时间升序排列（06:00、07:15、09:00、10:15、11:30、12:15、17:30、18:45、20:00），每行左侧标灰尘灰等宽 13px 时间。每个课程格子为可点击按钮：双字母代码胶囊、Archivo 700 15px 大写课程名、等宽 12px 时段 '17:30–18:30'、13px 灰尘灰教练名，底部显示余位标签（70% 粉笔白「余 7 席」、信号橙「仅剩 2 席」、灰尘灰「已满 · 候补」）。空档格子为无内容的 1px 浅虚线石板灰格。不符合当前筛选条件的课程留在原位、降至 18% 透明度、取消悬停效果并设为不可聚焦（tabIndex -1、aria-hidden）。今日早于当前本地时间的场次将余位替换为「已结束」。
   布局：容器 1360px。CSS Grid：grid-template-columns 72px repeat(7, minmax(0, 1fr))，间距 6px。课程格子最小高 112px、内边距 12px、混凝土灰底、1px 石板灰边框、直角；仅新手入门课程在左侧附加 3px 信号橙竖条（醒目标示新手友好）。已满员场次采用煤灰黑底配灰尘灰字。
   动效：首次绘制时格子按阅读顺序以 12ms 错峰显现。筛选切换时仅以 200ms 动画改变透明度，零布局抖动。悬停或聚焦匹配格子时，140ms 内边框变信号橙并 translateY(-2px)。
5. **按日课程列表（移动端与平板 <1024px）** — 七枚日期标签「周一」…「周日」，加载时默认选中今日（role tablist，方向键可在标签间切换）。下方以全宽行列表呈现所选日期的匹配场次：左侧时间块（Anton 30px 开课时间、灰尘灰等宽 12px 结束时间），中间课程名、难度胶囊、教练与余位，右侧 18px Lucide ChevronRight。每个日期标签上附带当日匹配节数（如「周一 4」）。若当日无匹配课程，显示「周四没有符合筛选条件的课程。」并附「清除筛选」按钮。
   布局：标签栏为紧贴筛选条下方的 7 列吸顶网格，高 56px，Anton 18px；选中标签信号橙文字配 3px 信号橙底边。行项目上下内边距 16px、1px 石板灰底边，grid-template-columns 76px 1fr 18px，间距 16px。移动端直接隐藏不匹配的场次（而非置灰）。
   动效：切换日期标签时，列表在 220ms 内沿标签切换方向滑动 16px 并交叉淡入淡出（AnimatePresence mode 'wait'）。
6. **课程详情抽屉** — 点击任意场次（桌面格子、移动行或加载带 ?class=<session id> 的链接）滑出详情抽屉，包含：顶栏（双字母代码胶囊、信号橙等宽 13px 日期时段 '周一 · 17:30–18:30' 及关闭按钮 Lucide X 20px，aria-label '关闭'）；对应课程实景图（映射与首页课程卡片一致，.duo，比例 16/9）；Anton 48px 大写课程名；标签胶囊（难度、时长、'限额 16 人'，实战课为 '限额 12 人'）；强度条；课程详细介绍（来自 content.ts，并为每种课程补充第二句实操细节，例如基础拳击补充「每节课最后都会安排三个重沙袋回合，让你带着出拳的畅快感走出拳馆。」）；「需自带物品」及该课程对应装备提示；教练信息块（56px 字母徽章方块、姓名、职务与专长）；容量进度条（6px 石板灰轨道配按 booked/capacity 填充的信号橙进度条，附文字「已约 9 / 16 · 剩余 7 席」）；「本周其他同类场次」小按钮列表，点击可直接在抽屉内切换至该场次；底栏含主按钮「预约为免费体验课」→ ./index.html?class=<session id>#trial（已满员场次改为「致电前台加入候补」的 tel: 链接）及次按钮「关闭」。
   布局：右侧滑出面板，宽 460px（640px 以下 100vw）、全高、焦墨黑底、1px 石板灰左边框、内部独立滚动；顶栏与底栏在抽屉内吸顶/吸底。遮罩层为 70% 焦墨黑覆盖全屏。抽屉具 role dialog 与 aria-modal 并由课程名标记 aria-labelledby；打开时焦点移至关闭按钮，Tab 焦点锁在抽屉内部，Escape 与点击遮罩均可关闭，关闭后焦点返回触发格子并恢复页面滚动。当前选中的场次 id 通过 replaceState 同步至 URL（?class=…），关闭时移除。
   动效：抽屉以弹簧动效自 x 100% 滑入至 0（stiffness 420、damping 40）；遮罩 200ms 内从 0 淡入至 1；面板落位后内部区块以 40ms 错峰淡入上移 12px。点击「本周其他同类场次」切换时内容在 160ms 内交叉淡入淡出。减弱动态模式下取消滑动，以 120ms 淡入淡出即时开合。
7. **馆内守则与行动号召** — 四张守则瓦片，每张配等宽序号、Lucide 图标（Clock、Hand、Droplets、ShieldCheck）、Anton 24px 大写标题及一句话说明：「提前到场」—「开课 5 分钟后关闭训练区入口。提前十分钟到馆，从容缠手热身。」；「碰拳致意」—「每回合轮换搭档，尊重为你持靶的每一位伙伴。」；「用后擦拭」—「沙袋、卧推凳与杠铃使用后请随手擦净，每根立柱上都挂着消毒喷瓶。」；「提前告知教练」—「有旧伤、昨晚没睡好或休假刚归队，热身前告诉教练，我们会为你微调强度。」。下方接 CTA 面板：H2「第一节课」/「完全免费。」（第二行信号橙），配主按钮「预约体验」→ ./index.html#trial 与描边按钮「查看价格」→ ./index.html#pricing。
   布局：煤灰黑背景，上下内边距 96px。守则瓦片 4 列间距 20px（1024px 以下 2 列，640px 以下 1 列），每张 1px 石板灰边框、内边距 28px。CTA 面板 margin-top 96px：焦墨黑底，顶边贯通 10px 警示胶带，内边距 56px，flex space-between align-end，768px 以下堆叠。
   动效：瓦片按 70ms 错峰显现；CTA 标题使用标题行遮罩动画。
8. **页脚** — 与 index.html 共用同一 Footer 组件。
   布局：与首页页脚完全一致。

## 素材
- 图像：专为本设计制作的模板照片（可随本模板免费再分发）。请使用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/780d94b9-915b-4c06-9d9c-b81d44fea230/gym-floor.webp → public/images/gym-floor.webp（首页首屏背景；alt「昏暗仓库拳馆钢梁下悬挂的一排饱经训练的重沙袋」）；https://media.vibefather.ai/assets/780d94b9-915b-4c06-9d9c-b81d44fea230/ring-corner.webp → public/images/ring-corner.webp（实战对抗课程卡与抽屉、训练成果背景；alt「单一顶灯下缠着胶带的拳台角柱与深色围绳」）；https://media.vibefather.ai/assets/780d94b9-915b-4c06-9d9c-b81d44fea230/hand-wraps.webp → public/images/hand-wraps.webp（基础拳击课程卡与抽屉；alt「在训练凳上围绕指节缠绕黑色拳击护手带的双手」）；https://media.vibefather.ai/assets/780d94b9-915b-4c06-9d9c-b81d44fea230/heavy-bag.webp → public/images/heavy-bag.webp（重袋回合课程卡与抽屉；alt「铁链上晃动的黑色重沙袋与空中飘散的镁粉尘雾」）；https://media.vibefather.ai/assets/780d94b9-915b-4c06-9d9c-b81d44fea230/kettlebells.webp → public/images/kettlebells.webp（钢铁一小时课程卡与抽屉；alt「橡胶地垫上一排铸铁壶铃与一碗镁粉」）；https://media.vibefather.ai/assets/780d94b9-915b-4c06-9d9c-b81d44fea230/bench-gloves.webp → public/images/bench-gloves.webp（手靶精研课程卡与抽屉、免费体验课区块；alt「木凳上久经训练的拳击手套、跳绳与护手带」）。
- 图像：公有领域照片：https://thumb.wikimedia.org/wikipedia/commons/thumb/2/2a/Black_boxing_gloves.jpg/1920px-Black_boxing_gloves.jpg → public/images/black-gloves.jpg。用于新手问答区块（比例 4/5，object-position 30% 50%；alt「一副鞋带松垂的旧黑色真皮拳击手套」）。来源页 https://commons.wikimedia.org/wiki/File:Black_boxing_gloves.jpg，作者 Airman 1st Class Kerelin Molina（U.S. Air Force，经由 Wikimedia Commons），许可 Public domain。
- 图像：CC0 照片：https://thumb.wikimedia.org/wikipedia/commons/thumb/2/2b/Heavy_ropes._%2816589110973%29.jpg/1920px-Heavy_ropes._%2816589110973%29.jpg → public/images/heavy-ropes.jpg。用于体能引擎课程卡与抽屉以及周课表页头通栏摄影带（alt「粗壮盘绕的体能战绳特写」）。来源页 https://commons.wikimedia.org/wiki/File:Heavy_ropes._(16589110973).jpg，作者 Bernard Spragg（新西兰基督城，经由 Wikimedia Commons），许可 CC0 1.0。
- 图像：项目根目录编写 ASSETS.md，列出全部八张图片的路径、来源 URL、作者与许可：六张模板照片注明「Made for this template, redistributable with it」及各自 media.vibefather.ai 链接，black-gloves.jpg（Public domain，Airman 1st Class Kerelin Molina，U.S. Air Force）与 heavy-ropes.jpg（CC0 1.0，Bernard Spragg），并附三套字体包（OFL-1.1）与 lucide-react（ISC）。
- 图标：手写 public/favicon.svg：viewBox 0 0 32 32，32×32 方形填充 #0C0C0B，底部 32×8 色带绘制三条 45° #FF4F1F 斜纹多边形，居中放置加粗大写字母 'C'（[BRAND] 英文首字母）作为 SVG <text> x 16 y 21、text-anchor middle、font-family Impact, sans-serif、font-size 20、fill #EDEAE3。全部界面图标仅来自 lucide-react，不混用其他图标集且不另画 Logo。
- 字体：安装 @fontsource/anton、@fontsource-variable/archivo 与 @fontsource/jetbrains-mono，并按「项目配置」说明在 src/fonts.ts 中引入。Vite 会自动将 woff2 字体打包进 dist/。

## 禁忌事项
- 严禁任何形式的后端：无服务端代码、API 路由、数据库、鉴权、统计分析、预约服务、支付链接、邮件服务或第三方 API。体验课表单调用 preventDefault，仅变更本地 React 状态，绝不提交、存储或发送任何数据。
- 严禁从 fonts.googleapis.com、fonts.gstatic.com、Adobe Fonts 或任何 CDN 加载字体。仅通过 Fontsource 包本地自托管。
- 严禁引入任何 CDN <script>、<link> 或 import maps。所有脚本、样式、字体、图标和图片均在项目内并打包至 dist/。
- 严禁盗链外部图片：每张照片必须预先下载至 public/images/ 从本地加载，并在 ASSETS.md 中列出所有第三方素材。不使用 Unsplash、Pexels、Pixabay 等带独立许可条款的图库。
- 生产构建禁止生成 source maps（build.sourcemap false），且不得将 src/ 复制进 dist/。
- 必须使用相对资源路径（Vite base './'）。站内链接均为哈希锚点或文件名如 ./index.html、./index.html#trial、./index.html?class=mon-1730#trial 与 ./timetable.html?type=engine，绝不使用裸目录或前导斜杠。
- 除非用户要求，不要更换技术栈（Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + Motion + lucide-react + Fontsource，双 HTML 入口）。不引入路由库、UI 组件库、日历库或日期库。
- 严禁使用任何真实拳馆、拳击赛事推广方、管理机构或连锁健身品牌的标志、名称、标牌或受商标保护的课程体系名称。课程名称严格使用本文提供的六个虚构名称。
- 严禁使用真实拳手的姓名、头衔、战绩或语录。每位教练、会员、感言、数据与街道均须虚构。
- 严禁使用带有可识别人脸、可读文字、装备品牌名或拳套/沙袋/地垫/服饰商标的照片。仅限使用清单中的八张图片；教练仅用字母徽章，绝不用实拍或 AI 肖像。
- 严禁使用与运动商业品牌绑定的商业字体或定制展示字体：仅限 Anton、Archivo 与 JetBrains Mono（OFL）。
- 仅限使用 MIT、ISC、BSD、Apache-2.0、0BSD、CC0 或 Unlicense 许可的依赖（字体为 OFL）。严禁使用 Aceternity UI、Tailwind Plus / Tailwind UI 或付费模板代码；所有动效均从零手写实现。
- 全站仅限单一强调色：信号橙（#FF4F1F）及其悬停深色。不使用装饰性渐变（唯一允许的渐变是警示胶带斜纹、颗粒叠加和首屏可读性遮罩），不做发光效果、不做玻璃拟态卡片、不做圆角、不使用第二种强调色。
- 严格按「设计规范」动效说明响应 prefers-reduced-motion。每个交互元素须键盘可达并带 2px 信号橙焦点环；胶囊使用 aria-pressed，标签页使用 role tab，手风琴使用 aria-expanded，抽屉为带焦点锁定的模态对话框，表单错误使用 role alert。
- 必须在 1440×900 与 390×844 视口下零控制台报错且无页面级横向滚动条（仅跑马灯、今日开课条、课表图例与移动端筛选胶囊行可在容器内部横向滚动）。
- 将 dist/ 体积控制在 20 MB 以下（目标 8 MB 以内）。
- 严禁使用 lorem ipsum 占位符、注水文案或浮夸辞藻。默认值下严格采用本文给出的标题、排课表、价格、数字与行动号召。不添加 meta description、Open Graph 标签、JSON-LD 或 sitemap：仅保留 <title> 与 favicon。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/boxing-and-strength-gym-website · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可）· 申请移除：https://vibefather.ai/takedown
