> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 数字营销机构网站

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES]；其余部分保持不变。

## 简介
为位于 [CITY] 的 [SPECIALTY] 机构 [AGENCY] 打造的单页网站——八人精锐团队，客户长期留存。整体气质要像一家屡屡赢下比稿的实战工作室：宣言式首屏配客户滚动条（虚构名称）、五项核心服务、三个带有数字递增动画的案例研究（每项均标注示例数据）、四步合作流程、五张团队成员卡片、一段围绕 [MANIFESTO_WORD] 展开的三行宣言，以及一份在浏览器端确认的方案咨询表单。单页结构：index.html 包含各锚点区块（#services、#work、#process、#team、#proposal）。全部逻辑均在浏览器本地运行，不向任何外部接口提交数据。

- 受众：正在从朋友推荐名单里筛选三家候选机构的创始人与市场负责人。他们依次扫视实证数据、价格信号与团队个性，在九十秒内就能判断这家机构听起来是「物有所值」还是「廉价敷衍」。
- 目标：促使访客填写方案咨询表单。十秒内让访客清楚机构做什么，并看到滚动而过的客户名称；两分钟内读完至少一个案例数据和团队宣言。
- 语调：自信、具体、拒绝空话。多用扎实动词、虚构但可信的数据，外加一个拿营销漏斗开涮的冷笑话。绝不说「我们赋能协同效应」这类套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev, import from 'motion/react') (MIT), lucide-react (MIT), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。项目根目录仅保留一个 HTML 页面：index.html（入口为 src/main.tsx）。
  - vite.config.ts：base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。不要将 src/ 复制到 dist/ 中。
  - 通过 PostCSS 集成 Tailwind 3.4，content 为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部色值添加到 theme.extend.colors，使用短横线命名键（offblack, coal, bone, paper, ink-soft, lime, lime-deep, lime-mist, rule-dark），并将 fontFamily 设为 display ['Space Grotesk Variable', 'system-ui', 'sans-serif']、sans ['Inter Variable', 'system-ui', 'sans-serif']。将 borderRadius DEFAULT 设为 0px——硬朗锐利直角——并添加 maxWidth { container: '1240px' }。
  - 在 src/fonts.ts 中引入 '@fontsource-variable/space-grotesk' 和 '@fontsource-variable/inter'；在入口文件中导入 src/fonts.ts 和 src/index.css。
  - 文件结构：src/content.ts（存放所有文案、服务、案例、数据、步骤、成员、宣言条目与客户名称，完整类型定义），src/lib/brand.ts（agencySlug = [AGENCY] 转小写并将连续非字母数字字符替换为 '-'，emailDomain = 去除连字符的 agencySlug + '.com'），src/lib/storage.ts（使用 try/catch 包裹的安全 localStorage get/set，键名以 agencySlug + ':' 为前缀）。
  - 状态管理：src/store/proposal.ts 是一个轻量外部状态库（useSyncExternalStore），保存 { budget, services: string[], name, email, note, sent }，持久化到 localStorage 键 agencySlug + ':proposal'。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView 包装器）、Eyebrow.tsx、Footer.tsx、Ticker.tsx（跑马灯）、Counter.tsx（进入视口后递增计数）；Hero.tsx、Services.tsx（ServiceTile.tsx）、CaseStudies.tsx（CaseCard.tsx 含 MetricRow.tsx）、Process.tsx（StepRow.tsx）、Team.tsx（PersonCard.tsx）、Manifesto.tsx、ProposalForm.tsx（BudgetPills.tsx、ServiceChips.tsx、SentPanel.tsx）。由 src/pages/Home.tsx 组装。
  - 除两张工作室摄影外不使用其他位图——其余视觉图形均由代码绘制：首屏的抽象递增柱状 SVG、案例卡片的图表徽章（迷你柱状/折线/环形图）、客户滚动条、首字母方块头像以及网站图标。图标仅使用 lucide-react，描边宽度 2。
  - 按「素材」章节说明编写 public/favicon.svg。index.html：lang zh-CN（或保留配置），<meta name='theme-color' content='#101112'>，<link rel='icon' href='./favicon.svg' type='image/svg+xml'>，<title>[AGENCY] — [CITY]的[SPECIALTY]</title>。
  - 按「素材」章节要求在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与两张摄影图。总体积控制在 5 MB 以内。

