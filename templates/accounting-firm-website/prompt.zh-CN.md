> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 会计师事务所网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
为位于 [CITY] 的会计师事务所 [FIRM] 打造一个双页网站，专注于 [FOCUS]，个人报税起步价 $[BASE_FEE]。它必须是街区里最让人安心的财务网站：呈现交付物清晰明了的服务项目、一份按月份标注的周期性税务截止日台账（明确标示为通用周期）、一个费用估算器（申报人类型 × 复杂程度 × 附表数量 → 含计算假设的参考区间）、四位会计师成员、一条信任背书栏，以及在客户端本地确认的咨询预约表单。页面包含：index.html、booking.html。一切均在浏览器内运行，不向任何外部地址提交数据。

- 目标受众：面对棘手报税单的个人客户，以及攒了一鞋盒票据的小微企业主。他们害怕晦涩术语与意外账单；他们想要一个透明的价格区间、一份截止日期提醒，以及一位会说「把鞋盒直接抱来，我们见过更乱的」的真人会计师。
- 核心目标：促成免费咨询预约。访客在十秒内就能看到直白承诺与下一个关键节点；两分钟内就能试算参考费用并挑好预约日期。
- 语气风格：直白、耐心，聊起票据时带一点不动声色的幽默。交付物与费用区间具体明确，绝不出现未经解释的专业术语，并保留一处关于「鞋盒票据」的会心调侃。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，自 'motion/react' 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/libre-franklin (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。在项目根目录放置两个真实 HTML 页面：index.html（入口 src/main-index.tsx）与 booking.html（入口 src/main-booking.tsx）。
  - vite.config.ts：设置 base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), booking: resolve(__dirname, 'booking.html') } } }。切勿将 src/ 复制进 dist/。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './booking.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的所有颜色以 kebab-case 键名加入 theme.extend.colors（paper、ledger、card、ink、slate、green-ledger、green-deep、green-mist、brass、rule），fontFamily 设为 display ['Libre Franklin', 'Georgia', 'serif']、sans ['IBM Plex Sans', 'system-ui', 'sans-serif']。将 borderRadius DEFAULT 设为 6px，并添加 maxWidth { container: '1160px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/libre-franklin/400.css'、'@fontsource/libre-franklin/600.css' 与 '@fontsource/ibm-plex-sans/400.css'、'@fontsource/ibm-plex-sans/500.css'、'@fontsource/ibm-plex-sans/600.css'；在两个入口文件中分别导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（强类型定义全部文案、服务项、截止日、选项标签、会计师、信任声明与图片路径）、src/lib/brand.ts（firmSlug 为 [FIRM] 小写并将连续非字母数字字符替换为 '-'，emailDomain 为去掉连字符的 firmSlug + '.com'，phoneDigits 用于 tel: 链接）、src/lib/storage.ts（使用 try/catch 包裹的安全 localStorage 读写，键名前缀为 firmSlug + ':'）、src/lib/estimate.ts（纯函数：range(filer, complexity, forms[]) — 个人简易申报基数 $[BASE_FEE]，企业 ×2.2，中等复杂 +40% / 凌乱票据 +90%，每项附表 +$45；返回 ±15% 并四舍五入至 $10 整倍数的 { low, high }）。
  - 状态管理：src/store/booking.ts 为精简外部 store（useSyncExternalStore），保存 { topic, day, name, email, note, sent }，并持久化至 localStorage 键 firmSlug + ':booking'。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx；首页：Hero.tsx、Services.tsx（ServiceColumn.tsx）、DeadlineLedger.tsx（DeadlineRow.tsx）、Estimator.tsx（ChipGroup.tsx、RangePanel.tsx）、Team.tsx（AccountantCard.tsx）、TrustStrip.tsx；预约页：BookingForm.tsx（TopicSelect.tsx、DayChips.tsx、Confirmed.tsx）。由 src/pages/Home.tsx 与 Booking.tsx 组合渲染；两页均渲染 Header 与 Footer。
  - 首次构建前，使用 curl -L -o 按指定文件名将「素材」中列出的全部图片下载至 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」要求编写 public/favicon.svg。两个 HTML 文件均设置 lang en、<meta name='theme-color' content='#F7F4EC'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>。页面标题：index.html 为 '<title>[FIRM] — [CITY]会计服务</title>'，booking.html 为 '<title>预约咨询 — [FIRM]</title>'。
  - 按「素材」要求在项目根目录编写 ASSETS.md。
  - dist/ 包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体文件、favicon.svg 与图片资源，总大小控制在 8 MB 以内。

