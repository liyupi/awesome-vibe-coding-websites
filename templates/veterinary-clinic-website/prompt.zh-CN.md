> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 宠物诊所网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为位于 [CITY]、联系电话 [PHONE]、自 [FOUNDED] 年起营业的小动物宠物诊所 [BRAND] 构建一座双页网站。整体氛围应当像一家好诊所推门时的感受：平静、温暖、专业可靠。首页包含传递承诺的首屏、既绝不会错过又不会令人恐慌的急诊提示带、六项诊疗服务、三位兽医简介以及四条常青养宠贴士。来访页包含带「当前营业」指示灯的营业时间、代码绘制的微缩地图、非营业时间急诊指南以及新患宠登记表（纯客户端运行）。页面文件：`index.html`、`visit.html`。全部功能在浏览器本地运行，不向任何服务器提交数据。

- 目标受众：车程不久的周边宠主——养猫养狗的家庭、偶尔带着兔子的主人，以及略带紧张的新手领养人。他们大多在手机上浏览，希望按顺序快速找到诊疗项目、营业时间、急诊电话以及能看见模样的兽医。
- 目标：促成首次到诊预约，并成为宠主存进通讯录的急诊联络号码。访客在十秒内即可看清照护承诺、当前营业状态与急诊专线。
- 语调：温暖、平实、不急不躁——就像人人盼望遇到的那位前台接待员。多用短句，绝不堆砌未经解释的医学术语；可以对毛孩子略带温和幽默，但绝不调侃主人。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/comfortaa (OFL-1.1)、@fontsource-variable/albert-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。在项目根目录放置两个真实 HTML 页面：`index.html`（入口 `src/main-home.tsx`）与 `visit.html`（入口 `src/main-visit.tsx`）。
  - `vite.config.ts` 配置：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), visit: resolve(__dirname, 'visit.html') } } }`。不得将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content` 设为 `['./index.html', './visit.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」中的所有色彩按短横线命名（`warm-white`、`mist`、`card`、`teal`、`teal-deep`、`teal-mist`、`ink`、`slate`、`honey`、`honey-deep`、`coral-alert`、`rule`）加入 `theme.extend.colors`，并配置 `fontFamily: { display: ['Comfortaa', 'Georgia', 'serif'], sans: ['Albert Sans Variable', 'system-ui', 'sans-serif'] }`。将 `borderRadius.DEFAULT` 设为 `16px`，新增 `maxWidth: { container: '1160px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/comfortaa/500.css'`、`'@fontsource/comfortaa/700.css'` 与 `'@fontsource-variable/albert-sans'`；两个入口文件均引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型定义的全部文案、服务、兽医、贴士、营业时间、急诊专线、表单标签与图片路径）；`src/lib/brand.ts`（`brandSlug` 为 [BRAND] 转小写后将连续非字母数字字符替换为 `'-'`，`phoneDigits` 为仅保留数字的 [PHONE] 用于 `tel:`，`emailDomain` 为去掉连字符的 `brandSlug + '.com'`）；`src/lib/storage.ts`（用 `try/catch` 封装的安全 `localStorage` 读写，键名以 `brandSlug + ':'` 为前缀）；`src/lib/useOpenNow.ts`（根据营业时间表与客户端时钟实时计算是否营业）。
  - 状态管理：`src/store/patient.ts` 为轻量外部状态仓库（`useSyncExternalStore`），保存表单草稿 `{ petName, species, age, reason, ownerName, ownerPhone }` 与提交标记，持久化至 `localStorage` 键 `brandSlug + ':patient'`。已保存的登记会渲染为确认卡片；点击「再登记一只」清除状态。
  - `src/components/` 下组件：`Header.tsx`、`MobileMenu.tsx`、`Reveal.tsx`（Motion `whileInView` 包装器）、`Eyebrow.tsx`、`PawIcon.tsx`（手绘 SVG 爪印）、`Footer.tsx`；首页组件：`Hero.tsx`、`EmergencyBand.tsx`、`Services.tsx`（`ServiceCard.tsx`）、`Vets.tsx`（`VetCard.tsx`）、`CareTips.tsx`；来访页组件：`HoursCard.tsx`（`OpenNowPill.tsx`）、`MiniMap.tsx`（内联 SVG）、`OutOfHours.tsx`、`PatientForm.tsx`（`SpeciesPicker.tsx`、`ConfirmationCard.tsx`）。`src/pages/Home.tsx` 与 `Visit.tsx` 负责组合，两页均渲染 `Header` 与 `Footer`。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」中的全部图片下载至 `public/images/`。构建过程本身不发起任何网络拉取。
  - 按「素材」规范创建 `public/favicon.svg`。两个 HTML 文件均设置 `lang` 属性、`<meta name='theme-color' content='#FDFBF7'>` 与 `<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。页面标题：`index.html` 为 `<title>[BRAND] — 温柔守护[CITY]的毛孩子</title>`，`visit.html` 为 `<title>来访指引 — [BRAND]</title>`。
  - 在项目根目录按「素材」要求编写 `ASSETS.md`。
  - `dist/` 仅包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张照片，总大小控制在 10 MB 以内。

## 变量
- [BRAND] — 诊所名称（默认：「松溪动物诊所」）。虚构宠物诊所名，用于文字标志、页面标题、页脚、邮箱（`hello@` + 去连字符的 `brandSlug` + `.com`）与 `localStorage` 键名。不得使用真实诊所或连锁品牌。
- [CITY] — 所在城市（默认：「杭州·西溪」）。诊所所在地，用于首屏、微缩地图标注、交通指引与页脚。可使用真实城市，街道地址保持虚构。
- [PHONE] — 联系电话（默认：「(0571) 555-0143」）。主诊室电话（采用 555 虚构号段），用于顶栏、急诊提示带（门诊专线）、页脚与 `tel:` 链接。非营业时间急诊号码为 `content.ts` 中的另一组虚构号码。
- [FOUNDED] — 开业年份（默认：「2009」）。四位年份数字，驱动标志副行「始于 [FOUNDED] 年的陪伴」、诊所故事文案及其中一位兽医的从业年限。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/veterinary-clinic-website（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写所有标题、段落、标签与配图说明；布局、色彩、字体与动效保持如下规范不变。
将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 暖白 `#FDFBF7` — 两页共用的页面主背景色。
- 晨雾灰 `#F0EFE9` — 交替区块背景（诊疗服务、养宠贴士）与悬停底色。
- 纯白卡片 `#FFFFFF` — 卡片、表单面板、确认卡与营业时间卡底色。
- 松石青 `#2C6E63` — 主色：标题强调、主按钮、服务图标、当前营业圆点与焦点环。
- 深松石 `#1F5349` — 主色悬停态、页脚背景与急诊带文字。
- 浅青雾 `#E3EEEA` — 选中标签芯片、兽医头像底圆与服务图标衬底。
- 墨青黑 `#22302C` — 标题、正文与图标颜色。
- 岩灰 `#5E6B66` — 次要文字、图注、眉标与营业时间标签。
- 蜂蜜金 `#D9A441` — 温暖点缀色：重点高亮、星标瞬间、爪印、贴士图标与「新患宠」标签。
- 深蜜金 `#B8862F` — 蜂蜜金悬停态与表单聚焦对勾。
- 珊瑚警示红 `#C75146` — 仅用于急诊带：边框、电话数字与呼吸圆点——冷静克制，绝不闪烁。
- 细线米灰 `#E4E1D8` — 1px 细分隔线、卡片边框、输入框边框与地图等高线。

### 字体排版
- 展示标题：H1、H2、H3、服务与兽医名称、文字标志、表单标题：Comfortaa (OFL)，字重 500/700
- 正文与界面：正文、眉标、按钮、表单、图注、营业时间（时间使用等宽数字 tabular numerals）：Albert Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：以 8px 为基础单位。容器最大宽度 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字阶：H1 `clamp(42px, 6vw, 76px)` Comfortaa 700、行高 `1.05`；H2 `clamp(30px, 4vw, 48px)` Comfortaa 700；H3 22px Comfortaa 700；导语 Albert Sans 400 18px / 1.7、墨青黑 90%；正文 16px / 1.7（最大行宽 `64ch`）；眉标 Albert Sans 700 12px 大写、`0.16em` 字距、岩灰色，前方配一枚松石青小手绘爪印；图注 13px 岩灰。按钮高 52px、Albert Sans 700 15px：主按钮松石青底配纯白卡片字，次按钮 1px 松石青描边配松石青字，急诊按钮珊瑚警示红描边配珊瑚警示红字（绝不实心填红，保持镇定）。输入框高 50px、1px 细线米灰边框、纯白卡片底、聚焦转松石青边框。全局焦点环：2px 松石青外轮廓、偏移 3px。
- 圆角：卡片、按钮、输入框、标签芯片、照片与表单面板统一 16px；999px 仅用于胶囊标签、当前营业圆点、兽医首字母圆徽与爪印圆点。
- 动效：缓动曲线：`--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场显隐，`--ease-io` `cubic-bezier(0.65, 0, 0.35, 1)` 用于表单切换与折叠交互。舒缓从容，如同候诊室的节奏。
- 动效：入场显隐：`<Reveal>` 包裹的区块从 `opacity: 0`、`translateY(14px)` 起步，露出 15% 时以 700ms `--ease-out` 落位（Motion `whileInView`，`viewport: { once: true }`）；同级元素依次错开 80ms。
- 动效：首屏照片加载时在 2400ms 内由 `scale 1.05` 缓降至 `1.0`；首屏底缘三枚小 SVG 爪印以 200ms 间隔依次淡入（减弱动效下关闭）。
- 动效：急诊带圆点轻柔呼吸（`scale 1→1.2`，1800ms 循环，减弱动效下关闭）；急诊带本身静止不动——传达紧迫而不制造惊慌。
- 动效：服务卡片悬停轻抬 3px，图标底块填充浅青雾，图标描边每次悬停重新勾勒一遍。
- 动效：兽医卡片悬停将头像轻抬 2px，并以 240ms 交叉淡换将专长行切换为诊室寄语。
- 动效：表单：选择宠物品种芯片时 150ms 填充浅青雾；校验未通过时轻微晃动 4px 一次并显示行内提示；提交后表单以 280ms `--ease-io` 滑换至 `ConfirmationCard`，同步缩放弹出一枚手绘心形爪印章；点击「再登记一只」平滑反转回表单。
- 动效：营业时间：仅在营业时段内「当前营业」圆点脉动；今日所在行左侧带 2px 松石青竖线，跨零点时交叉淡入切换至次日。
- 动效：微缩地图：进入视口时道路线条以 900ms 绘制成型，随后诊所图钉带一次轻柔回弹落位，公园色块最后填满。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时以 280ms 展开 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` 下取消全部脉动、路径绘制、错峰延迟与缩放，保留颜色与边框悬停态。在 `index.css` 中编写 CSS `@media`，并在组件中使用 Motion 的 `useReducedMotion`。
- 图像与视觉风格：温暖真实的实拍风格摄影，六张均为本模板统一风格制作：柔和自然日光、暖白与木质搭配松石青点缀、动物神态放松；三位兽医肖像为 AI 生成的虚构人物工作照（保持统一温暖诊室光线），作为真实诊所替换自家医生照片的占位示范；其余照片仅呈现动物与诊室空间。每张照片均采用 `object-fit: cover` 与「素材」中指定的 `object-position`，圆角 16px、无阴影；位于暖白底上的照片配 1px 细线米灰描边。图注使用 Albert Sans 13px 岩灰。纯代码绘制元素包括：爪印、心形爪印章、微缩地图、标签芯片与 favicon；服务图标统一使用 `lucide-react`（描边粗细 `1.75`）。

## 页面与区块
### 首页 (`index.html`)
1. **内容文件与文案规范** — 以下文案按默认值编写（[BRAND] = 松溪动物诊所、[CITY] = 杭州·西溪、[PHONE] = (0571) 555-0143、[FOUNDED] = 2009）。将所有字符串与数字集中写入 `src/content.ts` 并由此渲染，两页共享同一份内容文件。若任一变量改变，同步改写首屏、服务、兽医、贴士、营业时间、急诊专线与表单文案，使之贴合新诊所且真实可信，同时保持结构与数量不变（6 项服务、3 位兽医、4 条贴士、5 条急诊步骤）。全部兽医、员工与故事均为虚构。基础信息：地址「[CITY]蕨溪路 47 号」；营业时间周一至周五 8:00–18:00、周六 9:00–14:00、周日休诊；非营业时间急诊专线「(0571) 555-0190」（虚构）；接诊猫咪、狗狗与小型异宠（兔子、豚鼠）；三位兽医：林安雅医生（猫咪与老年宠照护）、周博言医生（犬类与外科手术）、沈晴医生（小宠与口腔齿科）；新患宠初诊 40 分钟；前台常备零食「冻干牛肝，挑最好的那款」。兽医肖像为对应默认名单的 AI 生成虚构人物（不影射任何真实个人），alt 注明为虚构兽医工作照。
   布局：不适用
   动效：不适用
2. **顶栏（全站共用）** — 左侧为文字标志：松石青手绘爪印 + `[BRAND]`（Comfortaa 700 18px），下方小行「始于 [FOUNDED] 年的陪伴 · [CITY]」（Albert Sans 600 10px 大写、`0.18em` 字距），点击跳转 `./index.html`。右侧导航（Albert Sans 600 14px）：「诊疗服务」→ `./index.html#services`、「认识兽医」→ `./index.html#vets`、「来访指引」→ `./visit.html`，以及一枚小巧松石青按钮「新患宠登记」→ `./visit.html#register`。820px 以下显示汉堡图标，点击滑出全屏晨雾灰菜单（Comfortaa 26px 大字链接，登记按钮固定于底部）。
   布局：顶部吸顶（sticky），高 76px，暖白 92% 透明毛玻璃配细线米灰底边框。移动端菜单从右侧滑入。
3. **首屏** — 左右两栏。左侧：带爪印的眉标「[CITY]小动物诊所」；H1「它们是家人。」/「*我们就按家人的方式照料。*」；导语（`max-width: 520px`）：「猫咪、狗狗，还有各种毛茸茸的小家伙——温柔问诊、清晰沟通，临走再塞一颗它们不必讨好也值得拥有的小零食。自 [FOUNDED] 年起独立经营，扎根邻里。」；按钮：主按钮「预约首次到诊」→ `./visit.html#register`，次按钮「致电 [PHONE]」（`tel:`）。信任行：三项配手绘勾选——「40 分钟从容初诊」、「无恐惧安抚，先给零食」、「生病当日即可加号」。右侧：`hero-clinic.webp`（4:3，趴在前台柜台打盹的诊所橘猫），图注「奶油糖，迎宾主管」。
   布局：暖白背景，顶部内边距 112px。左侧占 6 栏，右侧占 5 栏并右移 1 栏。信任行顶部带细分隔线，三项横向排布、间距 16px。
4. **急诊提示带** — 位于首屏与诊疗服务之间的通栏提示带：纯白卡片底配 2px 珊瑚警示红左边框、一枚轻柔呼吸的珊瑚警示红圆点、标题「遇上急诊：别等，也别先搜偏方」（Comfortaa 700 20px），及两行说明：「营业时间：致电 [PHONE]——我们每天都为急诊预留号源。」/「非营业时间：致电 (0571) 555-0190——值班接听台将立即呼叫当值兽医。」右侧为小链接「什么情况算急诊 →」→ `./visit.html#emergency`。字体沉稳克制，不使用红色背景填充，不做刺眼闪烁。
   布局：与容器等宽的提示带，上下内边距 20px，纯白卡片底、1px 细线米灰边框配 2px 珊瑚警示红左竖线；768px 以下右侧链接折行至下方。
5. **诊疗服务** — 区块 `id='services'`。眉标「诊疗项目」，H2「六件事，慢慢做好。」六张卡片（图标、Comfortaa 700 18px 标题、两行说明）：1) `Stethoscope`「年度健康体检」——「每年一次从鼻尖到尾巴尖的细致检查，老年宠更从容；带走的是清晰照护方案，而不是一沓宣传单。」2) `Scissors`「口腔与齿科」——「洗牙、拔牙以及关于口气的坦诚沟通，对毛孩子和主人都同样温和。」3) `Syringe`「外科与术后苏醒」——「常规到复杂手术，备好暖烘烘的软毯，醒来第一时间致电报平安。」4) `Microscope`「院内即时检验」——「血检与 X 光院内完成——当场拿到结果，不必焦灼等到下周。」5) `HeartHandshake`「老年宠舒缓照护」——「以舒适为先的银发守护方案：关节、肾脏，还有每一个平常周二的生活质量。」6) `Plane`「出行检疫证明」——「旅行健康证明一次理顺，省去临行前的手续慌乱。」
   布局：晨雾灰背景。3×2 网格、间距 20px；卡片为纯白卡片底、1px 细线米灰边框、内边距 20px；22px 松石青图标嵌于 44px 浅青雾圆角方底中。860px 以下 2 列，640px 以下 1 列。
