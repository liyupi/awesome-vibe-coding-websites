> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 网络研讨会报名页

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
打造一个旨在满额招生的单页直播活动报名站：「[TITLE]」，一场由 [BRAND] 团队主办、围绕 [TOPIC] 展开的 90 分钟网络研讨会，定于 [DATE] 11:00 ET 开播。页面包含实时倒计时、四项学习收获、精确到分钟的议程、三位讲师介绍、支持本地时区实时换算并能在浏览器端生成 .ics 日历文件的报名表单，以及简明常见问题。单页结构（index.html），所有功能均在本地运行，不向任何服务器提交数据。

- 目标受众：在会议间隙用手机顺手报名的一线实践者与团队负责人——他们想在两分钟内确认自己时区的开播时间、浏览议程，并看到讲师确实干过这件事的实绩。
- 核心目标：完成席位报名。十秒内访客能看到主题、跳动的倒计时与报名按钮；两分钟内核对完本地时区并提交报名。
- 语调风格：演播室般的从容克制——时间精准、承诺直白、零焦虑营销，顺手带一句关于日历邀请的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev，从 'motion/react' 导入) (MIT), lucide-react (ISC), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource/sora (OFL-1.1), @fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化，保留单一真实 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：base 设为 './'，plugins 为 [react()]，build 配置 { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }。切勿将 src/ 复制到 dist/ 中。
  - 通过 PostCSS 接入 Tailwind 3.4，content 为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 的 theme.extend.colors 中以 kebab-case 键名加入「设计规范」下的全部颜色（night、panel、panel-2、mist、bone、cyan、cyan-deep、cyan-mist、line、slateink、good），fontFamily 设为 display: ['Sora', 'system-ui', 'sans-serif']、sans: ['Inter Variable', 'system-ui', 'sans-serif']。将 borderRadius.DEFAULT 设为 10px，并添加 maxWidth: { container: '1180px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/sora/400.css'、'@fontsource/sora/600.css'、'@fontsource/sora/700.css' 和 '@fontsource-variable/inter'；在入口文件中导入 src/fonts.ts 和 src/index.css。
  - 文件结构：src/content.ts（所有文案、收获项、议程时段、讲师、FAQ 与图片路径，强类型定义），src/lib/brand.ts（brandSlug 为 [BRAND] 转小写并将连续非字母数字字符替换为 '-'，emailDomain 为去掉连字符的 brandSlug 拼上 '.com'），src/lib/storage.ts（带 try/catch 保护的安全 localStorage 读写，键名 brandSlug + ':reg'），src/lib/time.ts（用 new Date 结合 11:00 America/New_York 锚点解析 [DATE]：target = new Date(`${DATE}`)，将小时设为 11、分钟设为 0，并将时区标签仅作展示用途；countdown(target) → { days, hours, minutes, seconds, done }；localTime(zone) 使用带 timeZone 选项的 Intl.DateTimeFormat；zonesFor(locale) 列出 8 个常用时区，包括 'America/New_York'、'Europe/London'、'Europe/Berlin'、'Asia/Singapore'、'Asia/Tokyo'、'Australia/Sydney'、'America/Los_Angeles'、'UTC'），src/lib/ics.ts（buildIcs(target, title, brand) 返回含 90 分钟 DTSTART/DTEND 且 UID 由 brandSlug 与目标时间生成的 VEVENT 字符串；downloadIcs 触发 Blob text/calendar 文件下载）。
  - 状态管理：src/store/reg.ts 为轻量级外部状态库（useSyncExternalStore），保存 { name, email, zone, saved } 并持久化至 localStorage；src/store/clock.ts 在 Provider 层副作用中通过 setInterval 每秒滴答一次，为 countdown(target) 提供实时驱动。
  - src/components/ 组件目录：Header.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx、CountFlip.tsx（单个数字组，逐位翻牌）；Hero.tsx（包含使用 CountFlip 的 Countdown.tsx）、Outcomes.tsx（OutcomeCard.tsx）、Agenda.tsx（SlotRow.tsx）、Speakers.tsx（SpeakerCard.tsx）、Register.tsx（ZoneSelect.tsx、CalendarButtons.tsx）、Faq.tsx（FaqRow.tsx）。由 src/pages/Home.tsx 组装。
  - CountFlip：每组（天/时/分/秒）为透视空间中上下叠放的两张数字翻页卡片；数值变化时旧数字绕轴旋转 -90deg 退场、新数字转入（250ms --ease-io）。数字采用 Sora 700 等宽字体，桌面端 44px / 移动端 30px。在 prefers-reduced-motion 下直接切换数字不旋转。
  - ZoneSelect 为深色样式的原生 <select>；换算行格式形如「周四，[DATE] · 你的本地时间 11:00 AM (America/New_York)」，切换选项时实时重算；下方固定一行始终显示「11:00 AM ET · 时长 90 分钟 · 所有报名者均获回放」。
  - CalendarButtons：两个按钮（主按钮「添加到日历」，次按钮「下载 .ics」）。点击「添加到日历」同样触发 .ics 下载（单个 VEVENT，并在演示中如实说明）。文件完全由 src/lib/ics.ts 在本地生成，无网络请求。
  - 首次构建前，使用 curl -L -o 按「素材」列出的精确文件名将全部图片下载至 public/images/。构建过程本身绝不发起网络请求。
  - 按「素材」说明创建 public/favicon.svg。index.html 需设置 lang、`<meta name='theme-color' content='#0B1526'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[TITLE] — [BRAND] 直播专场</title>`。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 及三张人像照片，总大小控制在 8 MB 以内。

## 变量
- [BRAND] — 主办品牌（默认：「北寻工坊」）。举办本场直播的虚构公司或团队，用于字标、title 标签、页脚、邮箱（hello@ + 去掉连字符的 brandSlug + '.com'）及 .ics 文件的 ORGANIZER 字段。切勿使用真实企业名。
- [TITLE] — 直播主题（默认：「不疾不徐的路线图」）。研讨会正式标题，出现在 H1、title 标签、议程头部与 .ics 的 SUMMARY 中，须为虚构。
- [DATE] — 活动日期（默认：「December 3, 2026」）。倒计时指向的未来完整日期，格式如 'December 3, 2026'（便于 JS Date 解析）。驱动倒计时、时区换算与 .ics 生成。请保持为未来日期以让演示正常倒计时；若日期变更，同步调整议程相关措辞。
- [TOPIC] — 议题短语（默认：「经得起现实检验的产品路线图」）。一句简短具体的短语，概括本场教授的核心内容，联动重写 H1 副标、收获卡片与讲师一句话简介。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/webinar-registration-page（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与配图说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

## 设计规范
### 色彩
- 深夜蓝 `#0B1526` — 全站页面背景色。
- 面板蓝 `#101E33` — 卡片、议程行与表单面板底色。
- 抬升面板 `#15263F` — 悬停填充、浮起面板与下拉框底色。
- 细线蓝 `#24344D` — 1px 细分隔线、卡片边框与输入框边框。
- 骨白 `#EDF2F7` — 主文字与各级标题。
- 雾灰 `#93A3B8` — 次要文字、图注、眉标与议程时间。
- 信号青 `#37C8E8` — 唯一的直播高亮强调色：倒计时数字、主按钮、选中状态、标签与焦点环。
- 深信号青 `#1E9DBE` — 主按钮悬停与按压态。
- 青雾底 `#12384A` — 标签底色、报名面板底染与选中外环背景。
- 岩墨深 `#0A111D` — 信号青或骨白底上的文字颜色。
- 确认绿 `#4ADE9B` — 回放/报名勾选标识与表单提交成功提示。

### 字体排版
- 展示标题：H1、H2、倒计时数字、讲师姓名、字标 — Sora，几何冷峻的演播室气质：Sora (OFL)，字重 400/600/700
- 正文与界面：正文、议程、表单、图注；倒计时与时间启用等宽数字（tabular numerals）：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1180px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 clamp(38px, 5.2vw, 64px) Sora 700，行高 1.06；H2 clamp(26px, 3.4vw, 40px) Sora 700；讲师姓名 Sora 600 19px；倒计时数字 Sora 700 等宽 44px（移动端 30px）配 11px 大写标签；导语 Inter 400 17px / 1.65 骨白 92%；正文 15.5px / 1.7；眉标 Inter 600 12px 全大写字距 0.16em 雾灰；图注 13px 雾灰。按钮：高度 50px，Inter 600 14px；主按钮信号青填充配岩墨深文字，次按钮 1px 细线蓝边框配骨白文字。输入框与下拉框：高度 50px，抬升面板底色，1px 细线蓝边框，聚焦时信号青边框加 2px 偏移焦点环。
- 圆角：卡片、面板、按钮与输入框均为 10px；仅胶囊与标签使用 999px。
- 动效：缓动曲线：--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于数字翻牌；--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于区块显现，保持导播室般的沉稳。
- 动效：入场显现：被 <Reveal> 包裹的区块从 opacity 0、translateY(14px) 起步，进入视口 15% 时以 700ms --ease-out 落位（Motion whileInView，viewport once），同级元素错峰 70ms。
- 动效：倒计时：数字按「技术栈」说明逐位翻牌；秒数位持续走动——这是实时信息而非装饰，因此在减弱动态效果模式下仍继续跳动（取消旋转）。
- 动效：首屏：眉标下方的细青线一次性绘制（600ms）；H1 逐行上浮；倒计时面板最后淡入，并在秒数格轻闪一次柔和青光脉冲。
- 动效：议程行：时间列先落位，随后内容显现；悬停时整行上移 2px，时段标签切换为青雾底填充。
- 动效：讲师区：卡片以 80ms 错峰显现；人像照片从 1.04 缩放轻落至原尺寸。
- 动效：ZoneSelect 切换：换算结果行以 200ms 交叉淡切，固定双行高度避免布局抖动。
- 动效：表单提交：面板交叉淡切为确认绿勾选提示：「已为你预留席位——本演示仅将报名信息保存在你的浏览器本地。」
- 动效：链接：.link-draw 在悬停与 focus-visible 时用 260ms 生长出 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce — 关闭数字旋转（即时切换数值）、关闭人像缩放、脉冲与下划线绘制；倒计时照常走秒。在 index.css 中使用 CSS @media 并配合 Motion 的 useReducedMotion。
- 图像风格：三位讲师人像，均为专为此模板统一风格生成的 AI 虚构人物：深海蓝背景下的四分之三侧影棚布光，神情沉着自信，年龄与族裔多元（一位三十多岁的黑人女性、一位四十多岁的东亚男性、一位五十岁左右的南亚女性），商务休闲着装，不肖似任何真实人物。此处展示人脸完全合适——它们用于讲师卡片而非首屏视觉焦点，首屏焦点是深夜蓝背景上的倒计时面板与排版。无可读文字、无 Logo、无带工牌的挂绳。人像采用 object-fit cover、10px 圆角、1px 细线蓝描边。图标仅限 lucide-react，描边宽度 1.75。favicon 与议程时间轴轨道由 SVG/CSS 代码绘制。

## 页面与区块
### 网络研讨会报名（`index.html`）
1. **内容文件与文案规则** — 以下文案按默认值编写（[BRAND] = 北寻工坊，[TITLE] = 不疾不徐的路线图，[DATE] = December 3, 2026，[TOPIC] = 经得起现实检验的产品路线图）。所有字符串、收获项、议程时段、讲师、FAQ 与图片路径均放在 src/content.ts 中并从中渲染。若任意变量改变，请重写 H1 副标、四项收获、议程标题、讲师一句话简介与 FAQ，使其紧扣新主题且真实可信，同时保持结构与数量不变（4 项收获、6 个议程时段、3 位讲师、4 条 FAQ）。四项收获：「写出人人都读得懂的路线图」「一页纸、三个时间视野，拒绝庞大甘特图」；「坦诚地做取舍」「明确什么可延期、什么必须守住、什么可以谈」；「跑通季度重写机制」「一套 90 分钟的固定仪式，让计划始终鲜活」；「用排期温和地说不」「拒绝需求的同时不伤合作情面」。六段议程（时间 · 标题 · 标签）：'11:00'「开场与一页坦诚的现状复盘」'开场'；'11:08'「路线图为什么总会半路夭折」'分享'；'11:22'「三视野一页纸实战演示」'现场演示'；'11:44'「权衡、缓冲与季度重写仪式」'分享'；'12:06'「现场提问，不慌不忙逐一拆解」'问答'；'12:26'「一页纸工具包领取与道别」'收尾'。三位讲师（姓名 · 头衔 · 一句话简介）：'阿达·门萨'「北寻工坊 产品负责人」「重写过四十份路线图，并为其推翻过的六份诚恳道过歉」；'渡边健司'「首席工程师」「专门守护那些枯燥却能让承诺变便宜的底层工作」；'鲁克米尼·艾耶'「支票签发人 创始人」「投资创业团队，并温和地给他们的路线图打分」。四条 FAQ：「会有录播回放吗？」「有——无论当天是否到场，所有报名者都会收到回放链接。」；「真的完全免费吗？」「完全免费。结尾会顺带介绍我们的《一页纸工具包》，你可以直接忽略。」；「活动按哪个时区进行？」「美东时间 11:00 AM ET；报名表单会在提交前自动换算为你所在时区。」；「可以拉团队一起听吗？」「每人占一个报名席位——直接把本页发给同事即可，这不是什么秘密。」
   布局：无
   动效：无
2. **页头** — 左侧：字标「[BRAND]」（Sora 700 19px 骨白）后缀一枚小信号青圆点，下方叠加「直播专场」（10px 大写雾灰）。右侧导航（Inter 500 14px）：「议程」→ #agenda、「讲师」→ #speakers，以及紧凑型主按钮「预留席位」→ #register。720px 以下仅保留字标与按钮。
   布局：顶部吸顶，高度 68px，深夜蓝 92% 背景模糊，底部细线蓝边框。
3. **首屏** — 居中纵向排布：眉标「直播日期 [DATE] · 11:00 AM ET」；H1「[TITLE]」（末尾词组高亮为信号青）；副标「九十分钟深聊[TOPIC]——三位一线实践者，一页真正留得住的路线图，绝不照着 PPT 念稿。」；倒计时面板（面板蓝卡片、细线蓝边框：四组 CountFlip——天 / 时 / 分 / 秒——以细线蓝分隔）；CTA 按钮行：主按钮「预留席位」→ #register、次按钮「查看议程」→ #agenda；小字说明「免费参与 · 含完整回放 · 不怕改期（连 Outlook 也能妥善识别这份 .ics 日历）」。
   布局：深夜蓝背景，倒计时面板后方叠加一圈 20% 不透明度的柔和信号青径向光晕；上下内边距顶部 128px、底部 104px；文字区最大宽度 760px，倒计时面板最大宽度 640px。
4. **学习收获** — 区块 id='learn'。眉标「你将带走什么」；H2「九十分钟，四件实打实的收获。」2×2 网格排布四张 OutcomeCard（面板蓝底色、细线蓝边框、角落信号青序号 01–04）：标题（Sora 600 18px）+ 一句话说明（Inter 15px 雾灰）+ lucide 图标（Map, Scale, RefreshCcw, ShieldCheck）。
   布局：深夜蓝背景；2×2 网格间距 24px（800px 以下转为单列）。
5. **直播议程** — 区块 id='agenda'。眉标「完整流程」；H2「像新闻直播一样严控节奏。」纵向时间轴上的六行 SlotRow：时间（Inter 600 14px 等宽雾灰，固定 64px 列宽）、标题（Sora 600 17px 骨白）、标签胶囊（10px 大写、细线蓝边框；「现场演示」标签采用青雾底填充）。底部注释：「以上为美东时间（ET）；下方表单会换算为你的本地时间。」
   布局：深夜蓝背景；每行为全宽面板蓝卡片，左侧配信号青轨道圆点并对齐 1px 细线蓝竖线；单列布局，最大宽度 760px。
6. **讲师阵容** — 区块 id='speakers'。眉标「主讲嘉宾」；H2「真正把这套方法跑通的人。」三张 SpeakerCard：人像照片（4:5 比例置顶）、姓名（Sora 600 19px）、职务（Inter 500 13px 信号青）、一句话简介（Inter 15px 雾灰）。
   布局：深夜蓝背景；三列间距 24px（860px 以下单列）；面板蓝卡片配细线蓝边框，人像内嵌配 1px 细线蓝描边。
7. **席位报名** — 区块 id='register'。宽幅面板蓝卡片（在面板蓝上叠加 30% 青雾底淡染，配细线蓝边框）：左栏——眉标「预留席位」；H2「一张表单，没有后台追踪。」；正文「只需姓名与邮箱；我们会先换算出你所在时区的开播时间，绝不让你凌晨三点惊醒。」；ZoneSelect 及双行换算时间读数；CalendarButtons。右栏——表单：姓名输入框、邮箱输入框、主按钮「预留席位」；小字说明「本地演示：你的信息仅留在当前浏览器，不会发送、存储或出售。」；提交后该栏交叉淡切为确认绿勾选提示，并附带「顺手下载 .ics 日历」链接。
   布局：深夜蓝背景；卡片最大宽度 1040px，双栏结构，内边距 40px（900px 以下上下堆叠）。
8. **常见问题与页脚** — 四行手风琴 FaqRow（加号点击旋转为叉号），采用面板蓝底色。页脚：左侧字标 + 'hello@' + emailDomain；右侧「© [BRAND]。所有直播都靠咖啡续命。」以及「由 VibeFather 模板构建」链接至 https://vibefather.ai。
   布局：FAQ 单列最大宽度 760px 置于深夜蓝背景上；页脚高度 76px，顶部细线蓝边框。

## 素材
- 图片：专为此模板生成的讲师人像（可随模板免费再分发），均为 AI 生成的虚构人物，不肖似任何真实个人。使用 curl -L -o 下载至 public/images/：https://media.vibefather.ai/assets/c236d2a3-329f-490f-b619-efcd3116172e/speaker-ada.webp → public/images/speaker-ada.webp（讲师 1；alt「讲师阿达·门萨的肖像」）；https://media.vibefather.ai/assets/c236d2a3-329f-490f-b619-efcd3116172e/speaker-kenji.webp → public/images/speaker-kenji.webp（讲师 2；alt「讲师渡边健司的肖像」）；https://media.vibefather.ai/assets/c236d2a3-329f-490f-b619-efcd3116172e/speaker-rukmini.webp → public/images/speaker-rukmini.webp（讲师 3；alt「讲师鲁克米尼·艾耶的肖像」）。共三个文件。若变量值变化，保留这三张人像作为虚构占位图，仅修改 content.ts 中的讲师姓名。
- 图片：在项目根目录编写 ASSETS.md，以表格列出路径、来源 URL、作者与许可证——三张人像各占一行（来源「media.vibefather.ai，为本模板制作」，作者「VibeFather」，许可证「随模板分发」），另列出 @fontsource/sora、@fontsource-variable/inter（OFL-1.1）与 lucide-react（ISC），并声明人像均为 AI 生成的虚构占位人物。
- 图标：仅使用 lucide-react：CalendarPlus, Clock, Globe2, Map, Play, Qrcode（未用到亦可）, RefreshCcw, Scale, ShieldCheck。描边宽度 1.75，尺寸 16–24px，颜色继承父级。public/favicon.svg：viewBox 0 0 32 32，32x32 圆角方块填充 #0B1526，内嵌 1.5px #37C8E8 边框环与居中信号青播放三角形。不使用其他 Logo，品牌始终以排版字标呈现。
- 字体：安装 @fontsource/sora 与 @fontsource-variable/inter，并按「技术栈」配置在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包进 dist/。
- 图片：代码绘制元素包括倒计时翻牌卡片、议程时间轴轨道、标签胶囊、favicon 以及 .ics 文件（由 src/lib/ics.ts 生成的纯文本）。除三张人像外不引入其他位图，不绘制舞台或观众插画。

## 禁忌事项
- 无后端、无表单提交、无 API 请求：报名表单仅保存在浏览器本地（localStorage）并明确提示；.ics 文件完全在客户端组装并以 Blob 下载；时区换算仅使用浏览器原生 Intl API，绝不发网络请求。
- 所有站内链接均须指向具体文件名或页内锚点（./index.html、#agenda），绝不指向裸目录；全站有且仅有一个页面。
- 禁止出现真实会议或直播平台名称与 Logo（如 Zoom、Teams、Meet、Webex、Livestorm、Calendly）；所有工具均以通用措辞描述。
- 讲师、所属公司与职务均为虚构；人像为年龄与族裔多元的 AI 虚构人物，不肖似任何真人；禁止出现真实峰会名称或认证头衔。
- 禁止制造虚假紧迫感或编造「已有 X 人报名」的实时人数；席位措辞保持幽默克制（「不怕改期」），示例数字须如实标明。
- 全站显示的活动日期均源自 [DATE] 变量；页面不出现其他日期或年份，也不输出当天日期。
- 全面自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，人像下载至 public/images/。禁止任何 CDN <script> 或 <link> 标签、Google Fonts 或统计脚本。
- 生产构建须压缩混淆、无 source maps、不得将 src/ 复制进 dist/，仅用一条 npm run build 命令构建，dist/ 总体积小于 8 MB。
- 除页脚署名链接外，站内任何地方均不得提及 VibeFather；全部文案均为原创自然简体中文。
- 严格遵循 prefers-reduced-motion：关闭数字旋转、人像缩放与光晕脉冲，倒计时保持走秒，保留颜色与边框悬停状态。
- 在 1440x900 桌面端与 390x844 移动端均须零控制台报错；下拉框、表单、FAQ 与按钮须支持纯键盘操作并具备清晰的焦点环。
- 文案保持演播室般的冷静克制：禁用「错过不再」「名额告急」等制造焦虑的套话；所有文本统一存放于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/webinar-registration-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
