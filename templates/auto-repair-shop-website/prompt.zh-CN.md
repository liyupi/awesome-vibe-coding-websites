> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 汽修店网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
为位于 [CITY] 的独立汽修店 [SHOP] 构建一个双页网站——主打 [SPECIALTY]——联系电话 [PHONE]。网站必须迅速建立信任：列出附带价格区间与工时的服务项目、简明扼要的书面质保、写明具体车型与维修项目的车主评价、异响排查常见问题，以及能够记录车辆信息与故障经过的预约表单。页面包括：index.html、booking.html。一切均在浏览器内运行，不向任何外部提交数据。

- 目标受众：25–70 岁担心被过度推销的车主——包括开着老车上下班的通勤族、给孩子买第一辆车的家长，以及录下一段神秘嗡嗡声的车主。他们希望进店前就看到透明报价区间与书面质保，并感受到这家修车铺见过更棘手的状况。
- 核心目标：预约工位。访客在十秒内即可看到坦诚的价格区间、质保承诺与门店电话；两分钟内在异响问答中对号入座，并打开工位预约表单。
- 语气风格：直来直去的汽修前台口吻：短句干脆、区间精确（如「$180–320，视刹车片型号而定」），拿车况轻松打趣，但绝不拿车主开玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，自 'motion/react' 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/barlow (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。在项目根目录放置两个真实 HTML 页面：index.html（入口 src/main-home.tsx）与 booking.html（入口 src/main-booking.tsx）。
  - vite.config.ts：设置 base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), booking: resolve(__dirname, 'booking.html') } } }。切勿将 src/ 复制进 dist/。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './booking.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部颜色以 kebab-case 键名加入 theme.extend.colors（shop-white、mist、steel、steel-deep、ink、slate、safety、safety-deep、good、rule），fontFamily 设为 display ['Barlow Condensed', 'Arial Narrow', 'sans-serif']、sans ['Barlow', 'system-ui', 'sans-serif']、mono ['Barlow Condensed', 'ui-monospace', 'monospace']（价格区间使用 Barlow Condensed 配等宽数字）。将 borderRadius DEFAULT 设为 6px，并添加 maxWidth { container: '1200px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/barlow-condensed/500.css'、'@fontsource/barlow-condensed/600.css' 与 '@fontsource/barlow/400.css'、'@fontsource/barlow/600.css'；在两个入口文件中分别导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（强类型定义所有文案、服务项、价格区间、评价、FAQ 回答、营业时间与图片路径）、src/lib/brand.ts（shopSlug 为 [SHOP] 小写并将连续非字母数字字符替换为 '-'，phoneDigits 为提取 [PHONE] 纯数字供 tel: 链接使用，emailDomain 为去掉连字符的 shopSlug + '.com'）、src/lib/storage.ts（使用 try/catch 包裹的安全 localStorage 读写，键名前缀为 shopSlug + ':'）。
  - 状态管理：src/store/booking.ts 为精简外部 store（useSyncExternalStore），保存预约草稿 { name, phone, make, model, year, plate, service, day, story } 与 sent 标记，持久化至 localStorage 键 shopSlug + ':booking'。确认卡片直接由该状态渲染；点击「再约一辆」即清空状态。
  - src/components/ 下的组件：Header.tsx（醒目展示电话号码）、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx、TireRule.tsx（代码绘制的胎纹分隔线）；首页：Hero.tsx、Services.tsx（ServiceRow.tsx 与 RangeTag.tsx）、WarrantyStrip.tsx、Reviews.tsx、NoiseFaq.tsx；预约页：BookingForm.tsx（VehicleFields.tsx、ServiceSelect.tsx、DayChips.tsx、StoryField.tsx）、Confirmed.tsx。由 src/pages/Home.tsx 与 Booking.tsx 组合渲染；两页均渲染 Header 与 Footer。
  - 首次构建前，使用 curl -L -o 按指定文件名将「素材」中列出的全部图片下载至 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」要求编写 public/favicon.svg。两个 HTML 文件均设置 lang en、<meta name='theme-color' content='#F6F5F1'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>。标题：index.html 为 '<title>[SHOP] — [CITY]实在汽修</title>'，booking.html 为 '<title>预约工位 — [SHOP]</title>'。直接打开 booking.html 须展示空白表单，绝不报错。
  - 按「素材」要求在项目根目录编写 ASSETS.md。
  - dist/ 包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张图片，总大小控制在 10 MB 以内。