6. **认识兽医** — 区块 `id='vets'`。眉标「我们的兽医」，H2「三位你家毛孩子真的会喜欢的医生。」三张卡片配 AI 生成的 4:3 工作肖像（置身松石青调诊室的虚构兽医）：1) `vet-ana.webp`，alt「林安雅医生正在检查一只狸花猫（虚构兽医）」——林安雅医生——「猫咪 · 老年宠照护」——「十二年用零食和耐心收服高冷猫咪的经验，最擅长慢慢眨眼示好。」——语录「*「体检从打开航空箱那一刻就开始了，而不是上了诊疗台。」*」——「周一至周四」。2) `vet-owen.webp`，alt「周博言医生与一只金毛犬在一起（虚构兽医）」——周博言医生——「犬类 · 外科手术」——「曾任大动物兽医，至今通晓各种大型犬肢体语言。手法轻柔，讲的狗狗冷笑话很糟糕。」——「*「摇尾巴本身就是重要体征。」*」——「周二至周五」。3) `vet-priya.webp`，alt「沈晴医生正在为一只垂耳兔称重（虚构兽医）」——沈晴医生——「小宠 · 口腔齿科」——「专治兔子、豚鼠，以及所有需要外交手腕来打理牙齿的小家伙。」——「*「再小的患者，配最小号的器械，给同样完整的尊重。」*」——「周三至周六」。
   布局：暖白背景。三列网格、间距 24px；纯白卡片内边距 24px：顶部 4:3 工作肖像（圆角 16px）、姓名 Comfortaa 700 20px、专长 Albert Sans 700 12px 大写深蜜金、简介 14.5px 岩灰、语录 Comfortaa 500 斜体 15px 墨青黑，底部为出诊日小字。