## 变量
- [AGENCY] — 机构名称（默认：「明线增长部」）。虚构机构名称。用于字标、页面标题、页脚、邮箱（new@ + 去除连字符的 agencySlug + .com）及 localStorage 键名。切勿使用真实机构名。
- [CITY] — 所在城市（默认：「上海·静安」）。工作室所在地。用于标题、首屏副标、团队区块与页脚。可使用真实城市。
- [SPECIALTY] — 核心专长（默认：「增长营销」）。简洁短语点明核心业务方向，决定标题、服务网格重心及案例研究指标方向。
- [MANIFESTO_WORD] — 宣言关键词（默认：「实证」）。整个宣言围绕的核心词（如「实证」「品味」「势能」），用于宣言标题与一处案例收尾文案。
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/digital-marketing-agency-website（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写每一处标题、段落、标签和图片描述——保持相同长度、语调与结构。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 炭黑 `#101112` — 页面主背景——工作室默认采用暗黑基底。
- 煤灰 `#1A1C1E` — 交替区块背景（服务、流程）及卡片表面。
- 骨白 `#F4F1E8` — 主文字色：深色背景上的标题、正文与按钮文字。
- 纸白 `#FBFAF6` — 反转浅色面板：方案咨询表单与提交确认面板切换为浅底。
- 柔墨 `#8E8B82` — 辅助文字、图注、眉标与未选中标签。
- 酸橙绿 `#C8F135` — 唯一强调色：主按钮、递增数字、滚动条分隔块、选中标签、焦点环与指标大数字。
- 深酸橙 `#A8CC1E` — 酸橙绿悬停与按压态。
- 暗苔绿 `#2A2E14` — 深色背景上的选中标签填充与指标槽底色。
- 暗线 `#2E3134` — 1px 细分割线、卡片边框、输入框边框与滚动条边界。

