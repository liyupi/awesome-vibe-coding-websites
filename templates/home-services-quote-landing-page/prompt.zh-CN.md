> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 家政服务报价落地页

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为 [BRAND] 构建一个单页获客落地页，这是一家服务于 [CITY] 的 [TRADE] 公司，全天候 24/7 热线为 [PHONE]。页面必须具备真实上门维修落地页的转化效率：随滚动常驻的紧急呼叫顶条、首屏即用的实时估价器（按故障类型、房屋面积与紧急程度动态计算价格区间）、六张标明一口价起步价的服务卡片、带虚构社区列表的服务区邮编查询器、服务保障条、房主评价、四步服务流程以及立即来电收尾表单。全站仅一个页面：`index.html`。全部功能均在浏览器本地运行，不向任何服务器提交数据。

- 受众：晚上九点拿着手机焦急求助的突发故障房主（爆管、锅炉罢工、没热水），以及正在比价的翻新规划业主。年龄偏 35–70 岁，对价格敏感但又迫切需要解决；他们想立刻看到价格区间、打通真人的电话，以及公司持证且就在本地的证明。
- 目标：促成来电咨询与预约上门估价。访客应在十秒内看到紧急电话、到场时效承诺与估价器入口；在两分钟内拿到符合自家情况的价格区间。
- 语气：朴实、干脆、坦诚，像一位靠谱的调度员。多用简短陈述句与具体数字（分钟、金额、年限），不用感叹号，不空喊缺乏细节的「家族经营」套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/barlow (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 搭配 `react-ts` 模板初始化项目。根目录仅设一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不得将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 集成 Tailwind 3.4（tailwindcss + postcss + autoprefixer），`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线键名添加下方设计规范中的所有颜色（`paper`、`mist`、`navy`、`navy-soft`、`ink`、`slate-blue`、`rule`、`orange`、`orange-deep`、`orange-pale`、`good`），并配置 `fontFamily`：`display: ['Barlow Condensed', 'Arial Narrow', 'sans-serif']`、`sans: ['Barlow', 'system-ui', 'sans-serif']`。将默认 `borderRadius.DEFAULT` 设为 `10px`，并扩展 `maxWidth: { container: '1200px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/barlow-condensed/600.css'`、`'@fontsource/barlow-condensed/700.css'`、`'@fontsource/barlow/400.css'` 与 `'@fontsource/barlow/600.css'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件组织：`src/content.ts`（带类型的全部文案、数字、服务项目、价格区间、邮编、社区、评价、流程步骤与常见问题解答）、`src/lib/brand.ts`（`brandSlug` 为将 [BRAND] 转为小写并把非字母数字连续字符替换为 `'-'`，`phoneDigits` 为仅提取 [PHONE] 中的数字用于 `tel:` 链接，`emailDomain` 为去掉连字符的 `brandSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写封装，键名统一以 `brandSlug + ':'` 为前缀）、`src/lib/estimate.ts`（纯函数 `estimate(jobType, homeSize, urgency) → { low, high, minutes }`，依据 `content.ts` 中的价格基准表计算）。
  - 状态管理：`src/store/lead.ts` 使用轻量外部状态源（`useSyncExternalStore`），存储估价器选项 `{ jobType, homeSize, urgency }`、邮编输入与查询结果，以及最终表单提交后保存的线索 `{ name, phone, problem }`，并持久化至 `localStorage` 键 `brandSlug + ':lead'`。
  - `src/components/` 中的组件：`EmergencyBar.tsx`（吸顶）、`Header.tsx`、`MobileMenu.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`、`Hero.tsx`（含估价器卡片）、`Estimator.tsx`（`JobPicker.tsx`、`SizePicker.tsx`、`UrgencyPicker.tsx`、`EstimateResult.tsx`）、`Guarantees.tsx`（`BadgeShape.tsx`）、`Services.tsx`（`ServiceCard.tsx`）、`ZipChecker.tsx`、`AreaMap.tsx`（内联 SVG）、`Reviews.tsx`、`Process.tsx`、`LeadForm.tsx`、`Faq.tsx`。`src/pages/Home.tsx` 组合上述区块及页头页脚。
  - 首次构建前，使用 `curl -L -o` 按「素材」中所列确切文件名将全部图片下载至 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「素材」说明编写 `public/favicon.svg`。`index.html` 配置：`lang="zh-CN"`、`<meta name='theme-color' content='#13293F'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — [CITY][TRADE] · 24/7</title>`。
  - 按「素材」要求在项目根目录创建 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张图片，总体积控制在 10 MB 以内。

## 变量
- [BRAND] — 公司名称（默认值：「澄流管暖维修」）。虚构的上门维修公司名称，用于文字标志、标题标签、页脚、邮箱（`dispatch@` + 去除连字符的 `brandSlug` + `.com`）及 `localStorage` 键名。切勿使用真实连锁或企业名称。
- [TRADE] — 服务工种（默认值：「管道与暖通维修」）。公司主营业务，决定六张服务卡片、估价器故障列表、流程措辞与常见问题。保持相同数量：6 项服务、8 类故障、3 种面积、3 档紧急度。
- [CITY] — 服务城市（默认值：「俄亥俄州哥伦布市」）。公司服务区域，用于页面标题、首屏、区域地图标注与页脚。社区名称与邮编前缀保持虚构感；城市本身可以为真实城市。
- [PHONE] — 联系电话（默认值：「(614) 555-0184」）。采用 555 号段的本地格式 24/7 热线，用于紧急顶条、首屏、行动按钮（由纯数字拼接 `tel:` 链接）与页脚。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/home-services-quote-landing-page（默认保留；删除本行即可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构改写所有标题、段落、标签和配图文案；布局、色彩、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 纸白 Paper `#FFFFFF` — 页面主背景、卡片与估价器面板。
- 浅雾 Mist `#F1F4F8` — 交替区块背景（服务、流程）、输入框填充与选项标签。
- 深海蓝 Navy `#13293F` — 首屏背景、顶栏表面、页脚、紧急条文字及照片叠加层（以 `rgba(19,41,63,x)` 使用）。
- 柔海蓝 Navy Soft `#1D3A57` — 深海蓝底色上的悬停面、估价器已选步骤填充与深色边框。
- 墨色 Ink `#17222E` — 浅色背景上的标题、正文与图标颜色。
- 岩灰蓝 Slate `#5B6B7B` — 次要文本、图注、眉标与禁用态（45% 不透明度）。
- 细线灰 Rule `#DCE2EA` — 1px 细分割线、卡片边框、输入框边框与地图等高线。
- 工程橙 Orange `#E8622A` — 唯一主点缀色：紧急顶条背景、主行动按钮、价格数字、选中标签、焦点轮廓与地图图钉。
- 深橙 Orange Deep `#C94E1D` — 主按钮悬停与按压态。
- 浅橙 Orange Pale `#FBE3D6` — 估价结果面板背景、徽章填充与服务卡片悬停着色。
- 确认绿 Good `#2E7D5B` — 成功状态：邮编覆盖打勾、表单已保存打勾与保障勾选标记。

### 字体排版
- 展示字体（H1、H2、H3、服务名称、价格数字、文字标志、大号电话号码）：Barlow Condensed（OFL），字重 600/700
- 正文与界面字体（正文、眉标、按钮、导航、表单字段、图注与数字，价格和估价启用 `font-variant-numeric: tabular-nums`）：Barlow（OFL），字重 400/600

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号规范：H1 为 `clamp(46px, 7vw, 96px)` Barlow Condensed 700、行高 0.98、大写、字距 0.005em；H2 为 `clamp(34px, 4.4vw, 58px)` Barlow Condensed 700 大写；H3 为 24px Barlow Condensed 700；导语 Barlow 400 18px/1.65；正文 Barlow 400 16px/1.7（最大宽度 64ch）；眉标 Barlow 600 12px 大写、字距 0.16em 岩灰蓝，前方配 24px × 2px 工程橙短线及 12px 间距；图注 Barlow 400 13px 岩灰蓝。按钮：高 54px、左右内边距 28px、Barlow 600 15px 大写、字距 0.08em；主按钮工程橙底配纸白字；次按钮 1px 墨色边框配墨色字（在深海蓝背景上改为 1px 纸白边框配纸白字）；小按钮高 40px。输入框：高 52px、1px 细线灰边框、浅雾填充、16px Barlow，聚焦边框变工程橙。电话链接：Barlow Condensed 700 26px、`tabular-nums`。全局焦点环：2px 工程橙外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签、照片与估价器面板统一 10px。仅药丸标签、徽章与脉动圆点使用 999px。
- 动效：缓动曲线：`--ease-out` 为 `cubic-bezier(0.22, 0.61, 0.36, 1)`，用于显隐与结果更新；`--ease-io` 为 `cubic-bezier(0.65, 0, 0.35, 1)`，用于手风琴与选择器切换。沉稳果断，不轻浮。
- 动效：入场显隐：被 `<Reveal>` 包裹的区块初始状态为 `opacity: 0`、`translateY(16px)`，进入视口 15% 时以 600ms `--ease-out` 归位（Motion `whileInView`，`viewport` 设为 `once`）。同级子元素按 `index` 错开 70ms。
- 动效：紧急顶条：「24/7」旁配一枚工程橙脉动圆点（缩放 1 至 1.3，1400ms 循环，减弱动态下暂停）；顶条本体在页面加载 300ms 后向下 100% 滑入就位。
- 动效：估价器：每次点击选择项，标签在 120ms 内完成填色，同时估价面板数字平滑过渡至新区间——价格在 500ms `--ease-io` 内于新旧值间计数变化，预计耗时徽章淡入淡出切换。切换步骤时面板内容水平滑动 16px，时长 260ms `--ease-io`（`AnimatePresence mode="wait"`）。
- 动效：邮编查询器：提交后先展示代码绘制的 CSS 环形加载器旋转固定 700ms，随后结果卡片上移 12px 浮现——覆盖前缀显示确认绿打勾及「已覆盖 — 所属社区」，未覆盖则显示工程橙「请致电确认」卡片。
- 动效：服务卡片：悬停上浮 4px，价格数字轻微上跳 2px；工程橙色的「起步价」横线宽度由 0 伸展至 24px。
- 动效：服务区域图：滚动进入视口时，服务半径圆圈在 900ms 内沿描边绘制（`stroke-dashoffset` 归零），随后工程车图钉以 100ms 间隔依次弹出，已覆盖邮编圆点淡入。
- 动效：客户评价：卡片悬停上移 8px；星级行在首次进入视口时于 400ms 内从左至右依次点亮为工程橙。
- 动效：顶栏：位于深海蓝首屏上方时背景透明配纸白文字；向下滚动超过 40px 后切换为 96% 不透明度纸白底色、墨色文字、1px 细线灰底边框，并显现小号工程橙「拨打电话」按钮，过渡时长 250ms。紧急顶条始终固定在顶栏之上（两行吸顶堆叠，紧急条居首）。
- 动效：文字链接：`.link-draw` 在悬停与 `focus-visible` 时于 250ms `--ease-out` 内将 1px `currentColor` 下划线宽度由 0% 延展至 100%。
- 动效：`prefers-reduced-motion: reduce` 模式下禁用顶条滑入、脉动点、数字滚动、描边绘制、错峰图钉与布局动画（直接呈静止终态），仅保留颜色与边框悬停变化。需在 `index.css` 中使用 `@media` 并在组件中结合 Motion 的 `useReducedMotion`。
- 图像与视觉：仅使用真实纪实风工地摄影，全部六张均为本模板统一风格拍摄：自然日光、深海蓝与白色主调搭配工程橙工具点缀、整洁的作业现场、细腻颗粒感。画面中不得出现任何人物、人脸或手部，仅拍摄服务车、工具、安装成品、管件与细节。车辆、工具及配件上不得出现可读文字、商标或品牌标识。所有照片均设置 `object-fit: cover` 并套用「素材」中指定的 `object-position`，10px 圆角、无阴影；浅雾背景上的照片加 1px 细线灰描边。照片下方图注使用 Barlow 13px 岩灰蓝。代码绘制元素包括：网站图标、文字标志（纯排印）、虚构保障徽章（简约几何图形——盾牌、圆环、对勾、时钟，绝不模仿任何真实认证机构徽标）、区域地图、选项标签与估价器面板。图标仅使用 `lucide-react`，线宽 1.75。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规则** — 以下所有文案均按默认值撰写（[BRAND] = 澄流管暖维修，[TRADE] = 管道与暖通维修，[CITY] = 俄亥俄州哥伦布市，[PHONE] = (614) 555-0184）。请将所有字符串、数字与列表统一放入 `src/content.ts` 并由组件渲染。若变量值发生变化，请改写全部标题、服务项目、价格区间、故障列表、邮编列表、社区名、评价、流程步骤与常见问题解答，使其对新工种真实可信，同时保持相同结构与数量（6 项服务、8 类估价故障、3 种面积、3 档紧急度、5 个邮编前缀、3 条评价、4 步流程、5 个常见问题）。所有人物、价格、街道与数据均为虚构。全站统一使用的公司信息：地址「2210 Foundry Road, [CITY]」；电话 [PHONE]，24/7 真人接听，无语音转接菜单；应急平均到场时间 47 分钟；12 名技师、6 辆服务车；持证且投保（虚构执照号「OH-88412」）；动工前先报一口价；维修享 2 年质保；夜间、周末与节假日均不收加班附加费；始于 2009 年。已覆盖邮编前缀（虚构社区）：43012 阿什克罗夫特、43054 贝尔伍德、43214 铸造区、43219 磨坊溪、43230 采石场北区。最近可约档期：应急抢修「今日」，上门估价「明日上午 8:00–10:00」。
   布局：不适用
   动效：不适用
2. **紧急呼叫顶条（吸顶）** — 工程橙通栏，位于最高层级（吸附于顶栏上方）。左侧：Lucide `PhoneCall` 16px 图标加「24/7 应急专线 — 真人直接接听」（Barlow 600 14px）。中右侧：脉动圆点加「24/7」徽章、可拨打的 `tel:` 电话链接「[PHONE]」（Barlow Condensed 700 20px 纸白）以及「平均到场：47 分钟」（Barlow 400 13px 85% 纸白）。640px 以下仅居中显示徽章、电话链接与到场提示。
   布局：`position: sticky; top: 0; z-50`，高度 44px，通栏宽度。所有站内链接均为页内锚点（如 `index.html#services`）。
3. **顶部导航栏** — 左侧：文字标志「[BRAND]」（Barlow Condensed 700 22px 大写），下方副行「持证投保 · [CITY]」（Barlow 600 10px 大写、字距 0.2em），链接至 `./index.html`。中间导航（Barlow 600 14px）：「服务项目」→ `#services`、「服务覆盖」→ `#pricing`、「即时估价」→ `#estimate`、「客户评价」→ `#reviews`、「常见问题」→ `#faq`。右侧：小号工程橙按钮「致电 [PHONE]」（`tel:` 链接）以及 820px 以下显示的汉堡按钮（Lucide `Menu` 22px），点击打开 `MobileMenu`：全屏深海蓝抽屉，链接使用 Barlow Condensed 700 28px 大写纸白，底部放拨号按钮，右上角放关闭图标。
   布局：`position: sticky; top: 44px`（紧贴紧急顶条下方），高度 72px，容器对齐，首屏上透明并在滚动 40px 后转为纸白底。移动端菜单覆盖全视口，从右侧 300ms 滑入。
4. **首屏与即时估价器** — 深海蓝背景。左侧（6 列）：眉标（工程橙短线）「[TRADE] · [CITY]」，主标题 H1「水管爆裂？锅炉罢工？*我们已在路上。*」，导语（85% 纸白，最大宽度 520px）：「[BRAND] 全天 24 小时真人接听 [PHONE]——直接对接调度员，不用听语音菜单。动扳手前先给一口价，紧急时刻一小时内技师上门。」三行信任要点配 Lucide 图标（`ShieldCheck`「持证投保，执照号 OH-88412」；`Timer`「平均 47 分钟到场」；`BadgeCheck`「每项维修享 2 年质保」）。深海蓝底次级按钮「查看一口价标准」→ `#pricing`。右侧（5 列，偏移 1 列）：纸白材质的估价器卡片（见下一区块）。首屏底栏汇总一行：「12 名技师 · 6 辆服务车 · 15 年一线经验」（Barlow 600 14px 75% 纸白）。
   布局：顶栏下方上内边距 128px、下内边距 96px。背景铺满照片 `hero-van.webp`（18% 不透明度叠加在深海蓝上，并覆盖 `linear-gradient(180deg, rgba(19,41,63,0.92), rgba(19,41,63,0.96))`）。1024px 以下改为单栏，估价器置于信任要点下方。
5. **即时报价估价器** — 纸白卡片，`id='estimate'`。卡片头部：眉标「即时估价」与 H3「大概需要多少钱？」，配说明「上门前先给你实在区间。三个问题，无需留邮箱。」卡片内含三组步骤选项标签：1）故障类型——2×4 网格共 8 项：「爆管 / 漏水」（应急档）、「下水堵塞」、「热水器故障」、「锅炉 / 暖炉」、「马桶或水龙头」、「暖气片」、「地下室集水泵」、「翻新改造估价」；2）房屋面积——「公寓」、「2,000 平方英尺以内住宅」、「2,000 平方英尺以上住宅」；3）紧急程度——「立即抢修（现在）」、「本周内」、「提前规划」。浅橙结果面板常驻可见并实时更新：「预计费用：$180 – $420」（Barlow Condensed 700 40px 墨色、`tabular-nums`，数值切换时平滑计数），下方显示「常规耗时：上门 60–90 分钟」与「开工前确认最终一口价。」操作按钮：主按钮「预约上门」→ `#lead`（自动携带当前估价结果），次级幽灵按钮「或致电 [PHONE]」（`tel:`）。底部注脚：「基于过去两年 2,400 单实录区间。未获您书面同意前，绝不破墙动工。」
   布局：纸白卡片 10px 圆角配 1px 细线灰边框、32px 内边距。选项标签为浅雾底色、1px 细线灰边框、999px 圆角，选中变为深海蓝底配纸白字，悬停边框变工程橙。结果面板 20px 圆角、24px 内边距。估价算法（基准区间 × 面积系数 `1 / 1.15 / 1.3`，紧急系数 `+60% / +0% / -5%`，按 $10 取整）写入 `src/lib/estimate.ts`，基准区间数据存于 `content.ts`。
6. **服务保障条** — 浅雾色通栏，包含四枚虚构几何徽章（代码绘制 SVG，工程橙图标配浅橙底，绝不使用真实认证标志）：`ShieldCheck`「持证投保」—「州级执照 OH-88412，200 万美元责任险均在有效期内。」；`Receipt`「先报一口价」—「谈定多少钱就付多少钱，绝不按小时跳表加价。」；`Wrench`「2 年书面质保」—「维修部件与人工均享两年书面质保。」；`Clock`「零加班附加费」—「深夜、周末与节假日收费与周二中午完全一致。」
   布局：四等分列，间距 24px，64px 圆形徽章 + Barlow Condensed 700 20px 标题 + 两行 Barlow 14px 正文。768px 以下先转 2×2，窄屏转单栏。
7. **六大服务项目** — 区块 `id='services'`。眉标「主修项目」，主标题 H2「六类常见活，一口价，无套路。」六张服务卡片顶部均配实拍照片，下方含服务名（Barlow Condensed 700 24px）、一句话说明，以及底行「$89 起」（Barlow Condensed 700 24px 工程橙）+「常规耗时：60–90 分钟」（Barlow 13px 岩灰蓝）：1）照片 `tools-flat.webp` —「紧急漏水与爆管」—「水出现在不该出现的地方。我们第一时间关阀、排水并修好管路。」— $129 起；2）照片 `boiler-install.webp` —「锅炉与暖炉维修」—「检修、保养与换新，市面有配件的主流品牌皆可处理。」— $210 起；3）照片 `pipe-work.webp` —「下水疏通与排堵」—「先上内窥镜定位堵点，对症修管不瞎猜。」— $99 起；4）照片 `kitchen-sink.webp` —「厨卫洁具与管路」—「水龙头、马桶、水槽以及墙后暗管一站解决。」— $89 起；5）复用照片 `hero-van.webp` —「热水器检修换新」—「储水式与即热式均可，热水一断当天换装。」— $240 起；6）照片 `technician-belt.webp` —「暖气片与集水泵」—「排气调平与地下室防涝水泵检修，安心过季。」— $150 起。每张卡片配有按钮「获取估价」→ `#estimate`（滚动至估价器并自动预选对应故障类型）。
   布局：纸白背景。3×2 网格（间距 24px），浅雾卡片配 10px 圆角与 1px 细线灰边框；照片比例 4:3，仅上方两角设 10px 圆角。900px 以下转 2 列，640px 以下转 1 列。
8. **邮编查询与服务区域图** — 区块 `id='pricing'`。眉标「出车范围」，H2「覆盖 [CITY] 及周边四十分钟车程。」左侧：邮编查询器——输入框（占位符「输入 5 位邮编」）、提交按钮「查询」；输入已覆盖前缀（43012、43054、43214、43219、43230）时展示确认绿卡片：打勾图标、「已覆盖 — 该片区为「社区名称」。」以及「最近上门估价：明日上午 8:00–10:00。应急抢修：今日可派。」；输入其他 5 位数字时展示工程橙卡片：「不在日常巡回线路上——但请致电 [PHONE]，大都会区大部分区域我们都能跑，电话里直接答复您。」；格式无效则行内提示「请输入五位数字，例如 43214。」右侧：`AreaMap` 内联 SVG——细线灰街道网格、居中工程橙图钉标注「[BRAND] 总部」、工程橙虚线服务半径圆标注「40 分钟」、五个确认绿圆点标注各虚构社区，以及一枚小巧指北针；图注「按实际行车路线计，而非直线距离。」
   布局：浅雾背景。双栏布局：查询器占 5 列，地图占 6 列（偏移 1 列）。地图 SVG `viewBox="0 0 720 520"`，宽度 100%。900px 以下纵向堆叠，查询器居上。
9. **房主真实评价** — 区块 `id='reviews'`。眉标「邻里口碑」，H2「412 条评价中的三条」。三张卡片：1）五星工程橙——「“周日晚上热水器坏了，流了一地水。澄流响了两声就接了，技师第 51 分钟开进院子。动工具前就报清了总价。”」— Dana K.，铸造区 —「紧急更换热水器」；2）五星——「“管道内窥镜查出堵住的是树根，不是玩具（家里俩娃终于洗清冤屈）。一口价结算，收拾得比来之前还干净，质保白纸黑字。”」— Marcus & Jo T.，采石场北区 —「主排水管维修」；3）四星半（代码绘制半星）——「“预约了浴室翻新估价。报价单分了三栏——必须做、建议做、以后再说——这是我从维修公司收到过最实在的一份单子。”」— Priya S.，贝尔伍德 —「翻新改造估价」。
   布局：纸白背景。三等分列，间距 24px，浅雾卡片配 1px 细线灰边框与 28px 内边距；评语 Barlow 400 16px/1.7，署名 Barlow 600 13px 岩灰蓝，服务类型以工程橙高亮。860px 以下纵向堆叠。
10. **四步流程与预约表单** — 区块 `id='lead'`。眉标「上门怎么走」，H2「四个步骤，绝不折腾。」四步流程条：1）`Phone`「您拨打 [PHONE]，真人调度员接听，问清三个问题并锁定时间窗。」2）`ClipboardList`「技师准时上门检测并报出一口价——工具下车前先把账算清。」3）`Wrench`「您认可报价后再动工；换下的旧件装盒给您看，绝不糊弄。」4）`Sparkles`「清理现场、递交书面质保单，最终账单与报价分毫不差。」流程下方搭配右侧纸白卡片上的预约表单：姓名输入框、电话输入框、选填多行文本域「哪里出了状况？」，主按钮「预约上门」，底部注脚「白天 15 分钟内回电。本演示不会发送任何数据，信息仅保存在当前浏览器中。」提交校验（姓名与有效电话必填）通过后，卡片切换为确认绿成功态：圆形勾选图标、「收到，[NAME]。」、「调度员将回电 [PHONE]。如果正在漏水，请直接拨打电话——别等我们回拨。」，若存在已保存的估价记录则一并回显（如「您刚才的估价：$180 – $420，热水器故障，本周内」）。
   布局：深海蓝背景配纸白文字。流程条横向排列四步，以编号工程橙圆点搭配 1px 25% 纸白连线连接。表单占右侧 5 列（偏移 1 列）；输入框为纸白底配深海蓝字。1024px 以下流程条转 2×2，表单移至下方。
11. **常见问题** — 区块 `id='faq'`。眉标「有问必答」，H2「上门常被问到的，这里先说清。」五个手风琴条目：1）「夜间或周末上门会加收费用吗？」—「不会。深夜、周末与节假日一律执行与周二中午相同的一口价标准。看到的报价就是实付金额。」2）「你们是否持证并购买了保险？」—「持有效州级执照 OH-88412 及 200 万美元商业责任险，两个编号印在每张发票与每辆服务车上。」3）「质保具体涵盖哪些范围？」—「维修项目享两年配件与人工书面质保；整机更换享原厂质保期外加我们首年人工质保。」4）「我可以自备配件或洁具吗？」—「可以。我们支持安装客户自备配件；人工质保照常有效，配件质保由原厂商提供。」5）「如果拆开墙体后发现报价需要变动怎么办？」—「立刻停工。我们暂停作业并拍照给您看实际情况，在您认可新报价前绝不继续施工。」
   布局：纸白背景，手风琴条目以 1px 细线灰分隔，问题使用 Barlow Condensed 700 22px 大写，答案 Barlow 16px/1.7（最大宽度 66ch），右侧配 `Plus` 图标。容器最大宽度 780px。
12. **页脚** — 深海蓝背景。四栏布局：1）文字标志「[BRAND]」（Barlow Condensed 700 24px 纸白），下方「[TRADE] · 始于 2009」及「OH-88412 · 200 万美元责任险」；2）「联系我们」：`tel:` 链接「[PHONE]」24/7、`dispatch@` + `emailDomain`、地址「2210 Foundry Road, [CITY]」；3）「服务时间」：「电话热线：24/7 全天候真人接听」/「办公室：周一至周六 7:00–18:00」/「上门估价：本周可约，通常次日上门」；4）「页面导航」：锚点链接 服务项目、服务覆盖、即时估价、客户评价、常见问题。底部 1px 15% 纸白分割线下显示：「© [BRAND]。修得妥帖，报得实在。」以及可选的 [CREDIT]。
   布局：垂直内边距 72px，四等分列，底部文字距分割线 40px。768px 以下转两列，窄屏纵向堆叠。

## 素材
- 图像：为本模板专属制作的摄影图片（可随模板自由分发）。使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/a0691ecf-c44e-4489-a4a2-9d11c6fc7a8c/hero-van.webp → `public/images/hero-van.webp`（首屏 18% 不透明度背景、服务卡片 5；alt：「一辆停在安静住宅街道上的整洁白色维修服务车」）；https://media.vibefather.ai/assets/a0691ecf-c44e-4489-a4a2-9d11c6fc7a8c/tools-flat.webp → `public/images/tools-flat.webp`（服务卡片 1；alt：「整齐排布在工作台上的管道维修工具」）；https://media.vibefather.ai/assets/a0691ecf-c44e-4489-a4a2-9d11c6fc7a8c/boiler-install.webp → `public/images/boiler-install.webp`（服务卡片 2；alt：「安装在整洁设备间墙面上的全新壁挂锅炉」）；https://media.vibefather.ai/assets/a0691ecf-c44e-4489-a4a2-9d11c6fc7a8c/pipe-work.webp → `public/images/pipe-work.webp`（服务卡片 3；alt：「维修完成后整理妥当的铜管接头与阀门」）；https://media.vibefather.ai/assets/a0691ecf-c44e-4489-a4a2-9d11c6fc7a8c/kitchen-sink.webp → `public/images/kitchen-sink.webp`（服务卡片 4；alt：「厨房水槽下方橱柜内崭新的白色 PVC 存水弯与角阀」）；https://media.vibefather.ai/assets/a0691ecf-c44e-4489-a4a2-9d11c6fc7a8c/technician-belt.webp → `public/images/technician-belt.webp`（服务卡片 6；alt：「悬挂在洞洞板墙面上装满工具的技师腰带」）。共计六个文件。
- 图像：在项目根目录编写 `ASSETS.md`，用表格列出路径、来源 URL、作者与许可证——每张照片占一行（来源写「media.vibefather.ai，本模板专属制作」，作者写「VibeFather」，许可证写「随模板分发」），另加 `@fontsource/barlow-condensed`、`@fontsource/barlow`（OFL-1.1）与 `lucide-react`（ISC）三行。绝不可替换为图库网站照片（Unsplash、Pexels、Pixabay）或含人物、人脸与可读商标的图像。
- 图标：仅使用 `lucide-react`：`PhoneCall`、`Phone`、`Menu`、`X`、`Plus`、`Check`、`ShieldCheck`、`BadgeCheck`、`Timer`、`Clock`、`Receipt`、`Wrench`、`Sparkles`、`MapPin`、`Star`、`StarHalf`、`ClipboardList`、`ArrowRight`。线宽 1.75，尺寸 16–24px，继承文本色。手写 `public/favicon.svg`：`viewBox="0 0 32 32"`，32×32 圆角矩形 `rx="7"` 填充 `#E8622A`，内绘纸白（`#FFFFFF`）扳手图形。不设其他 Logo：公司名称始终纯文字排印；保障徽章仅以简洁几何图形（盾牌、圆环、对勾、时钟）绘制，绝不仿造真实认证机构标识。
- 字体：安装 `@fontsource/barlow-condensed` 与 `@fontsource/barlow` 并按「项目配置」在 `src/fonts.ts` 中引入，由 Vite 自动打包 woff2 字体至 `dist/`。
- 图像：代码绘制元素：服务区域图（内联 SVG 街道、半径圆、图钉与社区点）、虚构保障徽章、选项标签、估价结果面板、脉动圆点、星级评分（含半星）与网站图标。不再添加其他位图、插画或在线地图瓦片。

## 禁忌事项
- 无后端、无表单远程提交、不向任何 API 发起请求：估价器、邮编查询与预约表单全部仅在浏览器本地（`localStorage`）完成，绝不向外发送数据，且表单文案须明确告知。
- 本单页内所有站内链接均为页内锚点（`./index.html#services`、`#pricing`、`#estimate`、`#reviews`、`#lead`、`#faq`）以及由 [PHONE] 生成的 `tel:` 链接。
- 全部资源本地自托管：字体经由 Fontsource、图标用 npm 包或内联 SVG、图片下载至 `public/images/`。禁止任何 CDN `<script>` 或 `<link>` 标签、禁止 Google Fonts、禁止统计分析脚本。
- 生产构建须压缩、不生成 source map、不将 `src/` 复制到 `dist/`、仅需 `npm run build` 单条命令，且 `dist/` 体积小于 10 MB。
- 禁用真实公司或连锁品牌名、真实执照号或认证机构名称（徽章仅用虚构几何形状）、在线地图瓦片或嵌入地图，以及出现人脸、手部、人物或车身/工具可读商标的照片。
- 除「始于 2009」外，页面不得出现任何日期或年份；严禁显示当天日期。
- 除可选页脚信用链接外，站点内绝不提及 VibeFather 或任何其他品牌；全部文案均为原创自然流畅的简体中文。
- 全局遵循 `prefers-reduced-motion`：禁用脉动、数字滚动、描边绘制、滑入与错峰图钉动画，仅保留颜色/边框悬停态。
- 页面须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；估价器与邮编查询器支持纯键盘操作，每个交互元素均具备清晰可见的焦点环。
- 文案力求具体扎实：禁止 lorem 占位文、禁止注水废话、禁止无法核实的最高级吹嘘；所有价格、时效与质保条款均出自 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/home-services-quote-landing-page · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