7. **养宠贴士与行动呼吁** — 眉标「四个日常习惯」，H2「看似平淡，却能多陪好几年的事。」四张贴士卡片（蜂蜜金图标、标题、两行正文）：1) `Scale`「体重就是半条命」——「大多数宠物保持偏瘦体态更长寿；来诊时十秒就能教你摸肋骨判断体况。」2) `Smile`「趁早看牙，少受罪」——「牙疼最爱躲着不表现；一旦咀嚼变慢或口气变化，就是该预约的信号。」3) `Puzzle`「玩累的毛孩子最安稳」——「十分钟专心嗅闻胜过一小时狂奔——小脑袋同样需要出门散步。」4) `Car`「平时就把航空箱当家具」——「敞开放在客厅、在里面喂饭，到了看病那天它就不再是陷阱。」下方衔接深松石通栏行动带：「首次到诊留足四十分钟，结尾还有小零食。」+ 深色底主按钮「为毛孩子登记」→ `./visit.html#register` + 辅助说明「或致电 [PHONE]——真人接听，不是语音转接。」
   布局：晨雾灰区块内 2×2 贴士网格（间距 16px，纯白卡片砖）；下方通栏行动带分两栏，上下内边距 72px。
8. **页脚（全站共用）** — 深松石背景，纯白卡片色调文字。四栏布局：1) 爪印文字标志 + `[BRAND]`，下方「始于 [FOUNDED] 年的陪伴 · [CITY]」。2)「找到我们」：「[CITY]蕨溪路 47 号」、`[PHONE]`（`tel:`）、`hello@` + `emailDomain`。3)「营业时间」：周一至周五 8:00–18:00、周六 9:00–14:00、周日休诊——「周日休诊；急诊可呼叫值班兽医。」4)「站内导航」：诊疗服务、认识兽医、来访指引、新患宠登记。底部一行：「© [BRAND]。每一位毛孩子，每一份小零食。」以及可选的 [CREDIT] 链接。
   布局：上下内边距 72px，4 栏排布，底部一行位于 15% 透明纯白细线下方 40px 处。768px 以下改为两栏，小屏纵向堆叠。