## 变量
- [FIRM] — 事务所名称（默认值：「林实会计事务所」）。虚构事务所名称，用于字标、标题、页脚、邮箱（hello@ + 去除连字符的 firmSlug + .com）与 localStorage 键名。切勿使用真实事务所或连锁品牌。
- [CITY] — 所在城市（默认值：「江苏南京」）。事务所所在地，用于首屏、截止日期语境与页脚。可使用真实城市，街道地址须虚构。
- [BASE_FEE] — 基础费用（默认值：「220」）。个人简易报税的起步金额数字。src/lib/estimate.ts 中的所有估算区间均由此派生，建议保持在 150–400 之间。
- [FOCUS] — 核心业务方向（默认值：「税务申报与小微企业记账」）。一句简短的业务核心短语，主导首屏口号、服务双栏重心与其中一条信任声明。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/accounting-firm-website（默认：开启；删除本行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每条标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、排版与动效保持原样。
请将全部文案、图片路径与链接集中在同一个内容文件中（例如 `src/content.ts`），并按区块建立键值索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 纸白 `#F7F4EC` — 两个页面的主背景色。
- 账簿米 `#EFEAD9` — 交替区块背景（服务项目、费用估算器）、选项标签与悬停填充。
- 卡片白 `#FFFDF8` — 估算器面板、截止日期行、表单面板与确认卡片。
- 墨褐 `#26221A` — 标题、正文与图标颜色。
- 石板灰 `#6B675C` — 次级文字、图注、眉标与截止日期备注。
- 账簿绿 `#2E5641` — 主色调：标题点缀、主按钮、选中标签、台账线条与焦点环。
- 深森绿 `#21402F` — 悬停态与页脚背景。
- 雾绿 `#E4EBE2` — 选中标签底色、截止日期月份标记与浅底槽填充。
- 黄铜金 `#A87C2F` — 唯一强调色：估算区间数字、黄铜回形针细节、截止日圆点与键盘焦点点缀。
- 细线灰 `#DFD8C4` — 1px 发丝分隔线、卡片边框、输入框边框与台账线。

