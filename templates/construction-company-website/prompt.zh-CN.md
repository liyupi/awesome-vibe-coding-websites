> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑公司网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余一切保持不变。

## 简介
为位于 [CITY]、深耕[TRADE]领域 [YEARS] 年的建筑翻新公司 [COMPANY] 打造的单页网站。整体气质须像一家干完活会主动清扫现场的靠谱工程队：包含四项标注起步价的服务、支持分类筛选的六个完工项目画廊、直白实在的安全与资质栏、五步施工流程，以及在浏览器本地确认的报价咨询表单。全站仅设单页 `index.html`，以区块锚点（`#services`、`#work`、`#safety`、`#process`、`#quote`）组织。一切运行于浏览器端，不向任何服务器提交数据。

- 受众：手握翻新预算、却曾听过亲戚家装修踩坑惨痛经历的 35–65 岁屋主。他们看重实打实的完工案例、坦诚的价格参考，以及能实名负责的工地主管。
- 目标：促成报价咨询。访客十秒内即能看到工艺水准与获取报价 CTA；两分钟内便会按项目类型筛选完案例并打开表单。
- 语调：地道施工方口吻：句式简短、数字确凿、自信而不浮夸，再带一句关于工地灰尘的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource-variable/barlow (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录仅设一个 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册设计规范中的所有颜色（`scaffoldwhite`、`mist`、`card`、`blueprint`、`blueprint-deep`、`blueprint-mist`、`ink`、`slate`、`safety`、`safety-deep`、`rule`、`good`），并设置 `fontFamily`: `display: ['Barlow Condensed', 'Arial Narrow', 'sans-serif']`、`sans: ['Barlow Variable', 'system-ui', 'sans-serif']`。将默认 `borderRadius` 设为 `4px`，添加 `maxWidth: { container: '1200px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/barlow-condensed/500.css'`、`'@fontsource/barlow-condensed/600.css'` 与 `'@fontsource-variable/barlow'`；在入口文件中导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（所有文案、服务、项目、步骤、资质、工时与图片路径，均带类型定义）、`src/lib/brand.ts`（`companySlug` 为 [COMPANY] 规范化后的安全标识，或将连续非字母数字字符替换为 `'-'`、`emailDomain` 为去除连字符的 slug 拼上 `'.com'`、`phoneDigits` 用于 `tel:` 链接）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写，键名以 `companySlug + ':'` 为前缀）、`src/lib/gallery.ts`（`applyCategory(projects, key)`）。
  - 状态管理：`src/store/quote.ts` 是一个轻量的外部 Store（`useSyncExternalStore`），保存 `{ type, budget, timeline, name, phone, email, note, sent }` 并持久化到 `localStorage` 键 `companySlug + ':quote'`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`、`BlueprintRule.tsx`（代码绘制的尺寸标尺分隔线）；`Hero.tsx`、`Services.tsx`（`ServiceCard.tsx`）、`Work.tsx`（`FilterChips.tsx`、`ProjectCard.tsx`）、`Safety.tsx`（`CredRow.tsx`）、`Process.tsx`（`StepRow.tsx`）、`CrewNote.tsx`、`QuoteForm.tsx`（`TypeChips.tsx`、`BudgetPills.tsx`、`Sent.tsx`）。由 `src/pages/Home.tsx` 组合呈现。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」下列出的全部图片下载至 `public/images/`。构建过程本身不发起任何网络拉取。
  - 按「素材」要求编写 `public/favicon.svg`。`index.html`：`<meta name='theme-color' content='#F7F8F9'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[COMPANY] — [CITY][TRADE]</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张图片。总体积控制在 10 MB 以内。

## 变量
- [COMPANY] — 公司名称（默认：「洛克父子营造」）。虚构公司名称。用于文字标识、标题、页脚、邮箱（`build@` + 去除连字符的 `companySlug` + `'.com'`）以及 `localStorage` 键名。严禁使用真实企业名称。
- [CITY] — 服务城市（默认：「宾夕法尼亚州匹兹堡」）。公司服务所在城市。用于标题、首屏、项目片区与页脚。城市可真实，街道名须虚构。
- [TRADE] — 主营工种（默认：「住宅翻新与扩建」）。简明陈述核心业务的短语，驱动标题、首张服务卡片及一个项目案例。保持平实直白。
- [YEARS] — 从业年限（默认：「18」）。两位数年限数字，仅用于信任条与首屏眉标。保持在 8–40 之间。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/construction-company-website（默认：yes；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需修改组件即可替换内容。

## 设计规范
### 配色
- 脚手架白 `#F7F8F9` — 全局页面背景色。
- 浅灰雾 `#EDF0F2` — 交替区块背景（服务、流程）、芯片底色、悬停填充。
- 卡片白 `#FFFFFF` — 项目卡片、报价面板、已提交状态面板。
- 蓝图深蓝 `#1F3A5F` — 主色调：标题文字、主按钮、已选芯片、步骤编号、焦点轮廓环。
- 深蓝图 `#162B47` — 悬停与按下态、页脚背景色。
- 蓝图雾 `#E4EAF2` — 已选芯片浅底、图标底托、尺寸刻度。
- 墨灰 `#23272C` — 正文文字、图标颜色。
- 岩灰 `#5B6670` — 次要文字、说明文字、眉标、不可用状态。
- 安全橙 `#F26B21` — 唯一强调色：报价 CTA、起步价、激活态筛选、尺寸数字、聚焦视觉点缀。
- 深安全橙 `#D5560E` — CTA 悬停与按下态。
- 标尺线 `#D9DEE3` — 1px 细线、卡片边框、输入框边框、蓝图网格线。
- 达标绿 `#2F855A` — 资质对勾、已提交对勾、质保说明。

### 排版
- 展示体：H1、H2、服务名、项目名、起步价、文字标识 — Barlow Condensed，扎实利落的工程气质：Barlow Condensed (OFL)，字重 500/600
- 正文与界面：正文、眉标、按钮、表单、说明文字；价格与工期使用等宽数字：Barlow (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶：H1 `clamp(44px, 6.6vw, 84px)` Barlow Condensed 600 大写、行高 0.98；H2 `clamp(30px, 4vw, 50px)` Condensed 600 大写；服务名 Condensed 600 22px；起步价 Condensed 600 24px 安全橙等宽数字；导语 Barlow 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（`max-width 64ch`）；眉标 Barlow 700 12px 大写 `letter-spacing 0.18em` Slate；图注 13px Slate。按钮：高 52px，Barlow 700 14px 大写 `letter-spacing 0.06em`。主按钮：Blueprint 填充、Card 文字。报价 CTA：Safety 填充、Card 文字。次按钮：1px Ink 描边。输入框：高 50px、1px Rule 边框、Card 填充、聚焦 Blueprint 边框。全局焦点环：2px Blueprint 轮廓外扩 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 4px——图纸般的利落转角。仅胶囊标签与筛选芯片使用 999px。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显现与画廊重排；`--ease-io cubic-bezier(0.65, 0, 0.35, 1)` 用于表单切换。沉稳利落、绝不拖泥带水。
- 动效：显现：由 `<Reveal>` 包裹的模块起始为 `opacity 0`、`translateY(12px)`，进入视口 12% 时以 650ms `--ease-out` 落定（Motion `whileInView`，`viewport once`）。同级元素错峰 65ms。
- 动效：首屏：项目照片在 2000ms 内由 `1.03→1.0` 缩放；H1 上浮 14px；眉标下方绘出一条带安全橙刻度数字的尺寸标尺线，仅绘制一次。
- 动效：服务卡片：悬停时一条 2px 蓝图深蓝横线自左向右滑出，同时起步价轻跳上抬 2px。
- 动效：画廊筛选：卡片采用 Motion 布局 `popLayout`（200ms 退出 / 380ms 滑移）；实时计数交叉淡变；空状态显示「该分类暂无项目——作品集每周都在更新。」
- 动效：项目卡片：悬停上浮 3px，分类芯片填充为蓝图深蓝。
- 动效：施工流程：连接线随区块滚动自上而下绘制；步骤编号依序弹跳显现。
- 动效：报价表单：选中芯片时由蓝图雾转为蓝图深蓝填充（150ms）；校验未通过时轻晃 4px 并显示内联提示；提交后以 300ms `--ease-io` 切换为 `Sent` 视图——代码绘制的安全橙「已排单」工单印章以 `-6deg→-2deg` 旋转落印，展示「收到，[NAME]。」「我们将在两个工作日内致电，预约上门踏勘。」，回显所选类型/预算，并附预填原内容的「修改需求」按钮。状态持久化至 `localStorage`。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时于 250ms 内绘出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` — 关闭缩放、绘线、重排与落印；所有元素静态就位；保留颜色与边框悬停状态。在 `index.css` 中使用 CSS `@media`，并在组件中结合 Motion 的 `useReducedMotion`。
- 图像：六张实景摄影均为本模板同风格定制：清澈日光、考究完工工艺与诚实的施工细节——仅呈现无品牌的通用工具与建材，无任何 Logo。工地主管肖像为 AI 生成的虚构人物（腋下夹安全帽、手持图纸）——供真实公司日后替换自家主管照片。照片中无可读文字或标牌。每张照片均采用 `object-fit: cover` 搭配「素材」给定的 `object-position`，4px 圆角，无阴影。图注为 Barlow 13px Slate。代码绘制元素：favicon、尺寸标尺分隔线、工单印章、芯片与筛选圆点。图标仅使用 `lucide-react`，描边宽度 2。

## 页面与区块
### 建筑公司主页（`index.html`）
1. **内容文件与文案规范** — 下方所有文案均基于默认值编写（[COMPANY] = 洛克父子营造，[CITY] = 宾夕法尼亚州匹兹堡，[TRADE] = 住宅翻新与扩建，[YEARS] = 18）。将所有文字与数字存入 `src/content.ts` 并从中渲染。若任意变量值有变，请重写首屏、四项服务、六个项目、安全资质行、五步流程与报价文案，使其契合新公司且真实可信，保持相同结构与数量。所有项目、客户与数字均为虚构；翻新前后说明聚焦工艺本身，不透露真实住址。基础信息：虚构地址「[CITY]锻炉街 2210 号」；电话 `(412) 555-0182`；办公时间周一至周五 7:00–17:00；执业执照「GC-4471（虚构）」；全额投保，200 万美元综合责任险；五人自营工班搭配持证分包商；两年工艺质保。四项服务：「全屋翻新」「厨房、卫浴、地板，以及它们之间的每一面墙」$18,000 起；「住宅扩建」「阳光房、老虎窗，连同全套报建许可一并搞定」$45,000 起；「厨卫改造」「决定房子卖相、也最容易引发夫妻争执的两间房」$12,000 起；「户外与外立面」「露台、门廊、外墙板，以及滴水不漏的屋面」$6,500 起。六个项目（名称 · 分类 · 简注 · 工期）：「松鼠山双山墙扩建」扩建「多出两间卧室、自带回本价值的老虎窗」14 周；「木作匠人的厨房」翻新「径切白橡木、静音五金，拒绝昙花一现的网红款」9 周；「红砖排屋毛坯重塑」翻新「拆至楼板托梁，按更高标准重筑」16 周；「锻炉街露台与凉棚」户外「钢制地脚、抗雪荷载、经得起十人晚宴」3 周；「旧门廊改建阳光房」扩建「四季宜居，顺带平息了一场关于天窗的争论」7 周；「卫浴管路重排」翻新「移位立管，同时完整守住瓷砖对缝线」5 周。四行安全与资质：「持证上岗与全额投保」「GC-4471（虚构）、200 万美元责任险，可随时查验保单」Good；「现场安全管理」「全员受过规范安全培训（通用），所有室内施工均设防尘隔离」Good；「工地日清」「每日收工清扫见底，磁力滚筒清扫残钉」Good；「两年工艺质保」「白纸黑字写进每份完工结算单」Good。五步流程：1「上门踏勘与估算」「实地量尺、倾听诉求，在正式报价前先给清价格区间」；2「施工范围与合同」「一页纸写明所有数字，条条可按合同追责」；3「报建许可与排期」「许可我们跑、工序我们排，你拿到一份清晰工期日历」；4「施工推进」「每日手机推送现场进度照，每周现场巡检核对」；5「收尾清单与保洁」「交付标准高过图纸，否则绝不收工」。
   布局：无
   动效：无
2. **页眉** — 左侧：文字标识「[COMPANY]」（Condensed 600 20px 大写），下方小字「[TRADE] · [CITY]」（10px 大写 Slate），链接至 `./index.html`。右侧导航（Barlow 600 13px 大写）：「服务」→ `#services`、「工程案例」→ `#work`、「安全资质」→ `#safety`、「施工流程」→ `#process`；以及一枚安全橙按钮「获取报价」→ `#quote`。780px 以下：仅保留文字标识与报价按钮。
   布局：顶部吸顶，高 70px，Scaffold White/95% 背景模糊，底部 Rule 细线。
3. **首屏** — 双列布局。左侧：眉标「深耕 [YEARS] 年 · [CITY]」；H1「造得扎实。」/「*收得干净。*」导语（`max-width 500px`）：「[COMPANY] 专注[TRADE]，五人自营工班、每日照片同步、每晚清扫如初——一口价书面合同，按交到你手上的日历准时完工。」主按钮「获取报价」→ `#quote`，次按钮「浏览工程案例」→ `#work`；信任行：「书面一口价」；「两年工艺质保」；「每日进度实拍」。右侧：`work-kitchen.webp`（4:3），配图注「木作匠人的厨房，第 9 周」。
   布局：Scaffold White 背景，顶部内边距 104px；左侧占 6 列，右侧占 5 列偏移 1 列。
4. **服务项目** — 区块 `id='services'`。眉标「承建范围」，H2「四大工种，一支工班。」四张 `ServiceCard`（图标、名称、简介、起步价）：呈现服务清单。说明文字：「每个起步价都是实在起点，上门踏勘后精准核定——绝不玩低价钓鱼。」
   布局：Mist 背景。2x2 网格，间距 20px；卡片采用 Card 白底与 Rule 边框；起步价以安全橙 Condensed 字体呈现。
5. **工程案例** — 区块 `id='work'`。眉标「近期完工」，H2「六个实景项目，按类直查。」`FilterChips`（全部 · 翻新 · 扩建 · 户外）配实时计数；六张 `ProjectCard`（4:3 照片、Condensed 名称、简注、工期胶囊）：呈现作品清单，筛选时平滑重排。收尾说明：「保护业主隐私不公开门牌，上门踏勘时乐意提供过往客户口碑回访。」
   布局：Scaffold White 背景。3x2 网格，间距 20px（900px 以下为 2 列）；工期标签为蓝图雾胶囊。
6. **安全资质与团队寄语** — 区块 `id='safety'`。眉标「持证、投保、整洁」，H2「把乏味的基本功做到位。」四行带达标绿对勾的 `CredRow`：呈现资质清单。身旁为 `CrewNote`：`lead-ray.webp` 肖像（3:4，蓝图雾画框），图注「雷·洛克，工地主管 — 虚构建造师」，寄语：「上面你看到的每一项工程都由雷亲自带班。见面时不妨问问他那座扛过四个严冬和一场毕业派对的木露台（示例故事）。」下方信任条：「[YEARS] 年经验 · 约 300 项工程（示例） · 两年工艺质保」。
   布局：Mist 背景。资质行占 7 列以细线分隔；团队寄语占 4 列偏移 1 列，肖像居上；信任条上下以细线收束。
7. **施工流程与报价表单** — 区块 `id='process'`。眉标「合作方式」，H2「清晰五步，全程透明。」五行带绘制连接线的 `StepRow`。区块 `id='quote'`。眉标「获取报价」，H2「说说你的改造计划。」Card 面板上的 `QuoteForm`：`TypeChips`（四项服务）；`BudgetPills`（`$15k 以下` / `$15–50k` / `$50–100k` / `$100k 以上`）；工期下拉选择（`尽快动工` / `本季启动` / `提前规划`）；姓名 + 电话 + 邮箱；说明文本框（占位提示「哪间房、什么痛点、灵感图链接——写什么都行。」）；安全橙主按钮「提交报价需求」，下方注脚「仅保存于本浏览器——真实站点将发信至办公室，此处不会发送任何数据。」`Sent` 状态：「已排单」安全橙印章、「收到，[NAME]。」「我们将在两个工作日内致电，预约上门踏勘。」、类型与预算回显，以及预填原数据的「修改需求」按钮，持久化至 `localStorage`。页脚（深蓝图底、骨白字）：文字标识、「[TRADE] · [CITY] · [YEARS] 年」、「锻炉街 2210 号」、`(412) 555-0182` `tel:`、`build@` + `emailDomain`；底行「© [COMPANY]。页面数字为示例数据；工地灰尘笑话绝无虚言。」
   布局：流程区 `max-width 760px`；报价面板 `max-width 640px`；页脚三段式横排配底行。

## 素材
- 图片：专为本设计定制的模板摄影（可随模板自由再分发）。使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/be395f9c-fe2c-45e3-ab70-797207f645fb/work-kitchen.webp → `public/images/work-kitchen.webp`（首屏、厨房项目卡片；alt「完工的匠心厨房，配白橡木橱柜与石材台面」）；https://media.vibefather.ai/assets/be395f9c-fe2c-45e3-ab70-797207f645fb/work-dormer.webp → `public/images/work-dormer.webp`（扩建项目卡片；alt「红砖住宅屋顶新建的老虎窗山墙」）；https://media.vibefather.ai/assets/be395f9c-fe2c-45e3-ab70-797207f645fb/work-gut.webp → `public/images/work-gut.webp`（翻新项目卡片；alt「拆至结构层并立起全新木框架的排屋室内」）；https://media.vibefather.ai/assets/be395f9c-fe2c-45e3-ab70-797207f645fb/work-deck.webp → `public/images/work-deck.webp`（户外项目卡片；alt「暮色下带凉棚的钢制地脚雪松木露台」）；https://media.vibefather.ai/assets/be395f9c-fe2c-45e3-ab70-797207f645fb/work-bath.webp → `public/images/work-bath.webp`（翻新项目卡片；alt「重排管路后铺设地铁砖与黄铜五金的卫浴间」）；https://media.vibefather.ai/assets/be395f9c-fe2c-45e3-ab70-797207f645fb/lead-ray.webp → `public/images/lead-ray.webp`（团队寄语；alt「腋下夹着安全帽的虚构建造师雷·洛克」）。共计六个文件。
- 图片：在项目根目录编写 `ASSETS.md`，以表格列出：路径、来源 URL、作者、许可协议——每张照片占一行（来源「media.vibefather.ai, made for this template」，作者「VibeFather」，许可「Distributed with the template」），另列 `@fontsource/barlow-condensed` 与 `@fontsource-variable/barlow` (OFL-1.1) 及 `lucide-react` (ISC)。工地主管肖像遵循人像规范，为 AI 生成的虚构人物；工具与材料保持通用无品牌；无可读标牌。
- 图标：仅使用 `lucide-react`：`Hammer`、`Home`、`ChefHat`、`Layers`、`FileCheck`、`ShieldCheck`、`Camera`、`Broom`、`Check`、`Plus`。描边宽度 2，尺寸 16–24px，继承文字颜色。尺寸标尺分隔线、「已排单」印章、芯片与 favicon 均由 SVG 绘制。`public/favicon.svg`：`viewBox 0 0 32 32`，一个 `32x32` 填充 `#1F3A5F` 的正方形，内含安全橙 (`#F26B21`) 山墙屋顶轮廓线及 Card (`#FFFFFF`) 色尺寸刻度。不设其他 Logo：公司名称始终以文字排版呈现。
- 字体：按配置说明安装 `@fontsource/barlow-condensed` 与 `@fontsource-variable/barlow`，并在 `src/fonts.ts` 中导入。Vite 会将 woff2 字体打包至 `dist/`。
- 图片：代码绘制元素：带安全橙刻度的尺寸标尺分隔线、工单印章、芯片、筛选圆点与 favicon。除上述六张照片外不添加任何位图；无插画；无地图瓦片。

## 禁忌事项
- 无后端、无表单提交、无任何 API `fetch` 请求：报价需求仅保存在浏览器本地（`localStorage`）并明确说明；`tel:` 链接由电话数字拼接而成。
- 本单页中的所有站内链接均为锚点（`./index.html#services`、`#work`、`#safety`、`#process`、`#quote`）及页脚 `mailto`。
- 严禁出现真实公司、客户、住址或项目地点；执照与保险仅作通用描述并配虚构编号；严禁使用 OSHA 或任何认证机构 Logo——仅以对勾与文字呈现。
- 全部资源自托管：字体通过 Fontsource 引入，图标通过 npm 包或内联 SVG 实现，图片下载至 `public/images/`。严禁任何 CDN `<script>` 或 `<link>` 标签、无 Google Fonts、无统计代码。
- 生产构建：代码压缩、无 source map、不将 `src/` 复制到 `dist/`、单条命令 `npm run build`、`dist/` 产物控制在 10 MB 以内。
- 工地主管肖像为 AI 生成的虚构人物，并非任何现实个人；其他照片中不出现人物；工具、材料或工程车上不得出现可读文字、标牌或品牌标志。
- 除「深耕 [YEARS] 年」外，全站不出现任何日期或年份；项目仅标注施工周数，绝不写日期；页面从不展示「今天」的日期。
- 除页脚可选的署名链接外，站内绝不提及 VibeFather 或任何其他品牌；全部文案均为地道虚构简体中文。
- 遵循 `prefers-reduced-motion`：关闭缩放、绘线、重排与落印；元素保持静态；保留色彩与边框悬停状态。
- 页面必须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行；芯片、下拉选择与表单均支持纯键盘操作并具备清晰的焦点环。
- 文案保持施工方般的直白实在：无 lorem 占位文、无「梦想空间」类空洞套话；每一项价格、工期周数与资质均集中存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/construction-company-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请下架：https://vibefather.ai/takedown