### 来访指引 (`visit.html`)
1. **页面头图区** — 实底顶栏。带爪印的眉标「来访指引」，H1「我们在哪儿，何时在诊。」，导语：「营业时间、交通位置、凌晨两点的急诊步骤，以及新患宠登记——首次到访所需的一切都在这一页。」
   布局：暖白背景，上内边距 136px、下内边距 48px，底部细分隔线。H1 最大宽度 720px。
2. **营业时间与诊所位置** — 左侧：`HoursCard`（纯白卡片、1px 细线米灰边框）——顶部为 `OpenNowPill`（「当前营业 · 今日 18:00 闭诊」/「当前休诊 · 周一 8:00 开诊」），下方列出周一至周五 8:00–18:00 / 周六 9:00–14:00 / 周日休诊，今日行加粗并配松石青左竖线；底注「突发不适的毛孩子支持当日看诊——尽量在午间前致电。」右侧：`MiniMap` SVG——用细线米灰曲线绘出蕨溪路，松石青图钉标出诊所位置，浅青雾色块标出「蕨溪绿地」，配小方格停车标识「P」与指北针；图注「蕨溪路 47 号 · 楼后提供免费停车位 · 进门就能看见前台零食罐。」
   布局：两栏 5 栏与 6 栏（右移 1 栏），间距 24px；地图 SVG `viewBox='0 0 640 480'`、宽度 100%。900px 以下纵向堆叠。