### 排版
- 展示字体：H1、H2、H3、服务标题、估算金额数字与字标：Libre Franklin (OFL)，字重 400/600
- 正文与界面：正文、眉标、按钮、标签、表单字段与图注；所有金额与日期使用等宽数字（tabular numerals）：IBM Plex Sans (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1160px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶规范：H1 clamp(40px, 6vw, 72px) Libre Franklin 600，行高 1.06；H2 clamp(28px, 3.8vw, 46px) Libre Franklin 600；H3 21px Libre Franklin 600；估算金额 Libre Franklin 600 40px 黄铜金等宽数字；导语 IBM Plex 400 17.5px / 1.65 墨褐 90%；正文 15.5px / 1.7（最大宽度 64ch）；眉标 IBM Plex 600 12px 大写、字距 0.16em 石板灰；图注 13px 石板灰；截止日行 IBM Plex 15px 配等宽日期。按钮：高 50px，IBM Plex 600 14px。主按钮：账簿绿填充、卡片白文字。次按钮：1px 账簿绿边框、账簿绿文字。输入框：高 50px，1px 细线灰边框、卡片白填充，聚焦态为绿色边框。全局焦点环：2px 账簿绿轮廓线配 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一使用 6px——呈现账簿般干练利落的边角。999px 仅用于胶囊标签、圆点与徽标。
- 动效：缓动函数：显现与区间变化使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。整体保持沉稳——财务页面绝不轻浮跳动。
- 动效：区块显现：由 <Reveal> 包裹的区块初始处于 opacity 0、translateY(12px)，进入视口 15% 时经 650ms --ease-out 落定（Motion whileInView，viewport once）。同级元素错峰 70ms。
- 动效：首屏：书桌照片在 2200ms 内从 1.03 缓慢缩至 1.0；标题平稳上浮；眉标旁的小号黄铜回形针细节单次旋转 6deg 入位。
- 动效：截止日台账：各行以 50ms 错峰显现；台账左侧竖线随页面滚动向下绘制（scaleY）；下一个即将到来的节点圆点填充黄铜金并轻柔脉动一次（减弱动态效果模式下关闭）。
- 动效：费用估算器：标签选中时于 150ms 内填充雾绿；每次区间变更时，上下限两个数字在 450ms --ease-io 内同步平滑滚动（等宽数字）；假设说明行随附表数量交叉淡入淡出。
- 动效：团队卡片：悬停上浮 2px，姓名缩写徽章浮现一圈黄铜金边框。
- 动效：预约页：日期标签选中时填充账簿绿；校验失败提交时横向轻晃 4px 并显示行内提示；提交后经 300ms --ease-io 切换至确认态——绘制一枚黄铜色「已预约」印章由 -5deg 旋至 -2deg 盖下，并呼应「手头有什么就带什么——鞋盒也欢迎。」
- 动效：链接：.link-draw 在悬停与 focus-visible 时于 280ms 内展开 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 关闭缩放、脉动、数字滚动与印章动画（直接呈现即时数值），仅保留颜色与边框悬停效果。同时在 index.css 中使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。
- 图像风格：沉稳纪实摄影，本模板专属定制、风格高度一致：柔和纸白窗光下的办公桌，摆放账簿、计算器、铅笔与咖啡——会计师肖像为在办公桌前的 AI 生成虚构人物（统一的温暖窗光与账簿般沉静氛围），作为占位肖像供真实事务所替换为自家团队照片；其余照片不出现人物且不含任何可读文字。所有照片使用 object-fit cover 及「素材」中指定的 object-position，6px 圆角、无阴影；铺于纸白底色上的照片配 1px 细线灰描边。图注采用 IBM Plex 13px 石板灰。代码绘制元素：回形针、截止日圆点、「已预约」印章、缩写徽章与 favicon。图标仅使用 lucide-react，描边宽度 1.75。

## 页面与区块
### 事务所首页（`index.html`）
1. **内容文件与文案规则** — 下述全部文案按默认值编写（[FIRM] = 林实会计事务所，[CITY] = 江苏南京，[BASE_FEE] = 220，[FOCUS] = 税务申报与小微企业记账）。将每条字符串、费用与列表集中置于 src/content.ts 并由此渲染；两个页面共用同一内容文件。若任意变量值变化，请相应重写首屏、服务、截止日、选项标签、团队与信任声明，使其契合新事务所且真实可信，同时保持相同结构与数量（2 个服务栏 × 4 项、8 条截止日、4 组选项标签、4 位会计师、4 条信任项）。所有数字均为虚构示例算法；截止日期均为通用周期日期，并标注「周期性节点——请向当地税务机关核对当期时间」。截止日台账（月份 · 节点名称 · 备注）：「一月 · 第四季度预缴截止」「假期把第四季度吃掉了——我们完全理解」；「三月 · 合伙与小型企业申报」「暴风雨前的片刻宁静」；「四月 · 个人年度汇算申报」「年度重头戏；延期申请几分钟搞定」；「六月 · 第一季度预缴」「给财务来一场春季大扫除」；「九月 · 第二季度预缴与延期企业申报」「最容易被遗忘的截止日」；「十月 · 延期个人申报」「最后补交机会，绝不说教」；「十二月 · 第三季度预缴」「赶在节庆甜点出炉之前」；「全年 · 月度结账记账」「每月 10 号准时结账，刻意追求波澜不惊」。团队成员：「RA」鲁思·阿比奥耶「事务所合伙人 · 小微企业与薪酬」「十五年从业经验，她的表格模板都有忠实拥趸。」；「MC」马库斯·陈「税务经理 · 个人客户」「把税法当闲书读，再翻译成大家都听得懂的话。」；「DP」迪·帕特尔「资深会计师 · 审计与旧账清理」「鞋盒票据驯服师。」；「JO」乔纳斯·奥卡福「记账师 · 月度常年客户」「比你的银行还了解你的账本。」会计师肖像为匹配默认名单的 AI 生成虚构人物（不形似任何真人）；alt 均保持标明为「虚构会计师」。
   布局：无
   动效：无
2. **页眉（全站共用）** — 左侧：字标「[FIRM]」（Libre Franklin 600 20px），下方配「会计服务 · [CITY]」（10px 大写石板灰），链接至 ./index.html。右侧导航（IBM Plex 600 14px）：「服务项目」→ ./index.html#services、「税务日历」→ ./index.html#deadlines、「费用估算」→ ./index.html#fees、「专业团队」→ ./index.html#team；另配账簿绿按钮「预约咨询」→ ./booking.html。820px 以下仅展示字标与预约按钮。
   布局：吸顶置顶，高 72px，纸白/95% 背景模糊，细线灰底边框。
3. **首屏** — 双栏布局。左侧：眉标「[CITY]会计服务，明明白白」；H1「把你的账目，」/「*理得井井有条。*」；导语（最大宽度 520px）：「[FIRM] 用人话做好 [FOCUS]：开票前先把问题讲清，签约前先把区间写明，拿来一整鞋盒票据我们也绝不皱眉。」；主按钮「预约免费咨询」→ ./booking.html，次按钮「试算参考费用」→ #fees；三条带绿色勾选图标的简明承诺：「免费 30 分钟咨询」「费用区间提前书面告知」「延期申报几分钟办妥」。右侧：desk-ledger.webp（4:3），配图注「四月十三日的鲁思办公桌——一如既往地从容」。
   布局：纸白背景，顶部垂直内边距 104px；左占 6 栏，右占 5 栏并向右偏移 1 栏。
4. **服务项目** — 区块 id='services'。眉标「我们的服务」与 H2「清清楚楚两栏，绝无隐藏费用。」ServiceColumns：「个人客户」——「个人年度报税」「$[BASE_FEE] 起 · 一次沟通即可完成」；「租金与投资收益」「查看资料后给出书面区间」；「跨地区多地申报」「哪怕组合再复杂也能搞定」；「历史申报更正」「温和地把过去理顺」。「小微企业」——「月度代理记账」「每月 10 号准时结账，稳健如常」；「薪酬核算」「发薪、申报与年度薪资表全包」；「企业所得税申报」「$480 起 · 账目整洁或鞋盒散票皆可」；「旧账清理与补记」「按鞋盒体量友好报价」。底部说明：「每项委托均以书面报价区间为起点——账单绝不会给你惊吓。」
   布局：账簿米背景。双栏间距 24px；行间以发丝线分隔，价格与说明采用等宽 IBM Plex 13px 石板灰，服务名称使用 Libre Franklin 600 17px。
5. **截止日台账** — 区块 id='deadlines'。眉标「全年节点在册」与 H2「这些截止日我们盯着，你安心睡个好觉。」台账共八行（月份采用账簿绿 600 12px 大写，节点名称 IBM Plex 600 15px，备注 13.5px 石板灰，配黄铜金圆点），下一个即将到来的节点以雾绿高亮底色突出，并标注「下一节点——建议提前一周预约」。底部注脚：「以上为通用周期性节点——请向当地税务机关核对当期准确日期。」
   布局：纸白背景。台账采用卡片白列表形态，左侧配随滚动绘制的竖线；容器最大宽度 760px；行高 56px 并以发丝线分隔。
6. **费用估算器** — 区块 id='fees'。眉标「大致费用参考」与 H2「见面之前，先心里有数。」卡片白面板上的估算器包含三组 ChipGroups：申报人类型（「个人」/「小微企业」）；复杂程度（「简单清晰」/「中等复杂」/「鞋盒票据」）；附表项目（多选：「租金收入」/「股票与加密资产」/「雇员薪酬」/「销售税」/「跨地区申报」）；RangePanel 显示「$[BASE_FEE] – $253」（Libre Franklin 600 40px 黄铜金等宽数字），附带假设说明「示例算法：基数 + 复杂系数 + 每项附表 $45，上下浮动 15%。正式咨询结束时我们会给出书面区间，绝不凭空估算。」以及主按钮「预约咨询」→ ./booking.html。
   布局：账簿米背景。面板最大宽度 680px，内边距 28px；标签自动换行；面板内以一行克制小字实时回显当前已选项（如「个人 · 中等复杂 · 股票、雇员薪酬」）。
7. **专业团队与信任声明** — 区块 id='team'。眉标「我们四位」与 H2「电话打过来，总会有人回复。」AccountantCards 配 AI 生成的职业肖像（4:3）——置身事务所沉静账簿世界的虚构会计师：1) acct-ruth.webp，alt「办公桌前的鲁思，虚构会计师」——保留小号「RA」角标——鲁思·阿比奥耶「事务所合伙人 · 小微企业与薪酬」「十五年从业经验，她的表格模板都有忠实拥趸。」；2) acct-marcus.webp，alt「正在核对报表的马库斯，虚构会计师」——马库斯·陈「税务经理 · 个人客户」「把税法当闲书读，再翻译成大家都听得懂的话。」；3) acct-dee.webp，alt「手捧票据盒的迪，虚构会计师」——迪·帕特尔「资深会计师 · 审计与旧账清理」「鞋盒票据驯服师。」；4) acct-jonas.webp，alt「正在做月度结账的乔纳斯，虚构会计师」——乔纳斯·奥卡福「记账师 · 月度常年客户」「比你的银行还了解你的账本。」下方接 TrustStrip，四条带绿色勾选图标的承诺：「持证执业会计师与税务代理（虚构资质示例，遵循真实专业标准）」「电子申报与加密文档传输门户」「包含稽查协助，绝不坐地加价」「白话版委托协议，条款一目了然」。
   布局：暖白背景。4 列网格间距 20px；卡片采用卡片白底色与细线灰边框：顶部为 4:3 肖像，角落配 24px 缩写小徽章，姓名 Libre Franklin 600 18px，职务 12px 大写石板灰，一句话简介 14px 石板灰；信任声明为上下发丝线界定的一行。