## 变量
- [SHOP] — 汽修店名称（默认值：「费氏父子汽修」）。虚构店铺名称，用于字标、标题、页脚、邮箱（service@ + 去除连字符的 shopSlug + .com）与 localStorage 键名。切勿使用真实门店或连锁品牌。
- [CITY] — 所在城市（默认值：「四川成都」）。门店所在地，用于首屏、评价街区与页脚。可使用真实城市，街道地址须虚构。
- [PHONE] — 联系电话（默认值：「028-555-0189」）。店铺电话，包含 555 虚构号段。醒目展示于页眉与首屏，并提取数字生成 tel: 链接。
- [SPECIALTY] — 专长简介（默认值：「刹车维保、故障诊断与实在建议」）。一句简短的门店招牌专长，主导首屏文案、首个服务分组定位与其中一条 FAQ 回答。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/auto-repair-shop-website（默认：开启；删除本行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每条标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、排版与动效保持原样。
请将全部文案、图片路径与链接集中在同一个内容文件中（例如 `src/content.ts`），并按区块建立键值索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 车间白 `#F6F5F1` — 两个页面的主背景色。
- 浅雾灰 `#ECEBE4` — 交替区块背景（服务项目、异响问答）与悬停填充。
- 工业钢蓝 `#2E4A62` — 主色调：标题墨色、主按钮、选中标签与焦点环。
- 深钢蓝 `#22394C` — 主按钮悬停态、页脚背景与质保条底色。
- 深墨黑 `#20242A` — 正文、服务名称与图标颜色。
- 岩灰 `#5B6470` — 次级文字、图注、眉标与价格补充尾注。
- 警示黄 `#F2B705` — 唯一强调色：价格区间连接符与标记、质保徽章、选中日期、键盘焦点点缀与胎纹分隔线。
- 深警示黄 `#C99A04` — 警示黄的悬停与按下状态。
- 确认绿 `#2E7D4F` — 预约确认对勾、「营业中」圆点与质保核对勾。
- 细线灰 `#D9D7CF` — 1px 发丝线、卡片边框、输入框边框与分隔线。