3. **急诊详情指南** — 区块 `id='emergency'`。眉标「凌晨两点，请读这里」，H2「等不到天亮时，照这五步来。」五条纯白卡片行：1) `PhoneCall`「先打非营业时间急诊线」——「(0571) 555-0190——值班接听台会立即呼叫当值兽医，通常十分钟内回电。」2) `MessageCircle`「描述现象，不必自己下诊断」——「发生了什么、什么时候开始的、此刻和往常有何不同；兽医会顺着问出关键问题。」3) `Thermometer`「顺手带上这几样」——「正在服用的药瓶、粮袋，以及一条熟悉的旧毯子——熟悉的气味最安神。」4) `Car`「稳稳开，别抢那几分钟」——「路上出事反而帮不上忙；省下的十分钟，不如留给自己深呼吸。」5) `Heart`「拿不准的时候，就打电话」——「宁可在凌晨两点虚惊一场，也别拖到早上八点才来。我们是认真的。」底部补注：「怀疑误食有毒物：留好包装袋并立即来电，兽医会据此迅速分级处理。」
   布局：晨雾灰背景。容器最大宽度 760px，纯白卡片行之间细线分隔，序号圆圈采用珊瑚警示红描边（不实心填充），内边距 20px。
4. **新患宠登记表** — 区块 `id='register'`。眉标「新患宠登记」，H2「两分钟，替毛孩子建个档。」纯白卡片面板内含：宠物名字输入框（占位符「毛孩子的名字」）；`SpeciesPicker` 标签芯片——猫咪 / 狗狗 / 兔子 / 豚鼠 / 其他（选中「其他」时展开自由填写框）；年龄输入框（占位符「年龄（几岁，或填『大约 4 岁』）」）；就诊原因下拉框（首次体检 / 疫苗接种 / 小毛病检查 / 较紧急不适 / 寻求第二诊疗意见）；主人姓名与手机号输入框；主按钮「保存登记信息」及说明「仅保存在当前浏览器——正式诊所网站会将其发往前台。本演示不收费也不上传任何数据。」提交后切换为 `ConfirmationCard`：缩放浮现手绘心形爪印章、标题「登记完成！」（Comfortaa 26px）、「很期待见到 [PETNAME]。」及摘要行（物种 · 年龄 · 来诊原因 · 主人），附温馨提示「到诊携带：带上毛孩子就好（若有旧病历或疫苗本可一并带来）。」及重置表单的「再登记一只」按钮。数据持久化至 `localStorage`。
   布局：暖白背景；面板最大宽度 640px、内边距 28px、1px 细线米灰边框、16px 圆角；物种芯片 999px 圆角；状态切换 280ms `--ease-io`。480px 以下内边距 20px。