8. **页脚** — 深森绿背景，纸白色调文字。三栏布局：1) 字标 +「[FIRM]」，下方「会计服务 · [CITY] · 始于井井有条的那一年」。2)「办公室」：「雪松街 240 号，[CITY]」、hello@ + emailDomain、「(919) 555-0164」。3)「办公时间」：「周一至周五 9–5，报税季忙完为止」；「晚间可预约」。底部一行：「© [FIRM]。估算金额仅为示例区间；截止日期为通用周期参考。」
   布局：上下内边距 64px，3 栏排布，底部版权行位于纸白/15% 分隔线下方 32px。768px 以下纵向堆叠。

### 咨询预约（`booking.html`）
1. **预约表单** — 页头区：眉标「免费咨询」，H1「三十分钟，什么都可以带来。」导语「咖啡算我们的。无论是那一鞋盒票据、半成品表格，还是税务局寄来的未拆封信件——这周我们已经见过好几回。」卡片白面板上的 BookingForm 包含：TopicSelect（「个人年度报税」/「企业记账」/「一封让人紧张的来信」/「先聊聊理理头绪」）；DayChips（未来 7 个工作日，含周六上午，周日标示「休息」）；姓名与邮箱；备注 textarea（占位符「任何有助于我们提前准备的信息——或者什么都不写，直接把盒子抱来。」）；主按钮「提交咨询预约」，配说明「仅保存在当前浏览器——真实网站会将需求发至事务所邮箱，此处不会向外发送任何信息。」确认态展示绘制的「已预约」黄铜印章、「谢谢你，[NAME]。」、「我们将通过邮件确认 [DAY] 的会面时间——手头有什么就带什么，鞋盒也欢迎。」，回显所选咨询主题，并提供「修改我的预约」返回预填表单。状态持久化于 localStorage。
   布局：纸白背景配顶部账簿米色带；表单面板最大宽度 640px，内边距 28px，细线灰边框；560px 以下姓名与邮箱双列改为堆叠。