### 排版
- 展示字体：H1、H2、H3、服务名称、电话号码、价格区间与字标——Barlow Condensed 实干型大写风格：Barlow Condensed (OFL)，字重 500/600
- 正文与界面：正文、按钮、表单字段、FAQ 回答与图注：Barlow (OFL)，字重 400/600

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1200px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶规范：H1 clamp(46px, 7vw, 92px) Barlow Condensed 600 大写，行高 0.98；H2 clamp(32px, 4.4vw, 54px) Barlow Condensed 600 大写；H3 22px Condensed 600；页眉电话 Condensed 600 24px 等宽数字；导语 Barlow 400 18px / 1.65 深墨黑 90%；正文 16px / 1.7（最大宽度 64ch）；眉标 Barlow 600 12px 大写、字距 0.18em 岩灰；图注 13px 岩灰；价格区间 Condensed 600 20px，区间破折号采用警示黄。按钮：高 52px，Barlow 600 14px 大写、字距 0.06em。主按钮：工业钢蓝填充、车间白文字。次按钮：1px 深墨黑边框、深墨黑文字。输入框：高 50px，1px 细线灰边框、纯白填充，聚焦态为工业钢蓝边框。全局焦点环：2px 工业钢蓝轮廓线配 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一使用 6px。999px 仅用于胶囊按钮、徽章与营业中圆点。
- 动效：缓动函数：显现动效使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单切换与 FAQ 展开使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。如修车车间般稳重扎实——绝无弹跳感。
- 动效：区块显现：由 <Reveal> 包裹的区块初始处于 opacity 0、translateY(12px)，进入视口 15% 时经 600ms --ease-out 落定（Motion whileInView，viewport once）。同级元素错峰 70ms。
- 动效：首屏：工位照片在 2400ms 内从 1.04 缓慢缩至 1.0；标题上浮 18px；电话号码压轴显现并伴随警示黄下划线绘出。
- 动效：服务行：悬停时底色填充浅雾灰，价格区间向右轻移 6px 并带警示黄刻度；右侧淡入指向 ./booking.html?service=<slug> 的「预约」胶囊按钮。
- 动效：质保条：滚动至视口时徽章单次描边绘出（stroke-dashoffset）；三条承诺以 60ms 错峰显现。
- 动效：异响问答：手风琴以 300ms --ease-io 从 0 展开至 auto；每次展开时，对应的声音波形图标（尖叫/敲击/嗡鸣/摩擦四组 SVG 波形）单次播放波形动效（减弱动态效果模式下关闭）。
- 动效：预约表单：日期标签选中时于 150ms 内填充工业钢蓝；校验失败提交时横向轻晃 4px 并展示行内提示；提交后经 300ms --ease-io 切换至确认态，绘出确认绿对勾并盖下一枚由 -6deg 旋至 -2deg 的警示黄「已入工单」印章。
- 动效：胎纹分隔线：随区块进入视口滑入展开（600ms，仅一次）。
- 动效：链接：.link-draw 在悬停与 focus-visible 时于 250ms 内展开 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 关闭缩放、描边、错峰与印章动画，所有元素直接静止呈现。同时在 index.css 中使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。
- 图像风格：车间纪实摄影，六张均专为本模板拍摄制作、风格统一：整洁的独立修车工位、暖色调工作灯配钢蓝色阴影、去除车标的通用车辆（无标志、无清晰车牌——车牌留白或遮蔽）、工具、轮胎与配件。绝不出现人物（无人脸、无手部），无清晰可读文字或招牌。所有照片采用 object-fit cover 并使用「素材」中指定的 object-position，6px 圆角、无阴影；置于车间白上的照片加 1px 细线灰边框。图注采用 Barlow 13px 岩灰。代码绘制元素：胎纹分隔线、四枚异响波形 SVG、质保徽章、「已入工单」印章、选项标签与 favicon。图标仅使用 lucide-react，描边宽度 2。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规则** — 以下文案均按默认值编写（[SHOP] = 费氏父子汽修，[CITY] = 四川成都，[PHONE] = 028-555-0189，[SPECIALTY] = 刹车维保、故障诊断与实在建议）。将所有字符串、价格区间与列表统一放在 src/content.ts 中并由此渲染；两个页面共享同一内容文件。若任意变量值变更，请相应重写首屏、全部服务名与价格区间、质保条款、评价与 FAQ 回答，使其贴合新店铺且真实可信，同时保持相同结构与数量（3 组共 9 项服务、3 条质保承诺、3 条评价、4 条异响解答）。所有技师、车主与金额均为虚构。营业时间：周一至周五 7:30–18:00，周六 8:00–14:00，周日休息。服务明细（分组 · 名称 · 价格区间 · 工时）：常规保养：「机油与滤芯更换」$65–110「45 分钟」；「刹车片与刹车盘」$180–320 每轴「90 分钟」；「全车安全检测」$0「40 分钟——永久免费」。故障维修：「故障码诊断（发动机故障灯）」$95「60 分钟，修车全额抵扣」；「正时皮带更换」$620–940「全天」；「底盘悬挂维修」$240–600「开工前先报价」。轮胎服务：「新胎安装与动平衡」$95/条 +胎款「单条 45 分钟」；「扎胎修补」$25–45「30 分钟」；「四轮定位」$89「50 分钟」。
   布局：无
   动效：无
2. **页眉（全站共用）** — 左侧：字标「[SHOP]」（Barlow Condensed 600 20px 大写），下方配「独立修车铺 · 费家两代人的手艺」（10px 大写岩灰），链接 ./index.html。右侧导航（Barlow 600 14px）：「服务与报价」→ ./index.html#services、「异响问答」→ ./index.html#noise、「预约工位」→ ./booking.html；随后以 Condensed 600 24px 展示电话「[PHONE]」作为带警示黄下划线的 tel: 链接。820px 以下保留字标 + 电话 + 打开浅雾灰全屏菜单的 Menu 图标。
   布局：吸顶置顶，高 76px，车间白/95% 背景模糊，细线灰边框——电话号码永不隐藏。