5. **诊室掠影与尾声** — 表单下方三图横带：`cat-window.webp`「奶油糖在窗台巡视候诊室」、`dog-wait.webp`「麦芽，发零食前兴奋摇尾的瞬间」、`vet-owen.webp`「周博言医生和他的老熟客（示例照）」。图注 13px 岩灰。下方居中一行结语：「期待很快见到你和你的小家伙——水壶烧着，零食也摆好了。」
   布局：三等分栏、间距 16px、4:3 比例、16px 圆角；置于晨雾灰底色上、上下内边距 56px，结语距图片下方 40px。

## 素材
- 图像：为本设计专属制作的模板摄影照片（可随模板自由再分发）。构建前使用 `curl -L -o` 全部下载至 `public/images/`：https://media.vibefather.ai/assets/746cdbde-ca6e-4906-a7e2-24faa972b082/hero-clinic.webp → `public/images/hero-clinic.webp`（首页首屏；`object-position: 50% 55%`；alt「一只橘猫在温暖的木质接待台柜面上熟睡」）；https://media.vibefather.ai/assets/746cdbde-ca6e-4906-a7e2-24faa972b082/cat-window.webp → `public/images/cat-window.webp`（来访页图带；alt「一只狸花猫从窗台架上观察候诊室」）；https://media.vibefather.ai/assets/746cdbde-ca6e-4906-a7e2-24faa972b082/dog-wait.webp → `public/images/dog-wait.webp`（来访页图带；alt「一只金毛犬满怀期待地坐在候诊长椅上」）；https://media.vibefather.ai/assets/746cdbde-ca6e-4906-a7e2-24faa972b082/vet-ana.webp → `public/images/vet-ana.webp`（林安雅医生卡片；alt「林安雅医生正在检查一只狸花猫，虚构兽医」）；https://media.vibefather.ai/assets/746cdbde-ca6e-4906-a7e2-24faa972b082/vet-owen.webp → `public/images/vet-owen.webp`（周博言医生卡片与来访页图带；alt「周博言医生与一只金毛犬在一起，虚构兽医」）；https://media.vibefather.ai/assets/746cdbde-ca6e-4906-a7e2-24faa972b082/vet-priya.webp → `public/images/vet-priya.webp`（沈晴医生卡片；alt「沈晴医生正在为一只垂耳兔称重，虚构兽医」）。共计六张图片。
- 图像：在项目根目录编写 `ASSETS.md`，用表格记录路径、源 URL、作者、许可证——六张照片各占一行（来源写 `media.vibefather.ai, made for this template`，作者写 `VibeFather`，许可证写 `Distributed with the template`），并列出 `@fontsource/comfortaa`、`@fontsource-variable/albert-sans` (OFL-1.1) 与 `lucide-react` (ISC)。绝不用图库照片替换，也不得新增含真人面孔或人手的照片（非兽医示例照仅呈现动物与空诊室）。
- 图标：仅使用 `lucide-react`：`Stethoscope`、`Scissors`、`Syringe`、`Microscope`、`HeartHandshake`、`Plane`、`PhoneCall`、`MessageCircle`、`Thermometer`、`Car`、`Heart`、`Scale`、`Smile`、`Puzzle`、`Menu`、`X`、`Check`、`ArrowRight`、`MapPin`、`Clock`。描边粗细 `1.75`、尺寸 `16–24px`、颜色继承自 `currentColor`。爪印、心形爪印章与 favicon 为手绘 SVG。`public/favicon.svg`：`viewBox='0 0 32 32'`，一个 `32×32`、`rx='9'`、填充 `#2C6E63` 的圆角矩形，内嵌暖白爪印（一个大肉垫圆加三颗小脚趾圆）。不额外设计图形 Logo，诊所名称始终以排版字体呈现。
- 字体：安装 `@fontsource/comfortaa` 与 `@fontsource-variable/albert-sans`，按初始化配置在 `src/fonts.ts` 中导入，由 Vite 将 woff2 文件打包进 `dist/`。
- 图像：代码绘制元素：爪印与眉标徽记、心形爪印章、微缩地图（道路、图钉、绿地）、标签芯片、当前营业圆点与 favicon。除上述六张照片外不使用其他位图、插画或地图瓦片。