2. **安心承诺与收尾** — 三条带绿色勾选图标的克制提示：「咨询当天不收取任何费用——永远先给书面区间」「你的全部资料仅保存在加密门户」「仅发送一封跟进邮件，绝不电话轰炸」。居中收尾句：「那只鞋盒已经等了这么久。在 [DAY] 花三十分钟，就能彻底放下心来。」
   布局：承接账簿米色带；三条承诺横向排布，收尾句位于下方 40px。

## 素材
- 图片：本设计专属模板照片（可随本模板自由再分发）。请使用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/968213ab-8b8f-462d-a95b-9669f6107855/desk-ledger.webp → public/images/desk-ledger.webp（首屏；object-position 50% 55%；alt「一张沉静的办公桌，摆放着账簿笔记本、计算器与铅笔」）；https://media.vibefather.ai/assets/968213ab-8b8f-462d-a95b-9669f6107855/shoebox.webp → public/images/shoebox.webp（服务区配图；alt「放在椅子上的一纸盒票据，安静等候整理」）；https://media.vibefather.ai/assets/968213ab-8b8f-462d-a95b-9669f6107855/acct-ruth.webp → public/images/acct-ruth.webp（团队卡片鲁思；alt「办公桌前的鲁思，虚构会计师」）；https://media.vibefather.ai/assets/968213ab-8b8f-462d-a95b-9669f6107855/acct-marcus.webp → public/images/acct-marcus.webp（团队卡片马库斯；alt「正在核对报表的马库斯，虚构会计师」）；https://media.vibefather.ai/assets/968213ab-8b8f-462d-a95b-9669f6107855/acct-dee.webp → public/images/acct-dee.webp（团队卡片迪；alt「手捧票据盒的迪，虚构会计师」）；https://media.vibefather.ai/assets/968213ab-8b8f-462d-a95b-9669f6107855/acct-jonas.webp → public/images/acct-jonas.webp（团队卡片乔纳斯；alt「正在做月度结账的乔纳斯，虚构会计师」）。共六个文件。
- 图片：在项目根目录编写 ASSETS.md 表格，列明 path、source URL、author 与 license——每张照片占一行（来源写「media.vibefather.ai, made for this template」，作者「VibeFather」，许可「Distributed with the template」），另为 @fontsource/libre-franklin、@fontsource/ibm-plex-sans（OFL-1.1）与 lucide-react（ISC）各列一行。切勿用图库网站或含真实人脸、手部或可读文字/表单的图片替换模板照片。
- 图标：仅使用 lucide-react：Calculator、CalendarDays、Check、FileText、Users、ClipboardCheck、Phone、Mail、ArrowRight、Coffee。描边宽度 1.75，尺寸 16–24px，颜色继承文本。回形针、截止日圆点、「已预约」印章、缩写徽章与 favicon 均采用代码绘制 SVG——绝不使用任何真实行业协会标志。public/favicon.svg：viewBox 0 0 32 32，一个 rx 6、填充 #2E5641 的 32×32 矩形，内部绘制纸白（#F7F4EC）账簿横线图形（三条横线），底线末尾点缀一枚黄铜金（#A87C2F）对勾。不设其他 Logo：事务所名称始终以纯排版字体呈现。
- 字体：按「初始化与配置」要求安装 @fontsource/libre-franklin 与 @fontsource/ibm-plex-sans，并在 src/fonts.ts 中导入。Vite 会自动将 woff2 文件打包进 dist/。
- 图片：代码绘制元素包括回形针、截止日圆点与台账线、「已预约」印章、缩写圆章、标签与 favicon。除所列照片外不添加其他位图，不使用插画，不使用地图瓦片。