### 字体排版
- 展示标题：H1、H2、服务磁贴、案例名称、指标数字与字标——海报级大字号、全大写 Space Grotesk：Space Grotesk (OFL)，字重 500/700
- 正文与界面：正文、眉标、按钮、标签、表单与图注；所有数字启用等宽数字（tabular numerals）：Inter (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1240px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块垂直内边距桌面端 112px、1024px 以下 84px、640px 以下 64px。字阶：H1 clamp(56px, 10vw, 140px) Space Grotesk 700 大写，行高 0.92，字距 -0.01em；H2 clamp(34px, 4.6vw, 64px) Space Grotesk 700 大写；服务磁贴标题 22px Grotesk 700；指标数字 Grotesk 700 56px 酸橙绿等宽数字；导语 Inter 400 18px / 1.6 骨白 85% 不透明度；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Inter 700 12px 大写 字距 0.22em 柔墨；图注 13px 柔墨。按钮：高 54px，Inter 700 14px 大写 字距 0.08em。主按钮：酸橙绿填充、炭黑文字；次按钮：1px 骨白/30% 边框、骨白文字。输入框：高 52px，煤灰填充、1px 暗线边框、骨白文字、聚焦时酸橙绿边框。全局焦点环：2px 酸橙绿外轮廓，偏移 3px。
- 圆角：全站所有元素统一 0px——磁贴、按钮、标签、卡片、输入框与表单面板。锐利即品牌态度。
- 动效：缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现与计数动画；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单切换与滚动条暂停。利落果断。
- 动效：显现动画：包裹在 <Reveal> 中的区块初始为 opacity 0、translateY(16px)，当 12% 进入视口时以 550ms --ease-out 落位（Motion whileInView，viewport once）。同级元素错峰 60ms。
- 动效：首屏：H1 各词从左右交替偏移 24px 滑入（错峰 90ms）；抽象递增柱状 SVG 历时 800ms 向上绘制；Ticker 在首屏底部以 60px/s 匀速滚动，悬停暂停，减弱动效模式下静态展示。
- 动效：滚动条：Grotesk 700 大写虚构客户名之间以代码绘制的酸橙绿小方块分隔；复制双份内容实现无缝循环。
- 动效：数字递增：每个案例指标在首次进入视口时从 0 递增至目标数值（800ms --ease-out，等宽数字）；数字落定后 % 等后缀弹出。
- 动效：服务磁贴：悬停时 200ms 反转成骨白底配炭黑字；磁贴内图标单次旋转 90deg。
- 动效：案例卡片：悬停时位移 0（拒绝浮起——保持粗野硬朗风格），但卡片内酸橙绿图表徽章（迷你柱状/折线/环形图）在每次悬停时触发一次数据动画。
- 动效：方案表单：预算胶囊选中时 150ms 变为暗苔绿填充配酸橙绿字；服务标签支持独立多选切换；校验失败时水平抖动 5px 并展示行内提示；提交后以 280ms --ease-io 切换至 SentPanel——面板翻转为纸白底配炭黑字，代码绘制的酸橙绿「已发送」印章以 scale 1.2→1 盖下，并回显所选预算与服务。
- 动效：链接：.link-draw 在悬停与 focus-visible 时历时 220ms 展开 1px 骨白下划线。
- 动效：prefers-reduced-motion: reduce —— 停止滚动条运动（改为静态横排）、跳过计数动画（直接显示终值）、关闭绘制与盖章动画；保留颜色与边框悬停变化。在 index.css 使用 CSS @media，并在组件中配合 Motion 的 useReducedMotion。
- 图像风格：两张 AI 生成的工作室摄影（虚构人物），处于炭黑与酸橙绿的视觉世界中——一场作战室头脑风暴与一次团队围屏讨论；其余全部用代码绘制。首屏递增柱状 SVG、案例图表徽章（酸橙绿描边柱状/折线/环形图）、滚动条分隔符、首字母头像块与网站图标均由 SVG/CSS 实现。不使用图库照、办公室摆拍照、真实客户 Logo（滚动条仅用虚构名称）或任何平台品牌图标。图标仅用 lucide-react，描边宽度 2。

## 页面与区块
### 营销机构主页（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[AGENCY] = 明线增长部，[CITY] = 上海·静安，[SPECIALTY] = 增长营销，[MANIFESTO_WORD] = 实证）。所有文案与数字统一存入 src/content.ts 并由此渲染。若任意变量改动，须同步重写首屏、全部服务、三个案例及其指标、步骤、团队、宣言与表单文案，使之契合新机构并保持可信，同时维持原有结构与数量（5 项服务、3 个案例 × 3 项指标、4 个步骤、5 位成员、3 条宣言、10+ 个滚动客户名）。所有客户、数字与成果均为虚构；每张案例卡片均需标注一次「（示例数据）」。虚构滚动客户名：「心线咖啡」「疾风运动裤」「荆棘日用」「北轴织造」「图集无花果」「千瓦厨房」「日晷腕表」「毛地黄电台」「留白出版」「潮汐户外」。五项服务：「付费获客」——「搜索、社媒，外加一次把两者同时修好的深度诊断」；「全周期邮件与私域」——「读起来像真人写的自动化触达流」；「SEO 与内容资产」——「复利沉淀的页面，而不是凑数博客纸屑」；「创意制片室」——「让人忍不住截屏保存的广告」；「数据分析」——「一张看板，少些自欺欺人」。三个案例：「心线咖啡」——「订阅制首发」——指标「+41%」「订阅营收（示例）」、「2.3×」「广告投入产出比（示例）」、「-18%」「90 天流失率（示例）」；「疾风运动裤」——「大促峰值冲刺」——「4.1×」「峰值 ROAS（示例）」、「+212%」「邮件渠道营收（示例）」、「31k」「新增订阅用户（示例）」；「荆棘日用」——「品牌重塑与再上线」——「+67%」「自然搜索流量（示例）」、「1.9×」「转化率提升（示例）」、「12」「新进入区域市场（示例）」。工作室摄影均为契合虚构团队的 AI 生成虚构人物（不与任何真实个体相似）；alt 统一标注「工作室团队成员，虚构人物」。
   布局：无独立布局
   动效：无
2. **作战室横幅** — 紧贴滚动条下方的全宽摄影图 studio-warroom.webp（16:9，alt「工作室团队围在满墙卡片前热烈讨论，虚构人物」）——五人正在贴满卡片与打印稿（无可读文字）的软木板前头脑风暴，手持记号笔，置身炭黑与酸橙绿的暗调空间，一束酸橙绿补光，充满真实活力。右下角等宽小标签：「周二，第二杯咖啡」。
   布局：全出血 16:9 裁切，边缘施加炭黑到画面的渐变使其自然融入页面；图注为 Inter 12px 柔墨字置于煤灰/80% 胶囊芯片上。
3. **顶部导航** — 左侧：字标「[AGENCY]」（Grotesk 700 18px 大写），前方带一个酸橙绿小方块，链接至 ./index.html。中间导航（Inter 600 13px 大写）：「服务」→ #services、「案例」→ #work、「流程」→ #process、「团队」→ #team；右侧酸橙绿主按钮「发起合作」→ #proposal。760px 以下仅保留字标与发起合作按钮。
   布局：顶部吸顶，高 68px，炭黑/88% 背景毛玻璃模糊，底部暗线边框。
4. **首屏** — 眉标「[SPECIALTY] · [CITY] · 八人精锐团队」。H1 三行宣言：「增长，」/「是一份」/「[MANIFESTO_WORD]清单。」（第三行「[MANIFESTO_WORD]清单。」用酸橙绿高亮）。导语（最大宽度 540px）：「我们为不再靠猜的品牌规划、交付并度量[SPECIALTY]。精干的资深团队，十足的野心，页面上的每一个数字都经得起反复验算。」双行动按钮：酸橙绿主按钮「发起合作」→ #proposal，次按钮「查看数据」→ #work。右侧/下方：代码绘制的递增柱状 SVG。首屏底边固定 Ticker 滚动展示十个虚构客户名。
   布局：炭黑背景，顶部内边距 128px；H1 最大宽度 980px；滚动条全宽，上下暗线边框，高 44px。
5. **核心服务** — 区块 id='services'。眉标「我们做什么」，H2「五大专长，一支团队。」五张 ServiceTile 组成 3+2 网格（图标依次为 Target、Mail、FileText、PenTool、BarChart3），每张含标题与清单中的一句话介绍；悬停反转为骨白底色。底部附一行克制说明：「常年顾问每月 $6k 起；单次冲刺项目 $9k 起。均为清晰标价（本模板示例报价）。」
   布局：煤灰背景。磁贴 1px 暗线边框，28px 内边距；刻意做成非均等网格（其中 2 张横向加宽）以营造杂志编排节奏。
6. **案例研究** — 区块 id='work'。眉标「实战回执」，H2「用数字说话的案例。」三张 CaseCard：客户名（Grotesk 700 26px）、项目类型副标、对应图表徽章（心线咖啡用柱状图、疾风运动裤用折线图、荆棘日用用环形图），以及三行带 Counter 计数动画的 MetricRow（Grotesk 56px 酸橙绿等宽数字）——每张卡片页脚标注「（示例数据）」。收尾语：「完整案例的方法论拆解留在通话里聊——带着对[MANIFESTO_WORD]的执念来，带着落地计划走。」
   布局：炭黑背景。三列布局间距 24px；卡片为煤灰底配暗线边框；指标之间以细线纵向堆叠。
7. **合作流程与宣言** — 区块 id='process'。眉标「如何推进」，四行 StepRow（序号为 Grotesk 700 32px 酸橙绿）：1）「诊断审计（第 1–2 周）」——「盘点每一个渠道、埋点与假设——买水桶之前，先找到漏水口」；2）「制定计划（第 3 周）」——「一页纸定清优先级；写不进一页纸的，算不上计划」；3）「持续交付（第 4–12 周）」——「创意、投放与代码按周迭代上线，进展肉眼可见」；4）「复盘印证（长期持续）」——「一张连财务总监都会主动点开的看板，加一场我们提前备好功课的月度复盘」。随后是宣言横带（骨白背景配炭黑文字——表单之前全页唯一一次底色反转）：H2「三条信条。」——「01 数字是在会议室里活到最后的[MANIFESTO_WORD]。」——「02 精干的资深小队胜过庞大的新手团队；第二周你就能叫出每个人的名字。」——「03 如果一个渠道用一句话解释不清价值，我们就关停它。」
   布局：流程区块为煤灰底（行间细线分隔，容器宽 760px）；宣言为全宽骨白横带，96px 内边距，三条信念以 Grotesk 26px 主句配 Inter 15px 副句排布。
8. **团队** — 区块 id='team'。眉标「八人阵容」。卡片上方放置一张宽幅合影 team-group.webp（4:3，alt「半数工作室成员围在显示器前交流，虚构人物」）——三位团队成员围着一台显示器，暗调房间里透出酸橙绿屏幕微光，气氛轻松自然。下方为五张成员卡加第六张补充磁贴「+3 位更喜欢隐身幕后的专家」。PersonCard（暗苔绿首字母方块配 Grotesk 字母、姓名、头衔）：「JR」林嘉宁「创始人 · 增长策略」；「TO」陈托马「付费投放」；「AL」陆安达「创意总监」；「MP」周马可「全周期留存」；「SY」山田索菲「数据分析」。悬停显示一句话彩蛋：「嘉宁亲手砍掉的营销漏斗比搭出来的还多，而且是故意的。」；「托马花客户预算像花自己钱一样狠——好的那种。」；「安达做的广告总被截屏保存，偏偏这项指标不在看板上。」；「马可写的邮件总有人在晚上十一点回复。」；「索菲的看板这个季度已经终结了三场扯皮。」
   布局：炭黑背景。合影占满容器宽度（4:3），右下附煤灰标签芯片（「周二评审会，虚构人物」）；下方六宫格间距 16px；首字母块 72px；悬停/聚焦时 150ms 淡入一句话彩蛋（触屏端默认静态展示）。
9. **方案咨询表单** — 区块 id='proposal'。眉标「发起合作」，H2「聊聊你的增长野心。」ProposalForm 置于纸白面板上（炭黑文字——反转浅色）：BudgetPills（「$3–6k/月」/「$6–12k/月」/「$12k+/月」/「单次冲刺」）；ServiceChips（五项服务，支持多选）；姓名 + 邮箱；需求备注文本域（placeholder「我们准备增长什么？欢迎写上截止时间。」）；酸橙绿主按钮「提交方案需求」，下方说明：「仅保存在当前浏览器——正式站点会直达工作室，本演示不会发送任何数据。」SentPanel：酸橙绿「已发送」印章，「已收到，[NAME]。」、「我们会在两个工作日内回复，先提关键问题，再给落地提案——顺序绝不颠倒。」回显所选预算与服务，并提供「修改需求」按钮带原数据返回。持久化于 localStorage。
   布局：炭黑背景中居中放置纸白面板，最大宽度 680px，内边距 32px，0px 圆角；姓名与邮箱两列在 560px 以下堆叠。
10. **页脚** — 炭黑背景配顶部暗线边框：左侧酸橙绿方块 +「[AGENCY]」置于「[SPECIALTY] · [CITY] · 始于一个很棒的年份」之上；中间锚点（服务、案例、流程、团队、发起合作）；右侧「new@ + emailDomain」与「周一至周五，声音洪亮」。底部一行：「© [AGENCY]。案例数据均为示例，底气货真价实。」
   布局：垂直内边距 56px，三栏横排，下方 28px 处以骨白/10% 细线分隔版权声明行。

## 素材
- image: 本模板专属摄影图（可随模板自由分发）：https://media.vibefather.ai/assets/7529c0a6-693b-4a9e-9bc0-3c3e8272b890/studio-warroom.webp → public/images/studio-warroom.webp（首屏下方的作战室横幅；alt「工作室团队围在满墙卡片前热烈讨论，虚构人物」）；https://media.vibefather.ai/assets/7529c0a6-693b-4a9e-9bc0-3c3e8272b890/team-group.webp → public/images/team-group.webp（团队区块合影；alt「半数工作室成员围在显示器前交流，虚构人物」）。
- icon: 仅使用 lucide-react：Target, Mail, FileText, PenTool, BarChart3, ArrowRight, Check, X, Plus。描边宽度 2，尺寸 16–24px，颜色继承。手写 public/favicon.svg：viewBox 0 0 32 32，32x32 直角方块（圆角 0）填充 #101112，内绘三根由低到高的酸橙绿（#C8F135）柱条。不使用其他 Logo：机构名称始终以纯字体排版呈现；全站不出现任何真实客户 Logo 或平台标志。
- image: 除上述两张摄影外其余视觉均由代码绘制——不使用图库或外链图片。首屏递增柱状 SVG、案例图表徽章（柱状/折线/环形）、滚动条分隔块、首字母头像块、「已发送」印章与 favicon 均为 SVG/CSS 实现。编写 ASSETS.md 列出 lucide-react (ISC)、@fontsource-variable/space-grotesk 与 @fontsource-variable/inter (OFL-1.1) 及两张模板摄影说明，并注明其余图表视觉均为代码绘制。
- font: 安装 @fontsource-variable/space-grotesk 与 @fontsource-variable/inter，并按「配置说明」在 src/fonts.ts 中导入。Vite 会将 woff2 字体打包进 dist/。

## 禁忌事项
- 无后端、无真实表单提交、不向任何 API 发起 fetch：方案表单仅保存在浏览器本地（localStorage）且明确提示；案例指标均为标注清晰的虚构示例数据。
- 本单页内所有链接均为页内锚点（./index.html#services、#work、#process、#team、#proposal）。
- 所有资源完全自托管：字体通过 Fontsource 引入，图标通过 npm 包或内联 SVG 提供。禁止任何 CDN <script> 或 <link> 标签、禁止 Google Fonts、禁止统计脚本。
- 生产构建须压缩混淆、不生成 source map、不将 src/ 复制到 dist/，通过单条命令 npm run build 完成，dist/ 总体积控制在 3 MB 以内。
- 人像与工作室摄影均为 AI 生成的虚构人物（不与任何真实个体相似），仅作为模板占位素材；全站不得出现真实人物。
- 全站不出现具体日期或年份；页面绝不显示当天日期。
- 除可选的页脚致谢链接外，站点内不得提及 VibeFather 或其他真实品牌；所有文案均为原创地道中文。
- 严格遵循 prefers-reduced-motion：滚动条静态排布（不循环移动）、计数器直接呈现终值、关闭盖章与绘制动画；保留悬停颜色与边框反转。
- 页面必须在 1440x900 桌面端与 390x844 移动端零控制台报错运行；预算胶囊、服务标签与表单须支持纯键盘操作并呈现清晰焦点环（深浅双背景下均为酸橙绿）。
- 保持文案自信且具体：禁止 lorem 占位符、禁止「赋能协同」类空话；每个指标、价格与信条均统一维护在 src/content.ts 中并附示例标注。

---
— Prompt by VibeFather · https://vibefather.ai/t/digital-marketing-agency-website · CC BY-NC 4.0（非商业用途免费；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
