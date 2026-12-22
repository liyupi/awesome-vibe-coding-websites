> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 太阳能安装商网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
为 [COMPANY] 构建一个单页网站，这是一家面向 [CITY] 周边 [SEGMENT] 提供住宅光伏安装的服务商，示例电价为 $[RATE]/kWh。网站以坦诚赢得转化：包含实时省电计算器（电费滑块、屋顶规格选择 → 装机容量、年省电费与回本年限）、五步安装流程、三种付款方案、六套屋顶实景案例库、带前端本地确认态的免费上门评估表、信任背书条以及直面疑虑的常见问答。全站为单页 `index.html`，通过锚点串联各区块（`#calculator`、`#how`、`#financing`、`#projects`、`#assessment`、`#faq`）。全部逻辑均在浏览器本地运行，不向外部提交任何数据。

- 目标受众：每月电费超过 $150、琢磨装太阳能已有两年却对行业夸张广告心存戒心的屋主。他们希望算账过程透明、假设前提写清，并有人坦白承认冬天确实发电少。
- 目标：促使访客预约免费上门评估。十秒内让访客看到计算器与光伏屋顶，一分钟内拖动滑块算出自己的（标注为示例的）回本周期。
- 语气风格：坦率明朗，就像施工队里最靠谱的估价师：真实数字、写明前提、零推销施压，偶尔还能拿阴天开个小玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev, import from 'motion/react') (MIT), lucide-react (MIT), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource-variable/manrope (OFL-1.1), @fontsource-variable/public-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅有一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：配置 `base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 集成 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线命名添加「设计规范」里的全部色彩（`sunwhite`、`skymist`、`card`、`navy`、`navy-deep`、`navy-mist`、`slate`、`amber-sun`、`amber-deep`、`rule`、`good`），配置 `fontFamily.display: ['Manrope Variable', 'system-ui', 'sans-serif']`、`fontFamily.sans: ['Public Sans Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `14px`，添加 `maxWidth: { container: '1200px' }`。
  - 在 `src/fonts.ts` 中引入 `'@fontsource-variable/manrope'` 和 `'@fontsource-variable/public-sans'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型的全部文案、步骤、方案、案例、FAQ 回答、电价和假设前提）、`src/lib/brand.ts`（`companySlug` 为 [COMPANY] 小写并将连续非字母数字字符替换为 `'-'`，`emailDomain` 为去掉连字符的 `companySlug + '.com'`）、`src/lib/storage.ts`（包裹 `try/catch` 的安全 `localStorage` 读写，键名前缀为 `companySlug + ':'`）、`src/lib/solar.ts`（纯函数计算：`monthlyKwh = bill/rate`；`systemKw = clamp(monthlyKwh×12/1450 × roofFactor, 3, 12)`；`cost = systemKw×2900` 补贴前；`yearlySavings = min(monthlyKwh×12×rate, production×rate)×0.92`；`paybackYears = netCost/yearlySavings`；所有数值合理取整，同时导出计算假设用于前端展示）。
  - 状态管理：`src/store/assessment.ts` 为轻量外部状态库（`useSyncExternalStore`），保存 `{ bill: number（来自计算器）, roof: string, address, name, email, sent }` 并持久化到 `localStorage` 键 `companySlug + ':assessment'`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`；`Hero.tsx`、`Calculator.tsx`（`BillSlider.tsx`、`RoofSelect.tsx`、`SavingsPanel.tsx`）、`HowItWorks.tsx`（`StepCard.tsx`）、`Financing.tsx`（`OptionCard.tsx`）、`Projects.tsx`（`ProjectCard.tsx`）、`TrustStrip.tsx`、`AssessmentForm.tsx`（`Confirmed.tsx`）、`Faq.tsx`。`src/pages/Home.tsx` 负责组合全部区块。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将全部图片下载至 `public/images/`。构建过程本身不得发起任何网络拉取。
  - 按「素材」要求创建 `public/favicon.svg`。`index.html` 配置 `lang='en'`、`<meta name='theme-color' content='#FDFBF6'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[COMPANY] — [CITY]屋顶光伏安装</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 及六张图片，总大小控制在 10 MB 以内。

## 变量
- [COMPANY] — 公司名称（默认值："晴筑太阳能"）。虚构安装商名称。用于文字标志、页面标题、页脚、邮箱（`hello@` + 去掉连字符的 `companySlug` + `.com`）及 `localStorage` 键名。切勿使用真实安装商名称。
- [CITY] — 城市（默认值："丹佛，科罗拉多州"）。施工团队服务区域。用于首屏、案例街区与页脚。可使用真实城市，街道须为虚构。
- [RATE] — 示例电价（默认值："0.14"）。计算器采用的示例 $/kWh 电价（如 `'0.14'` 的字符串）。作为明示假设展示，并驱动 `src/lib/solar.ts` 中的 `monthlyKwh` 与省电计算。请保持在 0.10–0.30 之间。
- [SEGMENT] — 服务对象（默认值："屋主"）。公司服务人群（如「屋主」、「小微企业与仓库业主」），决定首屏标语、案例说明和 FAQ 口吻。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/solar-installer-website 的小号 "Template by VibeFather" 链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述；布局、色彩、字体和动效保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需修改组件即可替换内容。

## 设计规范
### 色彩
- 暖日白 `#FDFBF6` — 全站页面背景底色。
- 天雾蓝 `#EEF4F8` — 交替区块底色（流程、案例）、悬停填充、标签底色。
- 卡片白 `#FFFFFF` — 计算器面板、金融方案卡片、评估表单与确认态。
- 深海军蓝 `#1B3A5C` — 主色：标题文字、主按钮、选中标签、焦点环。
- 暗海蓝 `#12293F` — 悬停态、页脚背景、首屏深色叠层字色。
- 海雾浅蓝 `#E3EDF5` — 选中屋顶选项、步骤序号底圆、标签芯片。
- 石板灰 `#5A6B78` — 次要文字、图注、眉标、计算假设说明。
- 琥珀日光 `#F0A419` — 唯一强调色：年省金额数字、太阳图形、滑块已选进度、焦点可见细节、案例发电量数字。
- 深琥珀 `#D08A0A` — 琥珀色悬停与按压态。
- 细线灰 `#DEE5EA` — 1px 细线、卡片边框、输入框边框与分隔线。
- 校验绿 `#2E8B62` — 信任背书对勾、确认态对勾与「并网通电」点缀。

### 字体排版
- 展示字体（H1、H2、H3、步骤标题、省电金额、文字标志）：Manrope (OFL)，字重 700/800
- 正文与界面（正文、眉标、按钮、表单项、图注；所有算术数字启用等宽数字 `tabular-nums`）：Public Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 `clamp(42px, 6.4vw, 80px)` Manrope 800、行高 1.03；H2 `clamp(28px, 3.8vw, 46px)` Manrope 800；H3 20px Manrope 700；年省金额 Manrope 800 44px 琥珀色等宽数字；导语 Public Sans 400 17.5px / 1.65 深海军蓝 90%；正文 15.5px / 1.7（最大行宽 64ch）；眉标 Public Sans 700 12px 大写、字距 0.16em 石板灰；说明文字 13px 石板灰。按钮：高 50px，Public Sans 700 14px；主按钮深海军蓝底配卡片白字，次按钮 1px 深海军蓝边框配深海军蓝字。输入框：高 50px，1px 细线灰边框、卡片白底，聚焦为深海军蓝边框。全站焦点环：2px 深海军蓝外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签、计算器与照片均使用 14px 圆角。仅胶囊徽章、小标签与太阳图形使用 999px。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场显现与数字变化；`--ease-io cubic-bezier(0.65, 0, 0.35, 1)` 用于表单状态切换。整体明快笃定。
- 动效：显现：包裹在 `<Reveal>` 中的区块初始为 `opacity: 0`、`translateY(12px)`，进入视口 15% 时以 650ms `--ease-out` 落位（Motion `whileInView`，`viewport once`）。同级元素错峰 70ms。
- 动效：首屏：屋顶照片在 2400ms 内从 1.04 缩放到 1.0；标题旁一枚太阳小图形升起并一次性绘出光芒（开启减弱动效时关闭）。
- 动效：计算器：电费滑块的琥珀色进度条紧随滑块手柄；每项结果在 500ms `--ease-io` 内平滑跳数（等宽数字保持宽度稳定）；回本年限随短下划线绘制轻跳一下；切换屋顶选项时装机容量行交叉淡入。
- 动效：安装流程：随滚动步骤连接线从左到右绘出（`scaleX`）；步骤编号依次弹出一次。
- 动效：付款方案卡片：悬停上移 3px；「最适合」说明行交叉淡入并高亮示例。
- 动效：案例库：悬停时照片微放大 1.02 且发电量数字转为琥珀色轻跳；卡片错峰显现。
- 动效：评估表单：校验未通过时抖动 4px 并显示行内提示；提交后 300ms `--ease-io` 切换至确认态——手绘太阳+屋顶印章缩放显现，并展示「我们将在两天内致电」及从计算器同步过来的月均电费。
- 动效：链接：`.link-draw` 在悬停及 `focus-visible` 时用 280ms 延展出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce`——关闭所有缩放、绘制、跳数与弹出动效（数值立即到位），保留颜色与边框悬停态。在 `index.css` 中使用 CSS `@media` 并在组件中配合 Motion 的 `useReducedMotion`。
- 图像风格：风格统一的阳光实景摄影，六张均为本模板定制：辽阔蓝天、深色光伏板屋顶、温暖日光——涵盖街景住宅、光伏阵列细节、逆变器与整洁布线；绝不含人物（无人脸、无手部）。无可读文字或标牌；光伏板保持通用外观（无厂商标记）。所有照片均采用 `object-fit: cover` 配合「素材」中指定的 `object-position`，14px 圆角，无阴影；置于暖日白底上的照片加 1px 细线灰描边。图注使用 Public Sans 13px 石板灰。代码绘制图形：太阳图形、滑块、步骤连接线、印章、标签与 favicon。图标仅用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 太阳能光伏（`index.html`）
1. **内容文件与文案规范** — 以下文案均按默认值编写（[COMPANY] = 晴筑太阳能，[CITY] = 丹佛，科罗拉多州，[RATE] = 0.14，[SEGMENT] = 屋主）。将所有字符串、数字与列表放入 `src/content.ts` 并由组件渲染。若任意变量值有变，请重写首屏、计算器文案与假设、步骤、方案、案例库及 FAQ，使其契合新安装商且真实可信，同时保持结构与数量一致（5 个步骤、3 种付款方式、6 个案例、6 条 FAQ）。所有数值均为带明示前提的示例计算（电价 $[RATE]/kWh、年均发电 1,450 kWh/kW-year、补贴前单瓦成本 $2.90/W，假设清单列于计算器下方），不得将任何真实补贴当作既定事实引用。六套案例（名称 · 装机容量 · 首年发电量 · 一句话评注）：「枫叶街屋顶」8.2 kW 11.9 MWh「正南朝向，半条街邻居都羡慕」；「蕨谷平房」5.6 kW 8.1 MWh「复杂坡顶，耐心排布」；「东区双拼住宅」11.4 kW 16.3 MWh「两块电表，一位省心房东」；「雪松苑换瓦翻新」7.8 kW 11.2 MWh「先换瓦再装板，一周搞定」；「湖畔现代宅」10.2 kW 14.6 MWh「平屋顶配倾角支架阵列」；「柳树车库起步方案」4.4 kW 6.2 MWh「先小规模试水，后续再扩容」。
   布局：无
   动效：无
2. **页头** — 左侧：文字标志——太阳图形 + 「[COMPANY]」（Manrope 800 18px），下方小字「住宅光伏 · [CITY]」（10px 大写石板灰）——链接至 `./index.html`。右侧导航（Public Sans 600 14px）：「省电测算」→ `#calculator`、「安装流程」→ `#how`、「付款方案」→ `#financing`、「实景案例」→ `#projects`，以及深海军蓝按钮「免费评估」→ `#assessment`。820px 以下仅保留标志与评估按钮。
   布局：顶部吸顶，高 72px，暖日白 95% 模糊背景，底部细线灰边框。
3. **首屏与计算器** — 左右两列。左侧：眉标「专属于 [CITY] 屋顶的太阳能」；主标题 H1「你的屋顶其实」/「*早就在替人交租。*」；导语（最大宽度 520px）：「租金交给了别人。[COMPANY] 让它反过来给你发钱——光伏板、报批手续和电网并网，全由两支电话随叫随到的自有施工队搞定。」；三条带校验绿对勾的亮点：「25 年光伏板质保」；「代办市政许可与电网并网」；「书面发电量保障」。右侧：卡片白面板上的计算器——电费滑块 `BillSlider`（$120→$400/月，默认 $220）、屋顶选择 `RoofSelect`（小型「可装约 6 kW」/ 中型「可装约 9 kW」/ 大型「可装约 12 kW+」），以及省电面板 `SavingsPanel`：「推荐装机」`8.1 kW`、「年省电费」`$1,860`（琥珀色 800 44px）、「预计回本」`≈ 11 年`，配小字注脚：「示例测算——假设电价 $[RATE]/kWh、1,450 kWh/kW-yr，已扣除示例联邦税收抵免。上门评估将给出实测数据。」面板下方配主按钮「预约免费上门评估」→ `#assessment`。
   布局：暖日白背景，顶部内边距 104px；左占 5 列、右占 6 列并右偏 1 列。滑块行高 52px；结果指标间以细线纵向分隔。
4. **安装流程** — 区块 `id='how'`。眉标「从一通电话到合闸发电」，H2「五个步骤，全程零黑箱。」步骤卡片 `StepCard`：1）ClipboardList「免费评估」——「45 分钟勘察屋顶与电费账单，拿到真实报价，而不是宣传册。」2）PencilRuler「方案设计」——「组件排布图、发电量预估、一页看得懂的明细数字。」3）FileCheck「报批与手续」——「市政许可与电网并网由我们跑腿，你只需签两次字、顺便浇浇草坪。」4）Wrench「上门安装」——「通常一天完工；两支施工队配合，绝不乱踩屋顶，天沟里的铁钉还会用磁铁吸干净。」5）Zap「并网通电」——「拿到并网许可、装好手机 App，顺便收获第一个晴朗周六的得意心情。」一条连续连接线穿过步骤序号圆圈背后，不要在卡片顶部露出断头短线；卡片边框减淡或取消；760px 以下单列堆叠并配纵向连接线。
   布局：天雾蓝背景。五张卡片单排展开配动态绘制连接线（1024px 以下改为 2×3 堆叠）；序号置于 44px 海雾浅蓝圆形底中。
5. **付款方案** — 区块 `id='financing'`。眉标「三种付款方式」，H2「把账算清楚。」方案卡片 `OptionCard`：「太阳能贷款」——「$0 首付」——「20 年固定利率；从第一个月起，月供通常低于原来的电费账单。」——「最适合：打算住满 10 年以上、希望享受税收抵免的家庭」；「租赁 / 购电协议（PPA）」——「$0 首付」——「光伏板归我们所有，您按更低电价买电；省心简单，报税季无抵免手续。」——「最适合：追求极致省心的人」；「全款购买」——「回本最快」——「一次付清，回本周期最短，全生命周期省钱最多；让屋顶为你赚钱，而不是替银行打工。」——「最适合：有耐心又有充裕预算的屋主」。下方注脚：「所有数据均为示例；正式方案书将把三种方式并列对比。」
   布局：暖日白背景。三列布局间距 24px；卡片白底配细线灰边框；醒目主指标采用 Manrope 800 28px；「最适合」行采用深海军蓝 600 13px。
6. **实景案例与信任背书** — 区块 `id='projects'`。眉标「近期完工屋顶」，H2「过去五十套里挑出六套。」案例卡片 `ProjectCard`（照片、项目名、「8.2 kW · 首年发电 11.9 MWh（示例）」、一句话点评）→ 展示上述六套案例，依次轮配六张实景照片。下方为信任背书条 `TrustStrip`，三条带校验绿对勾的声明：「NABCEP 标准认证技师（示例徽章，真实标准）」；「25 年设备质保与 10 年工艺质保」；「全程代办电网并网手续，包括听漫长的客服等待音乐」。
   布局：天雾蓝背景。3×2 图库网格间距 20px（900px 以下 2 列）；信任背书条为暖日白底细线框三栏横条。
7. **免费评估表单** — 区块 `id='assessment'`。眉标「免费上门评估」，H2「四十五分钟，心里彻底有底。」卡片白面板：从计算器同步预填的月均电费（`$220/月` 紧凑可调滑块镜像）；同步的屋顶大小选择；地址输入框（占位符「街道名或附近路口即可」）；屋顶房龄下拉框（「10 年以内」/「10–20 年」/「看天意吧」）；姓名 + 邮箱；主按钮「申请免费评估」，附小字「仅保存在当前浏览器中——正式网站会将信息发送给施工队，此处不会外发任何数据。」确认态：手绘太阳+屋顶印章、「已收到评估申请。」、「我们将在两天内致电敲定时间——上午档期跟太阳一样抢手。」、回显电费与屋顶选择，以及「修改我的申请」按钮返回预填表单。状态持久化于 `localStorage`。
   布局：暖日白背景；面板最大宽度 640px、内边距 28px、细线灰边框；电费滑块镜像采用紧凑样式。
8. **常见问答与页脚** — 区块 `id='faq'`。眉标「说点大实话」，六组手风琴问答：1）「冬天怎么办？」——「发电量确实会变少，但我们的电费测算早就把这点算进去了；方案按全年日照估算，而不是只挑七月。」2）「下冰雹扛得住吗？」——「光伏板通过了时速 50 英里、1 英寸冰雹冲击测试；你的爱车比它们紧张多了。其余交给质保兜底。」3）「以后搬家卖房怎么办？」——「贷款可过户或在成交时结清，租赁协议也可转签给新房主；今年我们已经陪三位卖家顺利办完。」4）「回本真的大约 11 年吗？」——「这是基于 $220 月电费的示例测算。电费越高回本越快；树木遮阴、屋顶倾角和当地电价都会影响结果——这正是上门评估要实测的内容。」5）「装板前必须先换新屋顶吗？」——「如果屋顶剩余寿命不到 10 年，建议先换——我们会如实告知，也可以帮您统筹换瓦工程（可参考雪松苑项目）。」6）「需要配储能电池吗？」——「可选配、单独报价；对 [CITY] 大多数家庭来说，先装光伏板、等电池降价再加装更划算。」页脚：暗海蓝背景；三列：1）太阳文字标志 +「[COMPANY]」，下方「住宅光伏 · [CITY] · 两支施工队，同一套标准」；2）「联系我们」：「[CITY]灯塔巷 118 号」、`hello@` + `emailDomain`、「(303) 555-0178」；3）「站内导航」：省电测算、安装流程、付款方案、实景案例、FAQ 锚点。底栏文字：「© [COMPANY]。示例测算，真实阳光。」
   布局：FAQ 置于暖日白背景，条目间细线灰分隔，问题 Manrope 700 16.5px，回答 15.5px / 1.7 最大行宽 66ch，右侧配 Plus 图标；容器宽度 760px。页脚上下内边距 64px，三列布局，底栏位于卡片白 15% 透明分割线下方 32px。

## 素材
- 图片：本设计专属模板摄影（可随模板自由再分发）。请使用 `curl -L -o` 逐一下载到 `public/images/`：https://media.vibefather.ai/assets/9d785d3b-cafc-47b4-9ce7-0cf30d2f85c8/hero-roof.webp → `public/images/hero-roof.webp`（首屏；`object-position: 50% 50%`；alt「辽阔蓝天下装有深色太阳能板的住宅屋顶」）；https://media.vibefather.ai/assets/9d785d3b-cafc-47b4-9ce7-0cf30d2f85c8/roof-modern.webp → `public/images/roof-modern.webp`（案例库；alt「带倾角光伏板阵列的现代平屋顶住宅」）；https://media.vibefather.ai/assets/9d785d3b-cafc-47b4-9ce7-0cf30d2f85c8/roof-bungalow.webp → `public/images/roof-bungalow.webp`（案例库；alt「在复杂坡顶线条上铺设光伏板的平房」）；https://media.vibefather.ai/assets/9d785d3b-cafc-47b4-9ce7-0cf30d2f85c8/array-detail.webp → `array-detail.webp` → `public/images/array-detail.webp`（案例库/流程；alt「光伏板阵列与安装导轨的近景细节」）；https://media.vibefather.ai/assets/9d785d3b-cafc-47b4-9ce7-0cf30d2f85c8/inverter-wall.webp → `public/images/inverter-wall.webp`（流程；alt「电表旁整洁的壁挂式逆变器与走线管」）；https://media.vibefather.ai/assets/9d785d3b-cafc-47b4-9ce7-0cf30d2f85c8/golden-roof.webp → `public/images/golden-roof.webp`（案例库；alt「沐浴在傍晚金色阳光中的屋顶光伏板」）。共六个文件。
- 图片：在项目根目录编写 `ASSETS.md`，以表格列出 path、source URL、author、license——每张照片占一行（来源 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可 `'Distributed with the template'`），另为 `@fontsource-variable/manrope`、`@fontsource-variable/public-sans` (OFL-1.1) 与 `lucide-react` (ISC) 各列一行。绝不可用图库网站图片或包含人物、人脸、手部、可读品牌的图片替换。
- 图标：仅使用 `lucide-react`：Sun, ClipboardList, PencilRuler, FileCheck, Wrench, Zap, Check, Plus, ArrowRight, MapPin, Phone。描边宽度 1.75，尺寸 16–24px，继承文字颜色。带光芒的太阳图形、太阳+屋顶印章、滑块、步骤连接线和 favicon 均使用代码绘制 SVG。`public/favicon.svg`：`viewBox='0 0 32 32'`，32×32 `rx='8'` 矩形填充 `#1B3A5C`，卡片白（`#FFFFFF`）屋顶线条上方绘制带光芒的琥珀色（`#F0A419`）太阳。无其他标志：公司名称始终以字体排版呈现；无真实认证标志——徽章保持通用几何形态。
- 字体：按配置要点安装 `@fontsource-variable/manrope` 和 `@fontsource-variable/public-sans`，并在 `src/fonts.ts` 中引入。Vite 会自动将 woff2 文件打包进 `dist/`。
- 图片：代码绘制元素包括太阳图形与光芒、滑块、步骤连接线、印章、标签和 favicon。除六张照片外不引入其他位图，不使用插画，不加载地图瓦片。

## 禁忌事项
- 无后端、无表单提交、不向任何 API 发起请求：计算器为 `src/lib/solar.ts` 中的纯前端运算并明示假设，评估表仅在浏览器本地保存并如实提示。
- 单页内所有链接均为锚点（`./index.html#calculator`、`#how`、`#financing`、`#projects`、`#assessment`、`#faq`）。
- 全部资源自托管：字体通过 Fontsource，图标使用 npm 包或内联 SVG，图片下载至 `public/images/`。严禁 CDN `<script>` 或 `<link>` 标签、Google Fonts 或统计脚本。
- 生产构建须压缩，无 source maps，不把 `src/` 复制到 `dist/`，单条 `npm run build` 命令完成，输出在 `dist/` 且小于 10 MB。
- 严禁出现真实安装商、组件厂商、电力公司或认证机构名称；省电金额与回本年限均为附带明示前提的示例测算；照片不含人物、人脸、手部或可读标牌。
- 全站不出现任何日期或年份，绝不显示今日日期。
- 除页脚可选署名链接外，站内绝不提及 VibeFather 或其他真实品牌；全部文案均为虚构创作。
- 严格遵循 `prefers-reduced-motion`：禁用缩放、绘制、跳数与弹出动效，滑块和测算结果即时更新，保留颜色与边框悬停效果。
- 页面须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；滑块、下拉框与表单均可纯键盘操作（方向键调节滑块）并具备清晰焦点环。
- 文案保持扎实具体：禁用占位假文、禁用「驾驭太阳」类空泛口号；每项费率、步骤和发电数值都存于 `src/content.ts` 并附示例标注。

---
— Prompt by VibeFather · https://vibefather.ai/t/solar-installer-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请移除：https://vibefather.ai/takedown