3. **首屏** — 双栏布局。左侧：眉标「独立汽修 · [CITY]」；H1「我们把车修好，」/「*也把车讲明白。*」；导语（最大宽度 520px）：「[SPECIALTY]——公开透明的价格区间、白纸黑字的质保书，以及当你问『这个真的得换吗？』时，有时候会回答『不用』的修车铺。」；主按钮「预约工位」→ ./booking.html，下方附带第二行 tel: 电话链接；信任栏：「全车检测永久免费」「24 个月书面质保」「多数维修当天交车」。右侧：bay-clean.webp（4:3），配图注「二号工位，周二早高峰来临之前」。副导语首字母大写（或中文规范句首）；H1 以非斜体排成两行；质保与免费检测的对勾尺寸为 14–16px。
   布局：车间白背景，顶部垂直内边距 104px；左占 6 栏，右占 5 栏并向右偏移 1 栏。
4. **服务与报价** — 区块 id='services'。眉标「服务项目与真实区间」与 H2「车还没开进门，价格先摆明。」三个分组卡片（常规保养 / 故障维修 / 轮胎服务）置于浅雾灰背景上，九项服务按行排列：服务名称（Condensed 600 18px）、价格区间（'$180–320' 配岩灰尾注「每轴」）、右侧工时（「90 分钟」）。每行悬停时浮现「预约 →」链接至 ./booking.html?service=<slug>。网格下方注明：「以上区间均为实在起步价——任何超出预估的动工都会先打电话征得你同意。」并接 TireRule 胎纹分隔线。每条服务行须采用固定网格列：固定名称列、固定右对齐价格列（tabular-nums）与工时列——价格绝不与名称重叠，也绝不逐词折行；价格主体用深墨黑 20px，警示黄仅用于区间破折号与刻度标记。卡片顶部对齐（align-items: start）且高度均衡；轮胎配图独立占据一个网格单元并附带图注；区块上方不得留出多余空白带。
   布局：三栏 24px 间距（900px 以下纵向堆叠）；行间 1px 细线灰分隔，16px 内边距；价格区间采用 Condensed 600 20px 等宽数字。
5. **质保条** — 深钢蓝通栏色带，左侧放代码绘制的警示黄徽章：「24 个月 / 24,000 英里」，右侧三项承诺（确认绿对勾配纯白文字）：「配件与工时双双承保——绝不拿『正常驾驶』当免责借口」「每张结算单书面写明，卖车亦可随车转让」「只要是我们修的就管到底，而且我们就守在这儿」。右侧配注脚：「这份质保，就是我们给自己写的好评。」三条核对项平分三个 1fr 栏位，标题栏略窄且注脚置于标题下方，令整条色带视觉均衡。
   布局：全宽色带，垂直内边距 56px；徽章 96px，三栏承诺间以 1px 白色/15% 竖线分隔。
6. **车主评价** — 眉标「前台实录」与 H2「听听车主怎么说。」三张卡片：「“电话里给了一个区间，结账居然比下限还低。我顺口让他们再查个地方，他们看完说根本没坏不用动。哪有这么实在的店？”」——「玛塔·G. · 2014 款两厢车 · 更换刹车」；「“他们把磨坏的旧件摆在新件旁边给我看，还让我拍照。我们车友群一致评它为本月最佳。”」——「德文·R. · 2018 款跨界车 · 悬挂维修」；「“那阵嗡嗡声原来是轮毂轴承。别家说『大概率没事』，费师傅说『撑三周，再拖就贵了』。结果还真就是三周。”」——「琼与阿特·T. · 2012 款轿车 · 轮毂轴承」。
   布局：车间白背景；三栏 24px 间距，卡片配细线灰边框；引文 Barlow 16px / 1.7，署名岩灰 13px，车型与项目采用工业钢蓝 600。
7. **异响问答** — 区块 id='noise'。眉标「这是什么声音？」与 H2「四种异响，四个明白答案。」手风琴列表配代码绘制的波形图：「踩刹车时发出尖叫声」——「典型的刹车片磨损报警。要是刚响没几天，这周来修最划算——刹车盘多半还能保住。上举升机看两分钟，检查一分钱不收。」「发动机传来敲击声」——「这种响声我们绝不靠猜。可能是液压挺柱，也可能更严重；只要出现敲击声，当天安排诊断，动扳手前一定先打电话沟通。」「随车速变化的嗡嗡声」——「通常是轮毂轴承或轮胎吃胎。如果在车速起来时轻打方向，嗡嗡声跟着变化，多半是轴承——尽早送来，这可不是能拖好几个月的动静。」「转弯或换挡时的金属摩擦声」——「摩擦声就是金属在没经过同意的情况下硬碰硬。别再猛开了，赶紧约个工位，准确告诉我们什么时候响——你的描述就是一半诊断。」收尾句：「还是拿不准？直接打 [PHONE]，对着电话学给我们听。大家都这么干。」
   布局：浅雾灰背景；每行采用卡片底配细线灰边框；左侧 40px 波形图标，问题 Condensed 600 20px，回答 Barlow 15.5px / 1.7、最大宽度 64ch，右侧 Plus 图标。容器最大宽度 780px。