## 禁忌事项
- 无后端、无表单提交、无任何 API 请求：新患宠登记仅保存在本地浏览器（`localStorage`）并在界面如实告知；`tel:` 链接由 [PHONE] 派生。
- 所有站内链接均指向明确文件名（`./index.html`、`./index.html#services`、`./visit.html`、`./visit.html#register`、`./visit.html#emergency`），绝不指向裸目录。
- 全部资源自托管：字体经由 Fontsource、图标经由 npm 包或内联 SVG、图片下载至 `public/images/`。禁止任何 CDN `<script>` 或 `<link>` 标签、禁止 Google Fonts、禁止统计埋点。
- 生产构建须经单条 `npm run build` 命令输出压缩产物至 `dist/`，关闭 source map、不将 `src/` 复制进 `dist/`，总大小不超过 10 MB。
- 禁止出现真实诊所、真实兽医、连锁品牌或真实人物的宠物；除三位虚构兽医示例肖像外，照片不得出现真人面孔或人手，仅保留动物与诊室环境；养宠贴士保持常青科普，不给具体医疗处方或用药剂量。
- 除「始于 [FOUNDED] 年」外，全站不出现任何日期或年份，也不展示当日日历日期。
- 除页脚可选署名链接外，站点内绝不提及 VibeFather 或任何其他真实品牌；全部文案均为原创自然的简体中文。
- 全局严格遵守 `prefers-reduced-motion`：关闭脉动、路径绘制、错峰延迟与缩放，保留色彩与边框悬停态；急诊带绝不闪烁。
- 站点须在 1440×900 桌面端与 390×844 移动端下零控制台报错运行；表单、标签芯片与折叠控件支持纯键盘操作，且每个可交互元素具备清晰可见的焦点环。
- 文案保持具体实在：拒绝占位乱码（lorem），不出现未经解释的医学术语；所有营业时间、服务项目与贴士均集中存放在 `src/content.ts`。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/veterinary-clinic-website · CC BY-NC 4.0（非商业用途；商业用途需获得 VibeFather Pro 授权）· 申请下架：https://vibefather.ai/takedown
