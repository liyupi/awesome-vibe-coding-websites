> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑜伽馆网站

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为社区瑜伽馆 [BRAND] 构建一个双页面网站。场馆位于 [CITY] 的 [STREET]，创立于 [FOUNDED] 年，教授 [PRACTICE]。整体体验必须像一间真实、沉静的瑜伽馆：通透自然的空教室摄影、瑜伽垫与辅具静物、通俗易懂的三种练习流派说明、新手体验优惠、师资介绍、带单节折算价的会员对比、新手常见问题解答、支持按难度和流派筛选的周课表，以及可在客户端确认并保留垫位的预约弹窗。页面包括：`index.html`（首页）、`schedule.html`（本周课表）。所有功能均在浏览器端运行，不向任何服务器发送数据。

- 目标受众：车程不远、正考虑尝试第一节课的成年人，以及晚上 10 点在家对比课表的老会员。年龄层多元，以女性为主，通常会担心自己是教室里最生疏的新手；他们最想清楚了解第一次到馆是什么体验、以及具体花多少钱。
- 核心目标：用新手体验优惠吸引大家走上瑜伽垫，再用透明的会员方案留住常客。访客进入网站十秒内，就能感受到教室的静谧氛围、看到新手体验价，并找到本周适合初学者的课程。
- 语气风格：温暖、从容、具体，如同老师在门口迎接第一位新学员。句子简短，使用具体数字（分钟、价格、垫位数），不使用玄乎的养生黑话，不做任何医疗功效宣称，不使用感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/marcellus (OFL-1.1)、@fontsource-variable/mulish (OFL-1.1)
- 构建：`npm run build` → 输出静态文件到 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录放置两个真实 HTML 页面：`index.html`（入口 `src/main-home.tsx`）和 `schedule.html`（入口 `src/main-schedule.tsx`）。
  - `vite.config.ts` 配置：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), schedule: resolve(__dirname, 'schedule.html') } } }`。不要将 `src/` 复制进 `dist/`。
  - 通过 PostCSS 使用 Tailwind 3.4（tailwindcss + postcss + autoprefixer），`content: ['./index.html', './schedule.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的所有色彩以 kebab-case 键名（`sand`、`shell`、`card`、`fern`、`moss`、`clay`、`clay-deep`、`rule`、`night`）加入 `theme.extend.colors`，字体族配置为 `display: ['Marcellus', 'Georgia', 'serif']`、`sans: ['Mulish Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `18px`，并添加 `maxWidth: { container: '1160px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/marcellus/400.css'` 和 `'@fontsource-variable/mulish'`；在两个入口文件中同时导入 `src/fonts.ts` 和 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义，集中存放两个页面的所有文案、数字、课程、老师、会员档位、营业时间、FAQ 回答与图片路径）、`src/lib/brand.ts`（`brandSlug` 为将 [BRAND] 转为小写并将连续非字母数字字符替换为 `'-'` 后的标识符，中文品牌可提供对应拼音或英文 slug；`emailDomain` 为去掉连字符的 `brandSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写封装，键名统一以 `brandSlug + ':'` 为前缀）、`src/lib/useOpenNow.ts`（根据营业时间表计算场馆当前是否开放的指示器）。
  - 状态管理：`src/store/booking.ts` 是一个轻量外部状态源（`useSyncExternalStore`），用于维护弹窗状态 `{ classId, day, name }` 以及已确认预约垫位列表，并持久化到 `localStorage` 键 `brandSlug + ':spots'`。满员课程在客户端直接阻止预约（每节课容量来自 `content.ts`，预置已占垫位数在刷新后保持稳定）。
  - `src/components/` 中的组件：`Header.tsx`、`MobileMenu.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`LevelPill.tsx`、`Footer.tsx`；首页组件：`Hero.tsx`、`IntroOffer.tsx`、`Styles.tsx`（`StyleCard.tsx`）、`Teachers.tsx`（`TeacherCard.tsx`）、`Memberships.tsx`（`TierCard.tsx`）、`Faq.tsx`；课表页组件：`ScheduleMasthead.tsx`、`FilterBar.tsx`、`WeekGrid.tsx`（`DayColumn.tsx`、`ClassCard.tsx`）、`BookingModal.tsx`、`FirstTimers.tsx`。由 `src/pages/Home.tsx` 和 `Schedule.tsx` 负责组合，两页均渲染 `Header` 和 `Footer`。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的确切文件名将全部图片下载至 `public/images/`。构建过程本身不得发起任何网络请求。
  - 按「素材」要求编写 `public/favicon.svg`。两个 HTML 文件均包含 `<meta name='theme-color' content='#F5F1E8'>` 与 `<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。页面标题：`index.html` 为 `<title>[BRAND] — [CITY][STREET]瑜伽馆</title>`，`schedule.html` 为 `<title>本周课表 — [BRAND]</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 以及六张图片，总体积控制在 10 MB 以内。

## 变量
- [BRAND] — 瑜伽馆名称（默认："静水瑜伽"）。虚构的场馆名称，用于文字标识、页面标题、页脚、邮箱（`hello@` + 去连字符的 `brandSlug` + `.com`）及 `localStorage` 键前缀。不得使用真实场馆或连锁品牌名。
- [CITY] — 所在城市（默认："浙江·杭州"）。场馆所在城市，用于首屏眉标、到馆指引与页脚。街道名保持虚构感，仅城市可为真实地名。
- [STREET] — 所在街道（默认："椴树巷"）。场馆所在的虚构街道（如「椴树巷 9 号」），驱动地址和首屏文案。使用常见生活化词汇，不得使用真实地址。
- [PRACTICE] — 教授流派（默认："流瑜伽、阴瑜伽与修复瑜伽"）。场馆教授的三种流派，驱动三张流派卡片、周课表中的课程名称（保持 3 种流派与每周 20 节课）、筛选标签与老师专长。请严格保持恰好三个流派名称。
- [FOUNDED] — 创立年份（默认："2018"）。四位数字年份，驱动首屏眉标、文字标识副行「创立于 [FOUNDED]」、品牌故事和老师的「习练年限」描述。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/yoga-studio-website 的小型「Template by VibeFather」署名链接（默认：是；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语气和结构重写每一条标题、段落、标签与图片说明。布局、配色、字体和动效保持规范不变。
将全部文案、图片路径与链接集中在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续直接替换内容而无需改动组件。

## 设计规范
### 色彩
- 暖沙白 Sand `#F5F1E8` — 两个页面的主背景色、输入框填充色。
- 贝壳米 Shell `#EDE6D8` — 交替区块背景色（流派介绍、会员方案）、列表行与标签悬停填充、图片容器底色。
- 卡片白 Card `#FDFBF6` — 卡片表面（课程卡、教师卡、会员卡、预约弹窗）、浅色面板背景。
- 蕨青墨 Fern `#2A352F` — 标题与正文文字、主线框按钮、图标颜色、弹窗边框。
- 苔藓绿 Moss `#6E7F6A` — 辅助文字、图片说明、眉标、舒缓课程等级胶囊、营业中状态圆点。
- 陶土褐 Clay `#AE7A64` — 唯一强调色：主按钮、价格、体验优惠边框与标题点缀、已选筛选标签、焦点环。
- 深陶褐 Clay Deep `#916152` — 主按钮悬停与按压态、2 级难度胶囊。
- 细线米 Rule `#DCD3C2` — 1px 分隔细线、卡片边框、输入框边框、周课表日列分隔线。
- 夜墨绿 Night `#26302B` — 页脚背景、首屏遮罩底色、照片叠层遮罩（使用 `rgba(38,48,43,x)`）。

### 排版
- 展示字体：H1、H2、H3、课程名、老师姓名、大号价格、品牌文字标识：Marcellus (OFL)，字重 400
- 正文与界面：正文、眉标、按钮、导航、表单输入、课表时间、数字（时间与价格启用 `font-variant-numeric: tabular-nums`）：Mulish (OFL)，字重 400/600/800

### 布局与动效
- 间距：以 8px 为基础单位。主容器最大宽度 1160px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号层级：H1 `clamp(42px, 6vw, 88px)` Marcellus 400，行高 1.06，字距 0；H2 `clamp(32px, 4vw, 54px)` Marcellus 400，行高 1.1；H3 24px Marcellus 400，行高 1.25；导语 Mulish 400 18px / 1.7 Fern 85% 透明度；正文 Mulish 400 16px / 1.75（最大宽 64ch）；眉标 Mulish 800 12px 大写字母字距 0.18em Moss，前方配一条 24px × 1px 的 Clay 细线，间距 12px；说明文字 Mulish 400 13px Moss。按钮：高度 50px，左右内边距 28px，Mulish 600 14px，字距 0.06em。主按钮：Clay 填充、Card 文字。次按钮：1px Fern 边框、Fern 文字、透明底（位于照片上时改为 1px Card 边框、Card 文字）。小号按钮高 38px，左右内边距 16px，12px 字号。输入框：高 50px，1px Rule 边框，Card 填充，16px Mulish，聚焦时边框变 Clay。全站统一焦点环：2px Clay 外轮廓，偏移 3px。
- 圆角：卡片、照片、输入框、标签与弹窗统一 18px 圆角。仅等级胶囊、筛选标签、教师姓名缩写圆章和营业状态圆点使用 999px 全圆角。
- 动效：缓动曲线：`--ease-out` 为 `cubic-bezier(0.22, 0.61, 0.36, 1)`，用于入场显隐与弹窗；`--ease-io` 为 `cubic-bezier(0.65, 0, 0.35, 1)`，用于筛选切换与 FAQ 手风琴。整体缓慢平缓——不回弹、不突兀。
- 动效：入场显现：被 `<Reveal>` 包裹的区块初始为 `opacity: 0`、`translateY(16px)`，当进入视口 15% 时以 900ms `--ease-out` 过渡至静止状态（Motion `whileInView`，`viewport={{ once: true }}`）。同级兄弟元素按 `index` 属性依次错峰 100ms。
- 动效：首屏照片：页面加载时图片在 2600ms 内以 `--ease-out` 从 1.05 缩放到 1.0；向下滚动离开首屏时，图片沿纵向平移 0% 至 8% 高度（Motion `useScroll`，`offset: ['start start', 'end start']`）。H1 两行文字在加载后 300ms 启动，从 `translateY(24px)` 与 `opacity: 0` 依次错峰 160ms 上浮显现。
- 动效：呼吸圆点：首屏主标题下方一枚 10px Clay 圆形，以 5000ms `ease-in-out` 循环在 1 到 1.5 倍间缩放（模拟吸气/呼气）；开启减少动效时定格为静态圆点。
- 动效：课程卡片：悬停时上浮 4px 并在 300ms 内将边框柔和过渡为 Fern；点击打开 `BookingModal`。切换筛选条件时，卡片先淡出（透明度与 8px 纵向位移），再以 350ms `--ease-io` 重新错峰显现。
- 动效：预约弹窗：Night 遮罩在 300ms 内淡入至 45% 透明度；Card 面板在 380ms 内以 `--ease-out` 上浮 24px 并淡入；关闭时在 260ms 内反向收起。确认页在面板内部交叉淡入，垫位编号在 600ms 内逐字打出。按 Escape 或点击遮罩均可关闭。
- 动效：FAQ 折叠面板：高度从 0 过渡至 auto、透明度从 0 到 1，耗时 340ms `--ease-io`；右侧 Plus 图标旋转 45 度变为叉号。
- 动效：会员方案卡片：中间主推档位使用 1px Clay 描边并整体抬升 8px；悬停每张卡片时，单节折算价数字在 500ms 内滚动计数至对应单节实付价格。
- 动效：顶部导航栏：位于首页照片首屏之上时初始透明并采用 Card 文字；向下滚动超过 40px 后，以 250ms 过渡为 94% 不透明度的 Sand 背景、`backdrop-filter: blur(10px)`、Fern 文字及 1px Rule 底边。`schedule.html` 页面从顶部起即为实底状态。
- 动效：文本链接：`.link-draw` 在悬停与 `focus-visible` 时，以 300ms `--ease-out` 从 0% 向 100% 宽度生长出一条 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` — 禁用首屏缩放与视差、H1 上浮、呼吸圆点、数字滚动、逐字打出及筛选错峰动效（直接静止渲染），仅保留色彩与边框的悬停反馈。需在 `index.css` 中使用 `@media` 并在组件中结合 Motion 的 `useReducedMotion`。
- 视觉与图像：仅使用真实感摄影，氛围静谧通透，全部六张照片专为本模板制作且风格高度一致：柔和自然光、浅色原木、亚麻织物与绿植、安静的空教室与静物辅具、纪实编辑质感与细腻颗粒。两类照片严格区分、绝不混用：一类是空间与静物照片（首屏、三张流派卡、晚间烛光教室——不出现人物、手部或人脸）；另一类是教师肖像照（AI 生成的虚构人物，仅限肩部以上正面或微侧头肩肖像，自然光拍摄，绝非全身姿势、绝不手触辅具、不酷似任何真实人物，作为占位图方便场馆后续替换为真实团队照）。课表与课程中的老师标记绝不使用照片，统一使用代码绘制的姓名缩写圆形章。所有画面不得出现可读文字或品牌标志。所有照片均使用 `object-fit: cover` 并套用「素材」指定的 `object-position`，统一 18px 圆角且无阴影；位于 Sand 背景上的照片加 1px Rule 描边。照片下方说明文字采用 Mulish 13px Moss。纯代码绘制元素包括：favicon、文字标识（纯字体）、等级胶囊、老师缩写圆章、呼吸圆点、分隔线及弹窗垫位确认卡。图标仅使用 `lucide-react`，统一描边宽度 1.5。

## 页面与区块
### 首页 (`index.html`)
1. **内容文件与文案规范** — 以下全部文案均基于默认值编写（[BRAND] = 静水瑜伽，[CITY] = 浙江·杭州，[STREET] = 椴树巷，[PRACTICE] = 流瑜伽、阴瑜伽与修复瑜伽，[FOUNDED] = 2018）。请将每个字符串、数字和列表都放入 `src/content.ts` 并由组件读取，两页共用同一内容文件。若任何变量值发生变化，请同步改写所有标题、流派卡片、课程、老师简介、会员档位、营业时间与 FAQ 回答，使内容契合新场馆且真实可信，同时保持相同的结构、数量与篇幅（3 种流派、每周 20 节课、4 位老师肖像、3 档会员）。所有人物、课程、街道与数据均为虚构。全站统一使用的场馆设定：地址 `[CITY][STREET] 9 号`；电话 `(0571) 5550-0129`；邮箱 `hello@` + `emailDomain`（默认 `hello@stillwateryoga.com`）；单间教室，18 张垫位；辅具免费借用；营业时间（按客户端时钟计算）：周一至周五 6:00–21:00，周六 7:30–17:00，周日 8:00–16:00。新手体验价：14 天内任选 3 节课 ¥180。单次体验 ¥120，10 次课包 ¥980（单节 ¥98），月度畅练 ¥720。瑜伽垫、瑜伽砖、伸展带和毛毯全部免费提供；课后备有热茶。教师肖像为贴合默认师资的 AI 生成虚构人物（不酷似任何真实个体）；alt 统一标明「虚构瑜伽教师肖像」，方便场馆自行替换为真实照片。
   布局：无
   动效：无
2. **顶部导航栏（全站共用）** — 左侧：品牌文字标识「[BRAND]」（Marcellus 22px，字距 0.05em），下方副行「瑜伽馆 · 创立于 [FOUNDED]」（Mulish 800 10px，字距 0.22em），点击跳转 `./index.html`。中部导航（Mulish 600 14px）：「本周课表」→ `./schedule.html`、「课程流派」→ `./index.html#styles`、「师资团队」→ `./index.html#teachers`、「会员方案」→ `./index.html#membership`。当前所在页面链接下方显示 1px 下划线。右侧：主按钮「预约课程」→ `./schedule.html`，以及 820px 以下显示的汉堡按钮（Lucide Menu 22px），点击展开 `MobileMenu`：全屏 Shell 面板，导航链接采用 Marcellus 28px，底部放置预约按钮，右上角放置关闭图标。
   布局：顶部固定，高度 76px，与主容器对齐。仅在首页首屏照片上方初始透明且使用 Card 文字。移动端菜单覆盖全视口，从右侧 300ms 滑入。
3. **首屏** — 背景照片为 `hero-studio.webp`，叠加一层 Night 渐变遮罩，在文字区后方加深至约 `rgba(38,48,43,.55)` 以保证浅色文案清晰可读；移动端在粘性顶栏下方增加顶部留白，并让导航栏保持实底背景，确保 H1 不被遮挡。眉标（Card 文字，前方细线为 60% 透明度 Card）：「[STREET] · [CITY] · 创立于 [FOUNDED]」。双行 H1 主标题：「走进教室前，」/「*先慢下来。*」。导语（88% 透明度 Card，最大宽 560px）：「[BRAND] 坐落在 [STREET]，只有一间明亮的教室、18 张垫位、免费借用的辅具，还有先学会教课、再学会谈推广的老师。一周七天教授 [PRACTICE]，我们很懂第一节课的拘谨。」双按钮：主按钮「领取 3 节 ¥180 体验课」→ `./index.html#intro`，照片上次按钮「查看本周课表」→ `./schedule.html`。按钮下方为呼吸圆点与提示文案（70% 透明度 Card）：「推门吸气，起身呼气。」底部四列数据账单条（数值 Marcellus 26px Card，标签 Mulish 800 12px 70% 透明度）：「3 节 ¥180」/「新手体验，14 天有效」；「20 节课」/「每周排课，全阶段可选」；「18 张垫位」/「单间教室，从不拥挤」；「每周 7 天」/「早 6 点至晚 9 点」。
   布局：高度 92svh，最小高 640px，最大高 980px。图片 `object-fit: cover`，`object-position: 50% 55%`。渐变遮罩为 `linear-gradient(180deg, rgba(38,48,43,0.44) 0%, rgba(38,48,43,0.10) 35%, rgba(38,48,43,0.22) 60%, rgba(38,48,43,0.78) 100%)`。内容块锚定在容器左下角，距底部数据条上方 120px，最大宽 760px。数据条绝对定位贴底，与主容器同宽，顶部 1px 25% 透明度 Card 分隔线，4 列等宽，内边距 `24px 0 32px`。768px 以下：H1 字号 42px，数据条变为 2×2 网格，按钮全宽纵向堆叠。
4. **新手体验优惠** — 区块 `id='intro'`（首屏跳转定位时需留出粘性导航栏高度）。一块与主容器对齐的宽幅 Card 面板，1px Clay 描边、18px 圆角，左侧配一枚代码绘制的票券风格数字视觉块（「3」）：左侧含眉标「初次到访」、H2「三节课，一百八十元，两周有效。」以及正文「刚来到 [BRAND]，还是第一次接触瑜伽？14 天内任选 3 节课仅需 ¥180——瑜伽垫与辅具免费提供，在你准备好之前，我们绝不推销办卡。」；右侧为主按钮「从本周课表开始」→ `./schedule.html`，下方小字「线上留垫，到馆付款。」面板右上角附 Mulish 13px Moss 附注：「每人限享一次，尺度宽松。」
   布局：Sand 背景，面板与主容器对齐，区块上下内边距 40px，内部双栏（7 栏文字 / 偏移 1 栏后的 4 栏按钮），垂直居中，内边距 48px。768px 以下纵向堆叠，按钮全宽。
5. **课程流派** — 区块 `id='styles'`。眉标「我们的课程」，H2「三种流派，一间教室。」三张卡片（仅使用教室与静物照片——绝不出现人物；阴瑜伽卡片选用静态辅具照，修复瑜伽使用晚间烛光教室照）：1）「流瑜伽」— 照片 `mats-still.webp`，alt「窗边木架上整齐卷放的瑜伽垫与叠好的毛毯」—「把动作系在呼吸上，一个体式自然流向下一个。你会感到身体微微发热、薄汗初出，整堂课有一条清晰的节奏主线。清晨 6:30 的晨光课就是这一节，比咖啡更醒神。」— 胶囊标签「1–2 级 · 60 分钟」。2）「阴瑜伽」— 照片 `props-still.webp`，alt「浅木台面上摆放的瑜伽砖、伸展带与陶碗」—「贴近地面的长时间安静停留，每个体式保持两到五分钟。当你彻底不再用力，深层伸展才真正发生——听起来轻松，做起来很有分量。」— 胶囊标签「全级别 · 60 分钟」。3）「修复瑜伽」— 照片 `candle-studio.webp`，alt「微暗教室里铺开的烛光与折叠毛毯」—「抱枕、毛毯，几乎不需要任何发力。晚上 7:30 的课程在烛光中收尾，老学员常把它称作一场算数的午睡。带着疲惫来，轻盈地回家。」— 胶囊标签「舒缓 · 75 分钟」。每张卡片底部均提供按钮「查找课程」→ `./schedule.html?style=<slug>`（课表页自动筛选到对应流派；无参数打开时显示全部课程，绝不报错）。
   布局：Shell 背景。三列等宽（间距 24px），Card 卡片配 1px Rule 边框、内边距 28px：顶部 4:3 照片（18px 圆角）、名称 Marcellus 26px、正文 Mulish 15px / 1.7、胶囊标签、小号次按钮。900px 以下纵向堆叠。
6. **师资团队** — 区块 `id='teachers'`。眉标「授课老师」，H2「四位老师，四个走进来的理由。」四张卡片配 AI 生成的虚构教师肖像（4:3，自然柔和的教室光线）：1）`teacher-amara.webp`，alt「虚构瑜伽教师肖像，林安岚」— 林安岚 (Amara Chen) —「流瑜伽主理」—「十二年习练经验，最近五年都在 [BRAND]。曾在迈索尔与各地进修，负责早间晨光课与 2 级流瑜伽。」— 教学理念「*『稳定永远胜过速度。』*」—「周一、三、五授课」。2）`teacher-devon.webp`，alt「虚构瑜伽教师肖像，戴维安」— 戴维安 (Devon Alvarez) —「阴瑜伽与呼吸」—「从长跑转入瑜伽，却因为静坐停留了下来。主讲午间阴瑜伽以及周六的呼吸工作坊。」—「*『当你不再和身体较劲，体式才真正开始。』*」—「周二、四、六授课」。3）`teacher-priya.webp`，alt「虚构瑜伽教师肖像，普莉雅」— 普莉雅 (Priya Raman) —「修复瑜伽」—「十年修复瑜伽与瑜伽休息术教学经验。她坚信晚间 7:30 的课才是一天里真正的主角，也围绕这节课安排自己的生活。」—「*『休息是一门需要练习的技艺。』*」—「周三、五、日授课」。4）`teacher-sam.webp`，alt「虚构瑜伽教师肖像，沈山姆」— 沈山姆 (Sam Whitfield) —「基础入门与社区」—「习练六年，始终保持好奇。负责零基础入门课，不靠任何记忆技巧，两周就能记住每位学员的名字。」—「*『按时到场，就已经完成了全部练习。』*」—「周一、六、日授课」。所有肖像仅为头肩近景（禁止全身姿势，禁止手部触碰辅具），按 3:4 统一构图裁切以确保四张卡片高度一致。
   布局：浅暖白背景。桌面端四列等宽（间距 24px），1024px 以下为 2×2，640px 以下单列。卡片结构：顶部肖像（4:3，18px 圆角）、姓名 Marcellus 24px、职务 Mulish 800 12px Clay、简介 Mulish 15px / 1.6、教学理念 Mulish 600 斜体 15px 深咖色、授课日说明。
7. **会员方案** — 区块 `id='membership'`。眉标「会员与价格」，H2「账目清楚，不签长约。」三张档位卡片：1）「单次体验」— ¥120 —「随时任选一节课。带朋友同来也是同价；无需优惠码，没有隐藏条款。」— 单节折算行「单节 ¥120」。2）「10 次课包」（主推档位，1px Clay 描边，抬升 8px）— ¥980 —「包含 10 节课，有效期四个月。支持家人共享，次卡由我们代为记录，省心透明。」— 单节折算行「单节 ¥98 — 立省 ¥220」。3）「月度畅练」— ¥720 —「所有常规课与流派不限次参与，包含工作坊开放时段。每年可免费暂停两次，无需理由。」— 单节折算行「月练 9 次折合 ¥80/节 — 多数会员每月来 11 次」。网格下方附注：「以上全部方案均包含瑜伽垫、辅具与课后热茶。随时可停，大门永远向你敞开。」每张卡片按钮：「到馆付款」（次按钮，非支付链接，跳转 `./schedule.html`）。
   布局：Shell 背景。三列（间距 24px），中间档位抬升 8px 且以 Clay 描边。Card 卡片表面，内边距 32px：档位名 Mulish 800 12px Moss、价格 Marcellus 44px Fern、描述 Mulish 15px / 1.7、单节折算行 Mulish 600 13px Clay、全宽次按钮。900px 以下纵向堆叠并取消抬升。
8. **常见问题** — 眉标「第一节课之前」，H2「每天被问一遍的问题，都在这里。」五条手风琴折叠项：1）「需要自带什么？」—「带着你自己和宽松舒适的衣物就行。瑜伽垫、瑜伽砖、伸展带和毛毯都可以免费借用——大多数人第一个月都是轻装前来。」2）「课程难度级别怎么区分？」—「全级别：会呼吸就是唯一前提。1 级会加入站立体式串联，2 级默认熟悉常见体式，舒缓课则全程贴地放慢。每位老师都会给出进阶与退阶两种选项。」3）「迟到了还能进教室吗？」—「开课即闭门——我们只有一间教室，推门声会打断大家的专注。提前五分钟到馆，时间刚刚好。」4）「我弯腰摸不到脚尖怎么办？」—「教室里曾经有一半人都摸不到。脚尖只是一个方向，不是终点；每个体式都有贴合你今天身体状态的版本。」5）「馆内有淋浴间吗？」—「有一间，备有干净毛巾。不过课后的那杯热茶，通常是大家愿意多待一会儿的更好理由。」
   布局：Sand 背景，折叠行之间以 1px Rule 分隔，问题使用 Marcellus 20px，回答为 Mulish 16px / 1.75 最大宽 64ch，右侧放置 Plus 图标。容器最大宽 760px。
9. **页脚（全站共用）** — Night 深色背景。四列排布：1）品牌文字标识「[BRAND]」（Marcellus 22px Card），下方「瑜伽馆 · [CITY][STREET]」。2）「找到我们」：地址「[STREET] 9 号」、「[CITY]」、电话 `(0571) 5550-0129`、`hello@` + `emailDomain`。3）「营业时间」：周一至周五 6:00–21:00，周六 7:30–17:00，周日 8:00–16:00，附注「教室在开课前 15 分钟开放」。4）「馆内导航」：「本周课表」→ `./schedule.html`、「课程流派」→ `./index.html#styles`、「师资团队」→ `./index.html#teachers`、「会员方案」→ `./index.html#membership`。底部分隔线为 1px 15% 透明度 Card，下方一行「© [BRAND]。先呼吸，再出发。」及可选的 [CREDIT] 链接。文字为 80% 透明度 Card，链接采用 Card 配 `.link-draw` 动效。
   布局：上下内边距 72px，四列等宽，底栏距分隔线 40px。768px 以下改为两列，更窄屏幕单列堆叠。

### 本周课表 (`schedule.html`)
1. **课表页头** — 顶部导航栏从加载起即为实底。眉标「本周课表」，H1「二十节课，一间安静的教室。」导语（最大宽 620px）：「按难度或流派筛选，点击任意课程即可在当前浏览器保留垫位。到馆后再付款——现金、刷卡或已购会员卡均可。」右侧显示当前营业状态胶囊（Moss 圆点 + 根据营业时间表实时计算的「营业中 · 21:00 闭馆」等文案）与小字「以本地时间为准；据说教室挂钟准得像原子钟。」
   布局：Sand 背景，与主容器对齐，顶部内边距 136px（含顶栏高度）+ 底部 48px。H1 最大宽 720px。页头底边为 1px Rule，距正文下方 64px。860px 以下营业状态胶囊换行至导语下方。
2. **筛选栏** — 紧贴顶部导航栏下方吸顶（`top: 76px`），96% 不透明度 Card 背景配毛玻璃模糊与 1px Rule 底边。左侧「难度」胶囊组（999px 圆角）：「全部难度」、「舒缓」、「1 级」、「2 级」。右侧「流派」胶囊组：来自 [PRACTICE] 的三个流派加「全部流派」。每组单选，激活项填充 Fern 且文字为 Card。最右侧实时统计「本周共 20 节课」并随筛选联动，任一筛选激活时出现「重置」文字按钮。
   布局：768px 以下筛选胶囊支持横向滚动，统计与重置按钮固定靠右。胶囊填充切换耗时 150ms。
3. **周课表网格** — 周一至周日七列，列头仅显示星期名（Mulish 800 12px Moss），不显示任何具体日期（课表按周循环）。每列内的课程卡片按时间升序排列：时间（Mulish 600 13px，`tabular-nums`）、课程名（Marcellus 19px）、难度胶囊、时长标注「60 分钟」、28px 老师圆形标记（仅使用代码绘制的姓名缩写圆形章，Shell 底色 + Fern 缩写，绝不使用照片）、余位提示（「剩余 4 席」或「已满 · 前台候补」）。每周固定 20 节课（示例排期与老师缩写对应）：周一 6:30 晨光流瑜伽（2 级，60 分，AC）、12:15 阴瑜伽与呼吸（全级别，45 分，DA）、18:00 慢流瑜伽（1 级，60 分，AC）、19:30 烛光修复（舒缓，75 分，PR）；周二 6:30 晨光流瑜伽（2 级，60 分，AC）、12:15 午间轻流（全级别，45 分，SW）、18:00 基础入门（1 级，75 分，SW）、19:30 深度阴瑜伽（全级别，60 分，DA）；周三 6:30 慢流瑜伽（1 级，60 分，PR）、9:30 晨间舒缓（舒缓，60 分，PR）、18:00 流瑜伽 2 级（2 级，60 分，AC）、19:30 修复与颂钵（舒缓，75 分，PR）；周四 6:30 晨光流瑜伽（2 级，60 分，AC）、12:15 阴瑜伽与呼吸（全级别，45 分，DA）、18:00 慢流瑜伽（1 级，60 分，SW）、19:30 深度阴瑜伽（全级别，60 分，DA）；周五 6:30 流瑜伽 2 级（2 级，60 分，AC）、18:00 社区公益流瑜伽（全级别，60 分，SW，标签「随喜付费」）、19:30 烛光修复（舒缓，75 分，PR）；周六 8:00 基础入门（1 级，75 分，SW）、9:30 全级别流瑜伽（全级别，60 分，AC）、11:00 呼吸工作坊（全级别，90 分，DA）；周日 9:00 慢流瑜伽（1 级，60 分，PR）、11:00 阴瑜伽与茶席（全级别，75 分，DA）、17:00 周末修复重启（舒缓，60 分，PR）。每节课均映射到三种流派之一以支持流派筛选。20 节课中有 2 节按课程 ID 稳定预置为满员状态：满员卡片使用弱化色标题搭配「已满」胶囊，绝不对标题加删除线；「已满 · 候补」保持单行；「随喜付费」以独立胶囊显示在课程标题上方。筛选器默认「全部难度」与「全部流派」（初次到访者一眼看到全部排课）。同排卡片高度对齐；760px 以下转为按日纵向列表并配吸顶星期栏（禁止横向滚动）。
   布局：Sand 背景。桌面端 7 列等宽、间距 16px（每列最小宽 150px）；1024px 至 760px 间整表支持横向滚动（按列 `scroll-snap`，两侧边缘渐隐）。课程卡片：Card 表面、1px Rule 边框、18px 圆角、16px 内边距、纵向排列，悬停上浮 4px。被筛除的卡片以淡出离场（Motion `AnimatePresence` + `popLayout`）。
4. **预约弹窗** — 点击任意未满课程卡片打开（点击满员卡片则轻微抖动并提示前台候补说明）。Card 面板内容：眉标「保留垫位」、课程名（Marcellus 28px）、详情行（星期与时间 · 难度 · 时长 · 老师全名）、说明正文「开课后为您保留垫位十分钟。到馆付款——单次 ¥120，体验课包与会员卡均适用。」姓名输入框（必填，占位提示「签到姓名」）。按钮：主按钮「为我留垫」（输入姓名前禁用）、次按钮「改天再来」。确认后在面板内交叉淡入至成功视图：逐笔描绘的 Fern 勾选圆环、标题「已为您留好。」（Marcellus 30px）、「预约人：[NAME]」、「第 12 / 18 号垫位」（基于预置已占数加本次预约计算）、课程详情行、小字「已保存在当前浏览器——习惯稳妥的话可以截个图。教室垫上见。」按钮「再约一节」（关闭弹窗）与「返回首页」→ `./index.html`。预约记录持久化在 `localStorage` 中，已约课程卡片上显示「已为您保留」。
   布局：固定全屏遮罩（45% 透明度 Night），居中 Card 面板最大宽 480px、内边距 24px、18px 圆角，焦点锁定，支持 Escape 与点击遮罩关闭。面板入场动效遵循「动效」规范。480px 以下面板贴底全宽并保留顶部圆角。
5. **初次到访提示条** — 位于页脚上方的 Shell 横幅：左侧含眉标「第一节课小清单」及单行带 Lucide Check 图标的要点「提前 10 分钟到馆」「垫具全部免费提供」「可穿可不穿袜子，欢迎带问题来」；右侧为主按钮「领取 3 节 ¥180 体验课」→ `./index.html#intro`，配小字「到馆付款，无需线上绑卡。」
   布局：通栏背景，内容与主容器对齐，双栏（8 栏 / 偏移 1 栏后的 3 栏），上下内边距 72px。768px 以下纵向堆叠，按钮全宽。

## 素材
- 图像：专为本模板制作的摄影照片（可随模板自由分发）。使用 `curl -L -o` 将以下全部图片下载至 `public/images/`：https://media.vibefather.ai/assets/759c26bd-aebe-42a7-b843-360f97ba8db8/hero-studio.webp → `public/images/hero-studio.webp`（首页首屏、流派卡「流瑜伽」；`object-position: 50% 55%`；alt「阳光明亮的空瑜伽教室，浅色原木地板、绿植与叠放的瑜伽垫」）；https://media.vibefather.ai/assets/759c26bd-aebe-42a7-b843-360f97ba8db8/candle-studio.webp → `public/images/candle-studio.webp`（流派卡「修复瑜伽」；alt「微暗瑜伽教室中整齐摆放的蜡烛与折叠毛毯」）；https://media.vibefather.ai/assets/759c26bd-aebe-42a7-b843-360f97ba8db8/teacher-amara.webp → `public/images/teacher-amara.webp`（教师卡林安岚；alt「虚构瑜伽教师肖像，林安岚」）；https://media.vibefather.ai/assets/759c26bd-aebe-42a7-b843-360f97ba8db8/teacher-devon.webp → `public/images/teacher-devon.webp`（教师卡戴维安、流派卡「阴瑜伽」；alt「虚构瑜伽教师肖像，戴维安」）；https://media.vibefather.ai/assets/759c26bd-aebe-42a7-b843-360f97ba8db8/teacher-priya.webp → `public/images/teacher-priya.webp`（教师卡普莉雅；alt「虚构瑜伽教师肖像，普莉雅」）；https://media.vibefather.ai/assets/759c26bd-aebe-42a7-b843-360f97ba8db8/teacher-sam.webp → `public/images/teacher-sam.webp`（教师卡沈山姆；alt「虚构瑜伽教师肖像，沈山姆」）。共计六个图片文件。
- 图像：在项目根目录编写 `ASSETS.md`，用表格记录路径、来源 URL、作者与许可证——每张照片占一行（来源 `media.vibefather.ai, made for this template`，作者 `VibeFather`，许可 `Distributed with the template`），并补充 `@fontsource/marcellus`、`@fontsource-variable/mulish`（OFL-1.1）与 `lucide-react`（ISC）的条目。严禁替换为图库网站图片（Unsplash、Pexels、Pixabay）或含真实人物、面孔或可读商标的图片。
- 图标：仅使用 `lucide-react`：`CalendarDays`、`Menu`、`X`、`Plus`、`Check`、`ArrowRight`、`Clock`、`Phone`、`Mail`、`MapPin`、`Sun`、`Moon`、`Wind`、`Flower2`、`Leaf`、`Heart`、`Sparkles`、`Users`。描边宽度 1.5，尺寸 16–24px，颜色继承父级。手写 `public/favicon.svg`：`viewBox="0 0 32 32"`，填充 `#2A352F` 的 32×32 圆角矩形（`rx="9"`），中央以 Card（`#FDFBF6`）三条简洁花瓣弧线绘出莲花意象。不设其他 Logo：馆名始终以纯字体排版呈现。
- 字体：安装 `@fontsource/marcellus` 与 `@fontsource-variable/mulish`，并按「工程配置」在 `src/fonts.ts` 中导入。由 Vite 将 woff2 文件打包进 `dist/`。
- 图像：代码绘制元素包括：favicon、教师缩写圆章、难度与筛选胶囊、呼吸圆点、营业状态圆点、预约确认勾选圆环、分隔线以及周课表列线。不再引入其他位图、插画或地图瓦片。

## 禁忌事项
- 严禁后端、表单提交或任何 API 请求：预约记录、垫位容量与确认状态全部仅存于浏览器 `localStorage`，不产生扣款或网络发送。
- 所有站内链接均须指向明确文件名（`./index.html`、`./schedule.html`、`./schedule.html?style=yin`、`./index.html#intro`）——不得指向裸目录；无参数打开 `schedule.html` 时显示全部课程。
- 全部资源自托管：字体通过 Fontsource，图标使用 npm 包或内联 SVG，图片下载至 `public/images/`。严禁 CDN `<script>` 或 `<link>`、Google Fonts 或任何统计脚本。
- 生产构建必须压缩，关闭 source map，不得将 `src/` 复制到 `dist/`，单条 `npm run build` 命令即可完成，且 `dist/` 总大小须小于 10 MB。
- 肖像与教室照片均为 AI 生成的虚构画面（不酷似任何真实个体），仅作模板占位，不得出现真实人物。
- 全站严禁任何医疗或疗效宣称；仅描述主观体验（例如「轻盈地回家」，绝不使用「疗愈」「治好」「改善病症」等措辞）。
- 除「创立于 [FOUNDED]」外，全站不得出现具体日历日期或年份；周课表不含日期、按周循环，网站绝不显示当天日期。
- 除页脚可选署名链接外，站点内不得提及 VibeFather 或其他任何品牌；所有文案均为原创自然流畅的简体中文。
- 全面尊重 `prefers-reduced-motion`：禁用视差、呼吸圆点、数字滚动、逐字打出与错峰筛选动画，仅保留颜色与边框悬停状态。
- 网站须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行；弹窗支持纯键盘操作并在开启时锁定焦点，所有交互元素均有清晰可见的焦点环。
- 文案保持具体克制：杜绝占位假文、空洞套话或养生陈词；时间、价格与容量一律从 `src/content.ts` 读取。

---
— Prompt by VibeFather · https://vibefather.ai/t/yoga-studio-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
