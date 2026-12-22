> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创业公司等候名单落地页

请严格按照以下说明构建此网站。用你自己的值替换 [VARIABLES]；其余内容全部保持不变。

## 简介
为 [BRAND] 打造一个单页候补名单（Waitlist）落地页——一款提供 [WHAT]、计划于 [LAUNCH] 上线、当前已有 [WAITLIST] 人排队的早期产品（示例数字）。页面需带行内校验的邮箱登记表单，提交后在浏览器端展示排队位次、可一键复制的专属邀请链接以及一排分享按钮，每次复制或分享都能肉眼可见地让排队位次前移——并坦诚说明这是仅存在当前浏览器里的演示机制。下方依次排布：三张核心价值卡片、一条内测用户评价及精简数据条、五条常见问题解答与页脚。单页结构：`index.html`。不向任何服务器提交数据。

- 目标受众：每个月要看四十个新品发布页、却只会登记其中三个的开发者和早期尝鲜者。他们扫一眼主标题、瞄一下排队人数看热度，并希望用一句实在话讲清邀请插队规则。
- 核心目标：收集邮箱并促成至少一次分享。10 秒内访客就能明白产品做什么、队伍在往前走；1 分钟内完成登记并复制专属邀请链接。
- 语气风格：冷幽默而笃定，像一份很有个性的 README 文档。短句利落、每屏点缀一句冷笑话、零感叹号、绝不用“颠覆性”之类套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/archivo (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅有一个 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS（`tailwindcss` + `postcss` + `autoprefixer`）使用 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将“设计规范”下的全部颜色以短横线键添加到 `theme.extend.colors`（`void-black`、`coal`、`graphite`、`bone`、`ash`、`lime`、`lime-deep`、`hairline`），并设置 `fontFamily`：`display: ['Archivo Variable', 'system-ui', 'sans-serif']`，`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `4px`，并添加 `maxWidth: { container: '1040px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/archivo'`、`'@fontsource/ibm-plex-mono/400.css'` 与 `'@fontsource/ibm-plex-mono/500.css'`；在入口文件中导入 `src/fonts.ts` 和 `src/index.css`。
  - 文件结构：`src/content.ts`（所有文案、数字、亮点、统计项、FAQ 回答和邀请分享文案，均带类型定义）、`src/lib/brand.ts`（`brandSlug` = 将 [BRAND] 转为小写并将连续非字母数字字符替换为 `'-'`，`emailDomain` = 去掉连字符的 `brandSlug` + `'.com'`）、`src/lib/storage.ts`（用 `try/catch` 包裹的安全 `localStorage` 读写，键名以 `brandSlug + ':'` 为前缀）、`src/lib/queue.ts`（`seededPosition(email)` → 根据邮箱哈希生成稳定的四位伪随机排队号；`referralUrl()` → `location.href + '?ref='` + 基于同一哈希派生的稳定 6 位邀请码；`bumps(from, n)` 用于模拟排队前移）。
  - 状态管理：`src/store/waitlist.ts` 是一个轻量级外部 store（`useSyncExternalStore`），保存 `{ email, position, referrals }` 与 `joined` 标志，持久化至 `localStorage` 键 `brandSlug + ':spot'`。当 `location.search` 中带有 `?ref=<code>` 时，页面加载即展示一条轻巧的「通过好友邀请进入——您已自动提前 3 位」横幅（依然仅存在于访客本地浏览器状态）。
  - `src/components/` 中的组件：`Header.tsx`、`DotField.tsx`（Canvas 粒子背景）、`Hero.tsx`（含行内校验的 `EmailCapture.tsx`、`TrustLine.tsx`）、`SpotCard.tsx`（`PositionFigure.tsx`、带复制按钮的 `ReferralBox.tsx`、`ShareRow.tsx`）、`Benefits.tsx`、`Proof.tsx`（`Quote.tsx`、`StatsRow.tsx`）、`Faq.tsx`、`Footer.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）。由 `src/pages/Home.tsx` 组合。
  - 按“素材”说明创建 `public/favicon.svg`。`index.html` 配置：`lang="en"`、`<meta name='theme-color' content='#0B0C10'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — 加入候补名单</title>`。
  - 按“素材”说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 中包含 `index.html`、带哈希的 JS/CSS、woff2 字体与 `favicon.svg`。总体积控制在 5 MB 以内——不含任何图片。

## 变量
- [BRAND] — 产品名称（默认值：“并肩工坊”）。虚构产品名。用于文字标识、页面标题、页脚、邮箱（`hello@` + 去除连字符的 `brandSlug` + `.com`）和 `localStorage` 键名。切勿使用真实产品或创业公司名。
- [WHAT] — 产品定位（默认值：“面向独立开发者的结对编程时段”）。概括产品品类的简短短语。驱动主标题副行、三张优势卡及两条 FAQ。保持具体简短。
- [LAUNCH] — 上线窗口（默认值：“今年冬季”）。仅使用季节性短语，绝不写具体截止日期（如“今年冬季”“今年春季”）。用于首屏副标、排队确认卡及一条 FAQ。
- [WAITLIST] — 排队人数（默认值：“2,417”）。带千分位逗号的示例排队人数，展示于首屏副标与数据条中。须明示为示例数字（FAQ 中也会坦诚说明）；建议保持在 800–9,999 之间。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/startup-waitlist-landing-page（默认值：yes；删除此行即可移除）

「页面与区块」下的文案按默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、语气和结构。布局、配色、字体与动效保持如下规范不变。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 配色
- 虚空黑 `#0B0C10` — 页面主背景、页脚、排队位次卡片底色。
- 炭黑 `#12141A` — 优势卡片、FAQ 卡片、邮箱输入框底色、标签芯片。
- 石墨灰 `#1B1E26` — 悬停表面、输入框聚焦底色、分享行按钮。
- 骨白 `#EDEEF0` — 主文字色：标题、正文、卡片标题。
- 灰烬 `#8B909C` — 辅助文字、图注、眉标、信任提示行。
- 荧光酸橙 `#C6F432` — 唯一强调色：加入按钮、排队位次数字、邀请链接、焦点环、Canvas 高亮点阵、统计数字。
- 深酸橙 `#A8D226` — 按钮悬停、位次跳动微亮、选中状态。
- 细线灰 `#262A33` — 1px 细分割线、卡片边框、输入框边框、分隔线。

### 字体排版
- 展示标题：H1、H2、优势标题、品牌文字标识——厚重宽字距的 Archivo：Archivo (OFL)，字重 700/800
- 数字与链接：排队位次、邀请 URL、数据条、大写眉标：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距：以 8px 为基准单位。容器最大宽度 1040px，居中对齐，两侧内边距桌面端 48px、平板端 32px、640px 以下 20px。单列纵深漏斗流（候补页是转化漏斗，而非宣传画册）。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 为 `clamp(52px, 9vw, 120px)` Archivo 800、行高 0.94、字距 -0.03em、全大写；H2 为 `clamp(28px, 4vw, 44px)` Archivo 800 全大写、字距 -0.02em；优势卡标题 19px Archivo 700；导语 18px / 1.6 骨白 80% 不透明度；正文 16px / 1.7（最大行宽 60ch）；眉标 IBM Plex Mono 500 12px 全大写、字距 0.2em 灰烬；图注 IBM Plex Mono 400 13px 灰烬。排队位次数字为 IBM Plex Mono 500 `clamp(72px, 14vw, 160px)` 荧光酸橙、`tabular-nums`。按钮：高度 54px，Archivo 700 15px 全大写、字距 0.06em。加入按钮：荧光酸橙填充、虚空黑文字。次按钮/分享按钮：炭黑底配 1px 细线灰边框、骨白文字、悬停转石墨灰。输入框：高度 54px，炭黑填充、1px 细线灰边框、16px IBM Plex Mono、聚焦时边框变荧光酸橙。全局焦点环：2px 荧光酸橙轮廓线，偏移 3px。
- 圆角：卡片、按钮、输入框与排队位次卡统一 4px——自带冷冽上线锐度。除受邀横幅外全站不用胶囊圆角。
- 动效：缓动曲线：`--ease-out` 为 `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显现与位次计数；`--ease-io` 为 `cubic-bezier(0.65, 0, 0.35, 1)` 用于排队卡切换与 FAQ 展开。利落干脆，绝不卖萌。
- 动效：`DotField`：约 140 颗点的 Canvas 画布按缓慢二维噪点漂移；靠近光标的点向荧光酸橙提亮并轻柔排斥。以 60fps `rAF` 循环驱动，标签页隐藏时自动暂停；在 `prefers-reduced-motion` 下渲染静态一帧。点阵绝不干扰阅读（画布最高 40% 不透明度，文字区域叠盖虚空黑径向渐变）。
- 动效：H1：词语从 `translateY(28px)` 与 `opacity: 0` 以 90ms 交错、600ms `--ease-out` 升起；句末的荧光酸橙句点在主标题落位后像终端光标一样闪烁一次（180ms 透明度切换，仅一次）。
- 动效：邮箱表单：校验失败时输入框轻晃 4px 一次，并以荧光酸橙色显示行内提示（不用红色——配色表中没有红色）；提交后按钮文案切换为「正在排号…」持续 600ms，随后首屏表单区在 300ms `--ease-io` 内滑动切换为 `SpotCard`。
- 动效：`SpotCard`：排队位次在 900ms `--ease-io` 内从稍高几位向下递减落定至最终号段（像机械计数器落稳，而非老虎机乱转）；每次复制或分享邀请链接，位次通过 240ms 快速计数肉眼可见地前移 3 位并伴随荧光酸橙微闪；复制框按钮文案切换为「已复制 ✓」持续 1400ms。
- 动效：优势卡片：按 90ms 交错上浮 6px 显现；图标在首次入视口时执行一次描边绘制（`stroke-dashoffset`）。
- 动效：数据条：统计数字在入视口时向上计数一次（700ms），随后静止；「（示例数据）」标注不做动画。
- 动效：FAQ 手风琴：高度 0 到 auto、透明度 0 到 1，耗时 260ms `--ease-io`；加号图标旋转 45 度变为关闭叉号。
- 动效：受邀横幅（存在 `?ref=` 时）：页面加载时从顶栏下方滑出一次，支持手动关闭。
- 动效：链接：`.link-draw` 在悬停和 `focus-visible` 时用 250ms 生长出 1px 荧光酸橙下划线。
- 动效：`prefers-reduced-motion: reduce` —— `DotField` 静态单帧、禁用数字跳动（直接显示终值）、禁用抖动与交错显现；保留颜色与边框悬停变化。在 `index.css` 中使用 CSS `@media`，并在组件中结合 Motion 的 `useReducedMotion`。
- 视觉与图像：无摄影图、无图库素材、无外部图片——全部元素由代码绘制。`DotField` Canvas 背景是唯一的环境视觉；优势图标用 Lucide；排队“进度条”是一条纤细的 SVG 进度尺；分享图标采用通用 Lucide 图标（`Link2`、`Mail`、`MessageCircle`）——绝不使用真实社交平台 Logo。全页叠加极轻的 CSS 颗粒纹理（3% 不透明度的重复径向渐变）防止纯黑背景色阶断层。图标仅用 `lucide-react`，描边宽度 2。

## 页面与区块
### 候补名单（`index.html`）
1. **内容文件与文案规范** — 以下全部文案基于默认值撰写（[BRAND] = 并肩工坊，[WHAT] = 面向独立开发者的结对编程时段，[LAUNCH] = 今年冬季，[WAITLIST] = 2,417）。将每个字符串和数字都放入 `src/content.ts` 中渲染。若任意变量值改变，需重写主标题、优势条目、用户评语、数据与 FAQ 回答，使其贴合新产品且真实可信，同时保持相同的结构与数量（3 项优势、3 组数据、1 条评语、5 条 FAQ）。全部数据均为示例数据，且页面须在数据条处明确注明一次。产品设定：先开启内测，已有 [WAITLIST] 人排队（示例）；每完成一次有效分享前移 3 位（本地演示机制）；邮箱仅用于发邀请函，只发一次、绝不倒卖；据说是由一位开发者和一只狗联手打造。
   布局：n/a
   动效：n/a
2. **顶部导航栏** — 左侧：品牌文字标识「[BRAND]」（Archivo 800 18px 全大写、字距 0.04em）紧跟一颗 6px 荧光酸橙小方点，链接至 `./index.html`。右侧：「为什么」→ `#why`、「常见问题」→ `#faq`，以及克制的 `hello@` + `emailDomain` 邮件链接。顶栏下方预留受邀横幅槽位：当 URL 带有 `?ref=<code>` 时展示「通过邀请而来——您已直接提前 3 位。」，右侧配 X 关闭按钮。
   布局：顶部吸顶，高 68px，80% 虚空黑配毛玻璃模糊与细线灰底边，对齐主容器。
3. **带邮箱登记的首屏** — `DotField` Canvas 铺满整个首屏底层。居中纵向排布：等宽眉标「候补名单 — 已有 [WAITLIST] 人排队（示例）」；两行 H1 主标题：「独自写代码，」/「*这一次，有人并肩。*」（后半句核心词采用荧光酸橙斜体）；18px 80% 骨白副行（最大宽度 540px）：「[BRAND] 提供 [WHAT]——为你匹配一位合拍搭档，共享一小时深度专注，[LAUNCH] 开启。加入排队，我们只给你发一封通知。」`EmailCapture` 表单：一个输入框（占位符 `you@work.dev`）与荧光酸橙「加入排队」按钮并排（560px 以下全宽纵向堆叠）；行内校验提示（「这个邮箱看起来还没写完——再检查一下？」）；表单下方为 12px 灰烬等宽 `TrustLine`：「零垃圾邮件 · 无需绑卡 · 一封邀请函，随后归于安静」。提交前表单下方附等宽小字：「排队位次仅保存在当前浏览器——这就是本演示页面的全部机关。」
   布局：虚空黑背景，顶栏下方上内边距 160px、下内边距 96px，最小高度 `88svh`。Canvas 绝对定位 `inset-0`、最高 40% 不透明度；中偏左叠盖虚空黑径向渐变保证文字清晰。表单最大宽度 620px。
4. **排队位次卡（提交后显示）** — 提交登记后替换原表单区域。炭黑底配 1px 荧光酸橙边框：眉标「已入队列 — 示例排队」；大号 `PositionFigure`「#2,418」从高位递减落定（根据邮箱哈希生成；若带邀请参数则直接提前 3 位）；等宽灰烬附行「位列 [LAUNCH] 内测邀请队列」；`ReferralBox` 展示 14px 等宽邀请 URL 与一键复制按钮；`ShareRow` 提供三个通用分享按钮（`Link2`「复制链接」、`Mail`「发邮件给朋友」拉起正文含链接的 `mailto:`、`MessageCircle`「随处分享」复制并轻提示）；12px 灰烬等宽机制说明：「每次分享可提前 3 位——在本演示中即时生效且仅存本地。真正的排队系统正在加班赶工。」底部配轻巧文字按钮「不是本人？退出排队」用于清空本地状态。
   布局：与原表单等宽；切换动画 300ms `--ease-io`。超大位次数字占据视觉中心；下方进度尺按 `(WAITLIST − position)/WAITLIST` 比例以荧光酸橙填充。
5. **核心优势** — 区块 `id='why'`。眉标「为什么要等」，H2 标题「三个实在的理由。」三张炭黑卡片配 1px 细线灰边框：1）`Users` 图标 ——「一位搭档，而非围观观众」——「一位匹配的开发者，一小时深度专注，没有直播弹幕，也不需要表演写代码。」2）`CalendarClock` 图标 ——「尊重心流的时段安排」——「结对时段精准嵌入你日程里的真实空档；匹配器分得清下午两点犯困和上午十点状态爆棚。」3）`Timer` 图标 ——「一小时结束前交付点什么」——「每场结束都会留下一个可运行演示、一段 diff，或者一个足够有说服力的翻车复盘。」
   布局：延续虚空黑背景。三列排布、间距 20px；卡片内边距 24px；图标 24px 荧光酸橙；标题 Archivo 700 19px；正文 14.5px / 1.65 骨白 80%。860px 以下纵向堆叠。
6. **用户证言与数据** — 单条居中引用块：「“内测两场就把我三月烂尾的副项目彻底打通了。系统给我配的搭档，正好踩过一模一样的坑，还不止一次。”」——「Rin，114 号内测用户」（等宽字体）。下方 `StatsRow` 以等宽荧光酸橙数字配灰烬标签，加一条示例声明：「1,400+ 结对场次 · 27 分钟匹配中位数 · 4.9/5 场次评分（示例数据）」。
   布局：全宽炭黑区块，上下各配 1px 细线灰边框；引文最大宽度 720px，22px Archivo 700 / 1.45；数据条各项间距 40px，移动端自动换行。
7. **常见问题** — 区块 `id='faq'`。眉标「常见疑问」，H2 标题「五个回答，绝不打太极。」五条手风琴问答：1）「什么时候上线？」——「内测将于 [LAUNCH] 启动；按排队顺序发放资格，受邀分享者优先。等匹配体验稳到甚至显得有点平淡时，公测版就会开放——这绝对是句夸奖。」2）「邀请提前排位到底怎么算？」——「在这个演示页面里：点一下就在你浏览器里立刻前移。真正上线后：每带来一位有效分享即可前进三位；我们能校验链接，但校验不了气场。」3）「以后怎么收费？」——「内测期间免费。正式版上线后采用比你每月咖啡钱还便宜的固定月费——在你输入任何银行卡之前就会清清楚楚写在页面上。」4）「我会和谁匹配到一起？」——「同一时段预约、且技术栈大致相近的开发者。接受前你会看到对方简介；遇上不合拍的组合，你损失的不过是一次点击。」5）「我的邮箱安全吗？」——「它只会被使用一次，就是发邀请函那一次，绝不出售、共享或所谓『匿名化处理』。退订只需一键，而且真的管用。」
   布局：虚空黑背景，各行置于带 1px 细线灰边框的炭黑容器内；问题 Archivo 700 16px，回答 15px / 1.7 骨白 85%（最大行宽 64ch），右侧放 `Plus` 图标。容器最大宽度 720px。
8. **页脚** — 炭黑区块：左侧为带荧光酸橙方点的「[BRAND]」文字标识及一行「— [WHAT]。」（14px 灰烬）；右侧为 `hello@` + `emailDomain` 以及「候补守则：每个浏览器占一个位，每场结对留一份善意。」（12px 等宽）。细线灰分割线下方底行：「© [BRAND]。数据虽为示例，心意货真价实。」
   布局：上下内边距 48px，左右两栏排布，底行位于细分割线下方 24px；640px 以下纵向堆叠。

## 素材
- 图标：仅使用 `lucide-react`：`Users`、`CalendarClock`、`Timer`、`Plus`、`X`、`Copy`、`Check`、`Link2`、`Mail`、`MessageCircle`、`ArrowRight`。描边宽度 2，尺寸 16–24px，颜色继承父级。分享按钮仅用通用 Lucide 图标——绝不使用真实社交平台标志。手写 `public/favicon.svg`：`viewBox="0 0 32 32"`，32x32 圆角 `rx="5"` 矩形，填充 `#0B0C10` 配 1px `#C6F432` 边框，内绘荧光酸橙终端提示符（两条荧光酸橙折线构成的 `>` 与一个块状光标）。不再添加其他 Logo，产品名称始终以纯文字排印。
- 图像：全站仅代码绘制——无照片、无图库、无外部图片。`DotField` Canvas 背景、排队进度尺、颗粒叠层（3% 不透明度重复径向渐变）、全部按钮及 favicon 均通过 SVG/CSS/Canvas 实现。编写 `ASSETS.md` 列出 `lucide-react`（ISC）、`@fontsource-variable/archivo` 与 `@fontsource/ibm-plex-mono`（OFL-1.1），并注明「无图像文件素材；全部视觉由代码绘制。」
- 字体：按“项目配置”安装 `@fontsource-variable/archivo` 和 `@fontsource/ibm-plex-mono`，并在 `src/fonts.ts` 中导入。Vite 会自动将 woff2 字体打包进 `dist/`。

## 禁忌事项
- 无后端、无表单提交、不向任何 API 发起 fetch：邮箱、排队位次、邀请次数与受邀横幅状态仅存在于浏览器本地（`localStorage` + URL 查询参数）；排队位次卡明确说明演示机制。
- 全部资源自托管：字体通过 Fontsource 引入，图标通过 npm 包或内联 SVG。禁止任何 CDN `<script>` 或 `<link>` 标签、禁止 Google Fonts、禁止统计分析脚本。
- 生产构建规范：代码压缩、不生成 source map、不将 `src/` 复制进 `dist/`、仅需单条 `npm run build` 命令完成构建，`dist/` 输出体积控制在 5 MB 以内。
- 不出现真实创业公司或产品名称；任何位置不出现真实社交平台图标或品牌徽标；每个展示示例数字的区块至少标注一次「（示例）」或「（示例数据）」。
- 站内任何位置不得出现具体日期或年份；上线窗口仅用季节性短语；页面绝不显示当天日期。
- 除可选的页脚致谢链接外，站点内部绝不提及 VibeFather 或任何其他品牌；全部文案均为虚构原创内容。
- 全局尊重 `prefers-reduced-motion`：`DotField` 渲染静态单帧、数字直接展示终值、禁用抖动与交错显现；保留颜色与边框悬停状态。
- 页面须在 1440x900 桌面端与 390x844 移动端以零控制台报错稳定运行；表单、复制按钮、分享行与手风琴均支持纯键盘操作，且每个交互元素具备清晰可见的焦点环。
- 文案具体克制：禁用 lorem 占位符，禁用「颠覆性」等空洞夸饰；所有数字均集中存放在 `src/content.ts` 中并附带示例标注。

---
— Prompt by VibeFather · https://vibefather.ai/t/startup-waitlist-landing-page · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可）· 下架申诉：https://vibefather.ai/takedown
