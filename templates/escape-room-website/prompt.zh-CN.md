> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 密室逃脱网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
为 [CITY] 的密室逃脱馆 [BRAND] 构建单页网站，内设四个原创密室主题。页面先以氛围慑人：近黑的微颗粒底色、一抹琥珀微光、宽字距黑色电影风排版，以及在深邃阴影中由单一实景光源照亮的密室实拍。访客可浏览主题、为同行伙伴暂留晚间场次，并查看团建包场方案。所有交互均在浏览器端完成。

- 受众：[CITY] 当地想体验 60 分钟烧脑挑战、希望免去反复电话沟通即可锁定晚间场次的朋友小队、下班同僚与企业活动组织者。
- 目标：引导访客选定主题、按人数暂留一个晚间场次（本地保存并如实告知），或致电咨询团队包场之夜。
- 语调：黑色电影般的笃定气质：短促直白的陈述句，带一丝冷幽默，绝不浮夸装神弄鬼。密室低语，琥珀微光代为发声。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react + react-dom 18 (MIT)、motion (motion.dev) 11 (MIT)、lucide-react (ISC)、@fontsource/bebas-neue、@fontsource/barlow、@fontsource/space-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 npm create vite@latest 的 react-ts 模板初始化。项目根目录仅保留单个 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：设置 base 为 './'，plugins 为 [react()]，build 为 { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。绝不将 src/ 复制到 dist/。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将设计配色加入 theme.extend.colors（ink、char、smoke、bone、ash、amberGlow、amberDeep、rule），配置字体族 display/text/mono，并添加字距令牌（tracking-noir 0.16em、tracking-wide-caps 0.12em）。
  - src/fonts.ts 导入 @fontsource/bebas-neue、@fontsource/barlow/400.css、500.css、600.css 以及 @fontsource/space-mono/400.css、700.css，并在 src/main.tsx 中引入 fonts.ts。
  - src/index.css 全局样式：body 背景为 ink 并叠加固定微颗粒质感（3% 不透明度的内联 SVG feTurbulence data-URI，pointer-events none，z-0），选中文本高亮为 ink 底上的 amberGlow，focus-visible 轮廓为 1px amberGlow。
  - src/content.ts 集中保存所有字符串与数据结构：rooms（slug、name、locks 1-5、players、teaser、image、alt）、dayChips、带暗夜场规则的 slots、人数范围、packages、faqs、地址、营业时间、电话、票价与品牌信息。组件中不留任何硬编码文案，替换变量时只需改写此文件。
  - src/lib/brand.ts：brandSlug 为 [BRAND] 转小写并将非字母数字合并为连字符后的标识；localStorage 键名为 `${brandSlug}:hold`，以 JSON 存储 { room, day, slot, players }。
  - src/components/ 下包含：Header.tsx、Hero.tsx（内含 DustCanvas）、Reveal.tsx（Motion whileInView 封装，淡入 + 上移 24px，480ms，80ms 错峰）、RoomCard.tsx、Booking.tsx（DayChips、SlotGrid、Stepper、SummaryPanel）、TeamBuilding.tsx、Faq.tsx、Footer.tsx。
  - DustCanvas：覆盖于首屏照片之上的 60 粒子画布，1–2px 琥珀微尘以 3% 不透明度通过 requestAnimationFrame 缓慢向左上方飘浮；在 prefers-reduced-motion 下仅绘制一帧静态画面即停止。
  - public/favicon.svg：64px #0B0A08 圆角方块内嵌简洁的代码绘制琥珀色钥匙剪影。构建前将「素材」中的六张照片下载至 public/images/，并在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 及六张 webp 图片，总大小控制在 20 MB 以内。

## 变量
- [BRAND] — 场馆名称（默认值：「九号秘库」）。虚构的密室逃脱品牌。用于字标、页面标题、brandSlug（localStorage 键名）及全站各处提及，严禁使用真实场馆或连锁品牌。
- [CITY] — 所在城市（默认值：「俄勒冈州波特兰」）。场馆所在地，出现在首屏眉标与页脚地址中。可使用真实城市。
- [SIGNATURE_ROOM] — 招牌主题（默认值：「最后一道电波」）。主打密室：排在首位主题卡片、预约面板默认选中项，也是首屏文案的核心依托。
- [RATE] — 单人票价（默认值：「¥268」）。每位玩家单场票价字符串，用于每张主题卡片、预约总价计算（players × RATE）与团建导语。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/escape-room-website（默认值：yes；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与视觉内容；布局、配色、字体与动效保持原样。
请将全部文案、图片路径与链接统一存放在单个内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 墨夜黑 `#0B0A08` — 全局页面底色——宛如熄灯后的密室，叠加 3% 细腻胶片颗粒纹理。
- 炭褐黑 `#15120D` — 卡片槽底、预约摘要面板、FAQ 行与移动端菜单遮罩。
- 烟灰褐 `#1F1B15` — 悬停表面、芯片底色与人数步进器按钮。
- 象牙骨白 `#EDE5D3` — 主文本：标题、正文、导航与深底按钮文字。
- 灰烬褐 `#9C9080` — 次要文本：眉标、悬念短语、说明与未选场次。
- 琥珀微光 `#E2A13C` — 唯一强调色：主 CTA 填充、锁具图标、价格、已选标签、呼吸微光与聚焦环。
- 深琥珀 `#B87E23` — 琥珀色的悬停与按压态。
- 暗线褐 `#2B261E` — 1px 细线：卡片边框、页眉底线、FAQ 分隔线与步进器描边。

### 字体排版
- 展示 — 字标、H1、H2、主题名、面板标题。Bebas Neue，全大写，字距 0.16em（主题卡片 0.12em），紧凑行高 1.05：Bebas Neue (OFL)，字重 400
- 正文 — 正文、悬念简介、导航与按钮（标签使用 Barlow 600 全大写配 0.12em 字距）：Barlow (OFL)，字重 400/500/600
- 等宽 — 场次时间、价格、玩家人数、电话号码与首屏下方的主题索引：Space Mono (OFL)，字重 400/700

### 布局与动效
- 间距：区块间距桌面端 112px、移动端 72px；容器宽 1200px，左右内边距 32px。卡片留白充裕：内边距 32px，网格间距 32px。首屏高 92vh，文案垂直居中。
- 圆角：利落锋利，呼应主题气质：卡片、面板与图片 2px；仅星期芯片与场次胶囊使用 999px；CTA 按钮为 2px 矩形。
- 动效：克制缓慢是关键：滚动入场在 480ms 内淡入并上移 24px，错峰 80–90ms，绝不生硬跳出。
- 动效：琥珀强调色如呼吸般律动——CTA 与字标下划线运行 6s 的 text-shadow/box-shadow 脉冲（不透明度 1.0 至 1.15），在 prefers-reduced-motion 下完全停止。
- 动效：微尘粒子：60 粒琥珀微尘以 3% 不透明度缓慢向首屏左上方飘浮；减弱动态效果下仅渲染静态单帧。
- 动效：悬停交互：主题照片在 300ms 内将亮度由 0.9 提至 1.05；芯片按压缩放至 0.96；人数变更时预约总价在 180ms 内交叉淡变。
- 动效：手风琴：220ms 高度缓动展开，伴随 ChevronDown 旋转 180deg。
- 图像与视觉：统一黑色电影实拍影调：每张照片均呈现深邃阴影中由单一暖琥珀实景光源照亮的密室或道具，带细腻胶片颗粒，无人物、无可读文字、无标志。首屏为广角秘库全景；主题卡片为对应核心道具；团建区块为简报休息厅。切勿过度提亮破坏影调。

## 页面与区块
### [BRAND] — 单页暗调密室主题、预约、团建之夜与 FAQ（`index.html`）
1. **页眉** — 吸顶页眉，在首屏上方呈透明态，向下滚动 24px 后转为实心墨夜黑并带 1px 暗线褐底线。左侧：Bebas Neue 24px、0.18em 字距、象牙骨白字标 [BRAND]，末尾下方有一条缓慢呼吸脉冲的 2px 琥珀微光下划线。中间导航（桌面端）：「主题」「预约」「团建」「FAQ」——Barlow 500 12px 大写、0.12em 字距，150ms 内由灰烬褐淡变为象牙骨白，各自平滑滚至对应锚点。右侧：Space Mono 13px 电话 (503) 555-0173 配 16px 灰烬褐 Phone 图标，及紧凑 CTA「预约密室」——琥珀微光底、墨夜黑字、Barlow 600 大写、2px 圆角。移动端：字标加两条 1px 象牙骨白横线构成的菜单按钮，点击展开全屏墨夜黑遮罩，纵向以 Bebas Neue 32px 排列四个锚点并在底部显示电话号码。
   布局：单行，1200px 容器，上下内边距 20px。移动端遮罩铺满视口，内容左对齐并垂直居中。
   动效：滚动时页眉背景交叉淡变为实心；移动端菜单遮罩 200ms 淡入并上移 12px，链接错峰 40ms。
2. **首屏** — 全出血 hero-vault-room.webp，高 92vh，object-cover，叠加自左向右的墨夜黑渐变（rgba(11,10,8,0.92) 至 60% 处透明），全局颗粒纹理置于最上层。左侧垂直居中文案区：眉标「密室逃脱 — [CITY]」（Barlow 600 大写 12px、0.32em 字距、灰烬褐）。H1 为 Bebas Neue、clamp(64px, 10vw, 148px)、0.16em 字距、象牙骨白的 [BRAND]，配柔和琥珀字影（0 0 24px rgba(226,161,60,0.25)）。副文案：「四间密室。每场六十分钟。唯一出口——带上你信得过的人。」（Barlow 400 18px、灰烬褐、max-width 46ch）。按钮：「预约密室」（实心琥珀微光）与「查看主题」（描边幽灵按钮，1px 暗线褐边框、象牙骨白字）。首屏左下角边缘上方，以 Space Mono 11px 安静列出四个主题名索引，中间以琥珀斜杠分隔：「最后一道电波 / 钟表匠的债 / 红皮账簿 / 复念长廊」。
   布局：文案位于 1200px 容器左侧 55%；照片在后铺满视口宽度。移动端照片铺满背景，文案底部对齐并留 24px 内边距。
   动效：载入时眉标、H1、副文案与按钮间隔 80ms 依次入场（淡入 + 上移 24px，500ms）。H1 字距在 900ms 内从 0.28em 轻柔收拢至 0.16em，仅执行一次。DustCanvas 在照片上方运行；减弱动态效果下跳过全部动画并直接呈现最终字距。
3. **密室主题** — 眉标「全部主题」（Barlow 600 大写、0.32em、灰烬褐）与 Bebas Neue 44px H2「挑好你的六十分钟。」四张卡片呈 2×2 网格（移动端单列）。每张卡片包含：4:3 道具照片（saturate 0.8、brightness 0.9；悬停 brightness 1.05）、1px 暗线褐边框、炭褐黑背景、32px 内边距。照片下方：Bebas Neue 28px 0.12em 主题名；以五枚 16px Lock 图标展示难度（n 枚填充琥珀微光，其余为暗线褐），后接「4 / 5 难度」类标签；配 Users 图标的玩家人数「2–6 人」；Barlow 15px 灰烬褐一行悬念简介；Space Mono 15px 琥珀微光单价「[RATE] / 人」。四个主题准确数据如下：「最后一道电波」— 4 锁、2–6 人、「无线电塔只在午夜前回答一个问题。」；「钟表匠的债」— 3 锁、2–5 人、「上错发条，整间工坊便会把你留下。」；「红皮账簿」— 2 锁、2–4 人、「筋疲力尽的侦探只把案子查了一半。」；「复念长廊」— 5 锁、4–8 人、「镜子们对出口在哪里意见不合。」每张卡片末尾附带箭头的「选择此主题」文字链接（Barlow 600 大写、琥珀色），点击平滑滚动至预约面板并预选该主题。
   布局：2×2 网格，间距 32px，卡片 1fr；区块位于带颗粒纹理的墨夜黑底上。
   动效：卡片随滚动两两成对淡入上移（24px，480ms，90ms 错峰）。点击「选择此主题」平滑滚动并更新预约面板的主题下拉，同时令下拉边框闪亮一次琥珀微光。
4. **场次预约** — H2「暂留一个夜晚。」下方为桌面 7/5 双栏（移动端堆叠）。左栏：七枚星期芯片——周一 周二 周三 周四 周五 周六 周日——以 999px 胶囊呈现（暗线褐边框、Space Mono 13px、灰烬褐；选中态为炭褐黑底配琥珀微光边框与文字）。此为固定示例周排期，绝不显示具体日期。下方为五个 Space Mono 15px 场次按钮：17:00、18:30、20:00、21:30、23:00。周一至周四的 23:00 场次以 40% 不透明度暗化并附注「深夜暗场 — 请致电洽询」；周五与周六五个场次全部开放。始终确保至少一个场次可选。右栏：炭褐黑摘要面板，1px 暗线褐边框、2px 圆角、32px 内边距——内含主题下拉（四个主题，默认 [SIGNATURE_ROOM]）、2 至 8 人步进器（Minus / Space Mono 20px 人数 / Plus），随后展示摘要行「主题」「场次」（星期 + 时间）、「人数」，以及含计算过程的总价行：「4 × [RATE] = ¥1,072」，总价以 Space Mono 24px 琥珀微光显示。通栏琥珀微光按钮「暂留此时段」。点击后将 { room, day, slot, players } 写入 localStorage 的 `${brandSlug}:hold`，并将面板切换为确认态：Check 图标、「已在本设备暂留」，说明「未扣费也未发送任何数据。请于周三至周日正午后致电 (503) 555-0173 确认场次。」，另附「修改暂留」链接以已填信息返回表单。
   布局：7/5 网格，列间距 48px；桌面端摘要面板在 top 96px 处吸顶跟随。
   动效：芯片与场次按压缩放至 0.96；选中切换 180ms 交叉淡变；人数变更时总价行交叉淡变；确认态 240ms 淡入并上移 12px。
5. **团队建设** — H2「让团队升温的夜晚。」附灰烬褐导语：「同样的密室，独享整层空间，还有一份没人会忘的榜单。」左侧：黑色电影影调的 4:3 lounge-team.webp，配 1px 暗线褐边框。右侧：三条以暗线褐细线分隔的方案行——「热身场」，「¥328 / 人」，「单场密室，赛后现煮咖啡」；「尽兴之夜」，「¥528 / 人」，「连刷两场，中场披萨补给」；「全馆包场」，「¥798 / 人」，「整层包场、三间密室与定制刻字奖杯」。方案名用 Bebas Neue 24px，价格用 Space Mono 琥珀微光，说明用 Barlow 15px 灰烬褐。脚注：「以上套餐均为本模板示例档位——工作日 17:00 起可约，最多容纳 32 人。请致电 (503) 555-0173 转夜场前台。」
   布局：5/7 图文分栏，间距 48px；移动端堆叠且图片居上。
   动效：图片与方案行沿用标准 480ms 淡入上移；悬停方案行时价格在 200ms 内由灰烬褐提亮为琥珀微光。
6. **常见问题** — H2「敲门之前。」炭褐黑底上四条以暗线褐分隔的手风琴行。「卡关了怎么办？」—「拿起对讲机就行。提示不限次数，主持人拿的是保持神秘的薪水，不是为难玩家的薪水。」；「会很吓人吗？」—「紧张悬疑，绝非恐怖鬼屋。我们最暗的房间里也有电灯开关——找到它本身就是谜题。」；「两个人也能玩吗？」—「可以。复念长廊更推荐三人以上；红皮账簿则是专为双人搭档设计的。」；「需要自带什么吗？」—「只需带上脑子与包趾鞋。储物柜、铅笔与胆量我们备好。」问题用 Barlow 600 17px 象牙骨白；回答用 Barlow 400 15px 灰烬褐，最大宽度 60ch。
   布局：单列 760px 左对齐，行间 1px 暗线褐分隔线。
   动效：点击行 220ms 高度缓动展开，ChevronDown 旋转 180deg；同时仅展开一行，默认首行展开。
7. **页脚** — 顶部暗线褐细线，下方为墨夜黑三栏页脚：左侧重复 Bebas Neue 20px 字标；中间联系块——配 MapPin 的「[CITY] 默瑟巷 44 号 地下三层」、配 Clock 的「周三至周日 16:00–23:30」、配 Phone 的「(503) 555-0173」；右侧以 Barlow 12px 大写重复四个锚点链接。底部 13px 灰烬褐小字：「本页所有密室主题、价格与套餐均为虚构示例。」后接可选 [CREDIT] 链接。
   布局：桌面端三栏（左字标、中联系、右链接），移动端堆叠且间距 32px。
   动效：无——页脚保持静止。

## 素材
- image：专为本模板制作的六张黑色电影风摄影照片，可随模板一同分发。构建前请使用 curl -L -o 逐一下载至 public/images/。https://media.vibefather.ai/assets/7212bd1d-e397-44e0-af1e-bba82a902104/hero-vault-room.webp -> public/images/hero-vault-room.webp（首屏背景；alt「近乎全暗的砖墙秘库，一盏吊灯照亮摆满黄铜齿轮与摊开空白账簿的长桌」）；https://media.vibefather.ai/assets/7212bd1d-e397-44e0-af1e-bba82a902104/prop-radio.webp -> public/images/prop-radio.webp（最后一道电波卡片；alt「黑暗中的复古电子管收音机，无字刻度盘泛着琥珀微光」）；https://media.vibefather.ai/assets/7212bd1d-e397-44e0-af1e-bba82a902104/prop-clockwork.webp -> public/images/prop-clockwork.webp（钟表匠的债卡片；alt「单盏琥珀台灯照亮的满墙黄铜齿轮工坊」）；https://media.vibefather.ai/assets/7212bd1d-e397-44e0-af1e-bba82a902104/prop-desk.webp -> public/images/prop-desk.webp（红皮账簿卡片；alt「一盏黄铜台灯照亮转盘电话与空白账簿纸页」）；https://media.vibefather.ai/assets/7212bd1d-e397-44e0-af1e-bba82a902104/prop-mirror.webp -> public/images/prop-mirror.webp（复念长廊卡片；alt「幽暗走廊尽头映出一缕琥珀光线的雕花大镜」）；https://media.vibefather.ai/assets/7212bd1d-e397-44e0-af1e-bba82a902104/lounge-team.webp -> public/images/lounge-team.webp（团建区块；alt「一盏落地灯照亮的简报休息厅，旧皮椅围在矮桌四周」）。在 ASSETS.md 中为每张图署名：「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.」
- icon：仅使用 lucide-react：Phone、Lock、Users、Clock、MapPin、ChevronDown、Check、Plus、Minus、ArrowRight。描边宽度 1.75，尺寸 16–24px，颜色继承。钥匙 favicon 为代码绘制 SVG，不使用图标字体，不引入其他图标集。
- font：@fontsource/bebas-neue (400)、@fontsource/barlow (400, 500, 600)、@fontsource/space-mono (400, 700)，在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包进 dist/。严禁从 CDN 加载字体。

## 禁忌事项
- 无后端、无 API、无表单提交：场次暂留仅保存至 localStorage，且确认文案须明确说明未产生支付也未发送信息。
- 严禁使用真实密室品牌、连锁场馆或主题名；四个主题、团建方案、榜单台词与电话号码均为本模板虚构。
- 照片仅呈现密室空间与道具——不得出现演员面孔、手部、可读文字或标志；切勿向演示站添加人物照。
- 不显示日历日期与实时时钟：星期芯片为固定的周一至周日示例模式，场次为五个固定示例时间，站点永不显示当天日期。
- 团建档位均为虚构示例定价；严禁提及真实团建机构名称。
- 全部资源自托管：字体用 Fontsource，图标用 lucide-react，图片下载至 public/images/——不使用 CDN script/link 标签或统计脚本。
- 静态构建：开启压缩、无 sourcemap、不将 src/ 复制到 dist/，一条命令 npm run build 完成构建，dist/ 小于 20 MB。
- 站内链接使用指向 ./index.html 的锚点（#rooms、#book、#teams、#faq）；绝不指向裸目录。
- 遵循 prefers-reduced-motion：关闭呼吸脉冲、微尘飘浮与字距收拢——入场立即完成，页面保持清晰可读。
- 在 1440×900 桌面端与 390×844 移动端均零控制台报错；所有交互控件支持键盘访问并具备清晰可见的琥珀色聚焦环。
- 不做 SEO 工程：带 [BRAND] 的简洁 title 与 favicon 即可——不添加 meta description、Open Graph、JSON-LD 或 sitemap。
- 站内严禁提及 VibeFather 或任何真实品牌；全部文案均为原创虚构内容且统一存放于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/escape-room-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