## 禁忌事项
- 无后端、无表单提交、不向任何 API 发起 fetch：费用估算器为 src/lib/estimate.ts 中的纯客户端计算并明示假设；预约表单仅保存在本地浏览器并如实说明。
- 每个站内链接必须指向明确文件名（./index.html、./index.html#services、./index.html#deadlines、./index.html#fees、./index.html#team、./booking.html）——绝不指向裸目录。
- 全部资源自托管：字体通过 Fontsource 引入，图标使用 npm 包或内联 SVG，图片下载至 public/images/。禁用任何 CDN <script> 或 <link> 标签、Google Fonts 与统计代码。
- 生产构建需压缩混淆、无 source map、不将 src/ 复制进 dist/，仅需单一命令 npm run build，dist/ 产物控制在 8 MB 以内。
- 禁止使用真实事务所名称、真实执业证号或行业协会名称（仅用通用持证表述与虚构团队）；截止日期标注为周期性通用节点并提示向税务机关核实；除指定的虚构肖像外不使用含人脸、手部或可读表单的照片。
- 页面任何位置均不出现具体年份或日历日期；截止日台账仅展示按月标注的周期性节点，绝不展示当年的真实日历或当天日期。
- 除可选的页脚鸣谢链接外，站点内绝不提及 VibeFather 或其他品牌；全部文案均为原创虚构内容（英文原版为美式英语，本地化时采用自然地道的简体中文）。
- 严格遵循 prefers-reduced-motion：关闭脉动、数字滚动与印章动画（直接呈现即时数值），仅保留颜色与边框悬停效果。
- 网站须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；标签、下拉与表单均支持纯键盘操作并带清晰焦点环。
- 保持文案平实直白：绝不出现 lorem 占位符或「协同赋能金融解决方案」式空话；所有费用、截止日与文案均统一存放在 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/accounting-firm-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申请：https://vibefather.ai/takedown