8. **页脚** — 深钢蓝背景。三栏布局：1) 字标 +「[SHOP]」，下方「独立汽修 · [CITY] · 费家父子与举升机」。2)「门店信息」：「基尔本大道 2210 号，[CITY]」、service@ + emailDomain、[PHONE]（tel: 链接）。3)「营业时间」：周一至周五 7:30–18:00，周六 8:00–14:00，周日休息；「冬日借用雪铲，免费」。底部一行：「© [SHOP]。报价实在，咖啡也是真的。」
   布局：上下内边距 64px，3 栏排布，底部行位于白色/15% 分隔线下方 32px。768px 以下纵向堆叠。

### 预约工位（`booking.html`）
1. **页面首部** — 实底页头区。眉标「预约工位」，H1「说说你的车出了什么状况。」导语：「填好五个字段，再用你自己的话聊聊故障经过。订任何配件前我们都会先来电确认——通常当天下午就打给你。」
   布局：车间白背景，垂直内边距顶部 136px、底部 48px，配底发丝线。H1 最大宽度 760px。
2. **预约表单** — 卡片白面板：联系行（姓名、电话）；VehicleFields（车型下拉选择通用分类——「紧凑型车」、「三厢轿车」、「SUV/跨界车」、「皮卡/卡车」、「MPV/厢式车」、「电动车」——外加型号与年份输入框，以及占位符为「车牌号（或『暂无』）」的车牌输入框）；ServiceSelect（九项服务，从首页服务行进入时通过 ?service=<slug> 预选；直接打开时默认选中「故障码诊断（发动机故障灯）」）；DayChips（未来 7 个工作日；标注周六营业时间较短；周日禁用并标「休息」）；StoryField（textarea，占位符「异响、漏液还是仪表盘亮灯——什么时候出现、听起来像什么。欢迎用拟声词描述。」）；主按钮「提交预约至车间」，附注「仅保存在当前浏览器——真实网站会直通门店电话。此处不会向外发送任何数据。」确认态：绘出确认绿对勾、警示黄「已入工单」印章、「谢谢你，[NAME]。」、「我们将致电 [PHONE] 确认 [DAY] 的 [SERVICE] 工位安排。」、以引号回显车主描述的故障经过，并提供「再约一辆」清空表单。状态持久化于 localStorage。
   布局：浅雾灰背景；面板最大宽度 680px，内边距 28px，细线灰边框，6px 圆角；560px 以下双列联系行转为纵向堆叠。
3. **安心保障条** — 表单下方：三条带对勾的克制承诺：「预约不收定金」「动配件前必先电话报出确切价格」「离店十分钟车程内免费送你回家」。接 TireRule 胎纹分隔线与一句居中提示：「更喜欢直接通话？拨打 [PHONE]，周一至周五 7:30–18:00。」
   布局：延续浅雾灰背景；保障条内边距 72px；居中提示位于下方 40px。

## 素材
- 图片：本设计专属模板照片（可随本模板自由再分发）。请使用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/642f4eba-5f1d-40c1-b579-c6701c5c58a4/bay-clean.webp → public/images/bay-clean.webp（首屏；object-position 50% 55%；alt「整洁的汽修工位，举升机上停着一辆无车标通用汽车，暖色工作灯光照亮四周」）；https://media.vibefather.ai/assets/642f4eba-5f1d-40c1-b579-c6701c5c58a4/brakes-job.webp → public/images/brakes-job.webp（服务区配图；alt「工作台上的全新刹车盘与卡钳」）；https://media.vibefather.ai/assets/642f4eba-5f1d-40c1-b579-c6701c5c58a4/diag-screen.webp → public/images/diag-screen.webp（异响问答配图；alt「放在诊断推车上的检测平板，屏幕显示抽象仪表图形」）；https://media.vibefather.ai/assets/642f4eba-5f1d-40c1-b579-c6701c5c58a4/tires-stack.webp → public/images/tires-stack.webp（服务区轮胎分组；alt「车间里码放整齐的一摞全新轮胎」）；https://media.vibefather.ai/assets/642f4eba-5f1d-40c1-b579-c6701c5c58a4/tools-wall.webp → public/images/tools-wall.webp（预约页配图；alt「排列整齐的扳手与套筒洞洞板工具墙」）；https://media.vibefather.ai/assets/642f4eba-5f1d-40c1-b579-c6701c5c58a4/coffee-counter.webp → public/images/coffee-counter.webp（评价区配图；alt「配有一壶咖啡与两把椅子的小巧等候区吧台」）。共六个文件。
- 图片：在项目根目录编写 ASSETS.md 表格，列明 path、source URL、author 与 license——每张照片占一行（来源写「media.vibefather.ai, made for this template」，作者「VibeFather」，许可「Distributed with the template」），另为 @fontsource/barlow-condensed、@fontsource/barlow（OFL-1.1）与 lucide-react（ISC）各列一行。切勿用图库网站或含人物、人脸、清晰车牌、车标或工具品牌的图片替换模板照片。
- 图标：仅使用 lucide-react：Wrench、Gauge、Disc（刹车）、CircleDot（轮胎）、PhoneCall、Clock、Check、Plus、X、Car、CalendarDays、ArrowRight。描边宽度 2，尺寸 16–24px，颜色继承文本。胎纹分隔线、四枚异响波形图、质保徽章、「已入工单」印章与 favicon 均采用代码绘制 SVG。public/favicon.svg：viewBox 0 0 32 32，一个 rx 6、填充 #2E4A62 的 32×32 矩形，内部绘制车间白扳手图标并点缀一星警示黄（#F2B705）火花。不设其他 Logo：店名始终以纯排版字体呈现。
- 字体：按「初始化与配置」要求安装 @fontsource/barlow-condensed 与 @fontsource/barlow，并在 src/fonts.ts 中导入。Vite 会自动将 woff2 文件打包进 dist/。
- 图片：代码绘制元素包括胎纹分隔线、四枚异响波形图标、质保徽章、「已入工单」印章、日期标签与 favicon。除六张照片外不添加其他位图，不使用插画，不使用地图瓦片。

## 禁忌事项
- 无后端、无表单提交、不向任何 API 发起 fetch：预约仅保存在浏览器本地（localStorage）并在表单中如实说明；tel: 链接直接由 [PHONE] 构造。
- 每个站内链接必须指向明确文件名（./index.html、./index.html#services、./index.html#noise、./booking.html、./booking.html?service=brakes）——绝不指向裸目录；直接打开 booking.html 须展示空白表单。
- 全部资源自托管：字体通过 Fontsource 引入，图标使用 npm 包或内联 SVG，图片下载至 public/images/。禁用任何 CDN <script> 或 <link> 标签、Google Fonts 与统计代码。
- 生产构建需压缩混淆、无 source map、不将 src/ 复制进 dist/，仅需单一命令 npm run build，dist/ 产物控制在 10 MB 以内。
- 禁止使用真实门店、连锁品牌、配件品牌或汽车品牌；照片中的车辆保持通用且无车标、车牌留白；不出现人物、人脸或手部；不出现清晰可读招牌。
- 除两代传承字样与既定评价中的旧车年款外，页面不出现任何日历日期或年份；站点绝不展示当天日期。
- 除可选的页脚鸣谢链接外，站点内绝不提及 VibeFather 或其他品牌；全部文案均为原创虚构内容（英文原版为美式英语，本地化时使用地道简体中文）。
- 严格遵循 prefers-reduced-motion：关闭缩放、波形动画、印章与错峰效果，所有元素直接静止呈现。
- 网站须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；表单、下拉与标签均支持纯键盘操作并带清晰焦点环。
- 保持文案具体实在：绝不出现 lorem 占位符或 4S 店营销套话；所有价格区间、营业时间与工时均统一存放在 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/auto-repair-shop-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申请：https://vibefather.ai/takedown
