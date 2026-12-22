> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑客松活动页

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [EVENT] 打造一个单页活动网站——这是一场围绕「[SCENE]」展开、于 [DATE] 启动的 36 小时黑客松：包含实时倒计时、三个奖项赛道、完整日程表、四位评委介绍、赞助商展示带、常见问题解答与纯客户端报名表单。全站仅有一个页面 index.html，一切均在浏览器中运行。

- 目标受众：在一个标签页里就决定是否要献出一个周末的在校学生与初阶开发者：他们最关心的是赛道方向、关键规则（组队、硬件、睡眠安排），以及两分钟就能填完的报名表。
- 核心目标：促成报名。访客在十秒内看到倒计时与「立即报名」；两分钟内选好赛道并提交表单。
- 语气风格：熬夜灌满咖啡但温和友善：终端式简写表达，零企业官腔，再来一个关于凌晨三点调试代码的冷笑话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 'motion/react' 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目（若最新模板升级了主版本则锁定对应版本），全站仅保留一个真实 HTML 页面：index.html（入口为 src/main.tsx）。
  - vite.config.ts：设置 base 为 './'，plugins 为 [react()]，build 为 { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。严禁将 src/ 复制进 dist/。
  - 通过 PostCSS 配置 Tailwind 3.4，content 设为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部色彩按短横线命名加入 theme.extend.colors（shell、panel、panel-2、line、bone、mist、lime、lime-deep、lime-mist、amber、violet、slateink、good），并配置 fontFamily：display 为 ['Space Grotesk Variable', 'system-ui', 'sans-serif']，sans 为 ['Inter Variable', 'system-ui', 'sans-serif']，mono 为 ['JetBrains Mono', 'ui-monospace', 'monospace']。将 borderRadius.DEFAULT 设为 8px，并添加 maxWidth { container: '1160px' }。
  - 在 src/fonts.ts 中导入 '@fontsource-variable/space-grotesk'、'@fontsource-variable/inter' 以及 '@fontsource/jetbrains-mono/400.css' 和 '500.css'；从入口文件引入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（活动名称、主题短语、日期字符串、赛道、日程区块、评委、赞助商等级、FAQ 问答及全部文案，均带完整类型定义）、src/lib/brand.ts（eventSlug 为 [EVENT] 转小写并将每段连续非字母数字字符替换为 '-'，emailDomain 为去掉连字符的 eventSlug 加上 '.dev'）、src/lib/countdown.ts（解析 [DATE]；timeLeft(target) → { days, hours, minutes, seconds, done }）、src/lib/storage.ts（使用 try/catch 包裹的安全 localStorage 读写工具，键名为 eventSlug + ':reg'）。
  - 状态管理：src/store/reg.ts 作为轻量级外部状态库（useSyncExternalStore），持有 { name, email, track, teamSize, sent } 并持久化至 localStorage；时钟 Hook 每秒跳动一次（属于信息更新，即使开启减弱动效仍持续运行）。
  - src/components/ 目录下的组件：Header.tsx（Wordmark、RegisterButton）、Countdown.tsx（CountCell.tsx）、Hero.tsx（BracketTitle.tsx —— 用等宽方括号包住大标题）、Tracks.tsx（TrackCard.tsx）、Schedule.tsx（BlockRow.tsx）、Judges.tsx（JudgeCard.tsx）、Sponsors.tsx（TierRow.tsx、TileChip.tsx）、Register.tsx（TrackSelect.tsx、TeamSizeSelect.tsx、Field.tsx）、Faq.tsx（FaqRow.tsx）、Footer.tsx。由 src/pages/Event.tsx 组合渲染。
  - 倒计时归零后的结束态：首屏文案切换为「比赛已开场——Wi-Fi 密码写在白板上（示例）。」，报名按钮切换为「加入赛后回顾名单」。
  - 报名表单：姓名、电子邮箱、TrackSelect（三个赛道）、TeamSizeSelect（单人 / 2 人 / 3 人 / 4 人）；失焦时执行行内校验（字段下方显示琥珀黄提示文字）；提交成功后淡入切换至绿色确认面板：「报名成功——仅保存在当前浏览器中；真实活动会由 hello@」+ emailDomain +「发出确认邮件。」
  - 首次构建前，使用 curl -L -o 按「素材」中给出的精确文件名将所有图片下载至 public/images/。构建过程本身不得发起任何网络请求。
  - 按「素材」说明创建 public/favicon.svg。index.html 设置 lang 为 zh-CN（或 en），包含 `<meta name='theme-color' content='#0A0F0C'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[EVENT] — 36 小时黑客松</title>`。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 仅包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与四张肖像照，总大小控制在 8 MB 以内。

## 变量
- [EVENT] — 活动名称（默认："Nightcompile"）。虚构黑客松的单字/单词名称，用于字标、页面标题、括号标题与邮箱（hello@ + 去连字符的 eventSlug + '.dev'）。绝不使用真实活动名称。
- [DATE] — 启动日期（默认："February 19, 2027"）。倒计时瞄准的完整未来日期，格式如 'February 19, 2027'。须保持为未来日期；该日期本身不会直接印在页面上。
- [SCENE] — 创作主题短语（默认："让校园生活少一点混乱的小工具"）。一句简洁短语，点明选手要打造什么。需同步重写 H1、赛道简介、日程演示名与 FAQ，使整场活动言之有物，保持具体落地。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/hackathon-event-page（默认：开启；删除此行即可移除）

下方「页面与区块」中的文案均按默认值撰写。如果你使用了不同的变量值，请同步重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分组键值，方便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 终端壳黑 `#0A0F0C` — 页面背景——带一丝幽绿底调的近黑色。
- 暗绿面板 `#101812` — 卡片、日程行、表单面板底色。
- 抬升面板 `#16211A` — 悬停填充、抬升层级面板、下拉选择框。
- 细线绿灰 `#23322A` — 1px 细分割线：边框、表格行线、分隔符。
- 骨白 `#ECF2EC` — 主要正文与标题文字。
- 雾灰 `#8FA093` — 次要文字、眉标、日程时间。
- 电光酸橙 `#A8E63C` — 全站唯一高亮电光强调色：倒计时数字、主按钮、赛道奖金数字、焦点外框、激活态。
- 深酸橙 `#7FB92A` — 主按钮悬停与按压态。
- 酸橙薄雾 `#1D2A16` — 标签填充、已选赛道底色、一档赞助商铭牌底色。
- 琥珀黄 `#E0A93C` — 表单校验提示与「小憩」日程类型标签。
- 紫罗兰 `#8A7BE8` — 「补给」日程类型标签与其中一位评委角色强调色——克制使用。
- 岩墨 `#0C1408` — 酸橙填充底色上的深色文字。
- 确认绿 `#7FBF6A` — 报名成功面板与已报名状态。

### 字体排版
- 展示标题：H1、赛道标题、评委姓名、字标 — Space Grotesk：Space Grotesk (OFL)，字重 500/700
- 正文与界面：正文、表单、FAQ — Inter：Inter (OFL)，字重 400/500/600
- 等宽字体：倒计时、日程时间、括号、标签 — JetBrains Mono：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基础网格。容器最大宽度 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。区块纵向内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 为 clamp(44px, 7vw, 84px) Space Grotesk 700 行高 1.02；H2 为 clamp(26px, 3.6vw, 40px) Space Grotesk 700；倒计时数字为 JetBrains 500 48px 等宽数字配 11px 大写雾灰标签；赛道标题 Space Grotesk 700 22px；奖金数字 Space Grotesk 700 30px；正文 15.5px / 1.7；眉标等宽 12px 大写字距 0.14em 雾灰；日程时间等宽 13px。按钮：高 48px，Inter 600 14px；主按钮电光酸橙底配岩墨文字，次按钮 1px 细线绿灰边框配骨白文字。输入框/选择器：高 48px，抬升面板底，1px 细线绿灰边框，聚焦时变为电光酸橙边框 + 2px 偏移光环。全局焦点环：2px 电光酸橙外轮廓，偏移 3px。
- 圆角：卡片、面板、按钮、输入框 8px；日程行 4px；标签芯片与胶囊 999px。
- 动效：缓动曲线 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。终端般干脆利落：除区块显现外，没有任何过渡超过 400ms。
- 动效：区块显现：进入视口 15% 时上浮 10px 耗时 500ms（Motion whileInView，仅触发一次）；同级元素错峰 60ms。
- 动效：首屏：标题两侧的等宽方括号先展开绘制（各自平移 8px，240ms），随后大标题落稳；眉标下方的细酸橙线脉冲闪烁一次。
- 动效：倒计时：数字即时切换（信息属性，保持等宽占位不跳动）；归零时整行以 300ms 淡入切换为开场状态行。
- 动效：赛道卡片：悬停上浮 3px 同时奖金数字点亮为纯电光酸橙；推荐赛道常驻 1.5px 电光酸橙边框。
- 动效：日程表：各行错峰 40ms 显现；区块类型标签（开发 BUILD / 补给 FOOD / 小憩 SLEEP / 路演 DEMOS）按各自色系着色；悬停时填充抬升面板底色。
- 动效：评委：肖像从 1.04 倍缩放回稳，错峰 80ms。
- 动效：报名区：字段错误提示以 160ms 淡入；成功面板以 260ms 交叉淡入；提交按钮的酸橙底色在悬停时加深。
- 动效：链接：.link-draw 在悬停与 keyboard focus-visible 时用 240ms 生长出一条 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 关闭显现动画、括号绘制与肖像缩放；倒计时保持跳动；颜色悬停反馈保留。结合 index.css 中的 CSS @media 与 Motion 的 useReducedMotion 实现。
- 图像风格：四张评委肖像，均为风格统一的 AI 生成虚构人物：近黑背景下的低调布光配电光酸橙轮廓光，连帽衫、T 恤混搭西装外套，神情从容笃定，年龄与族裔多元（一位 30 多岁的拉丁裔女性、一位 50 岁左右的白人男性、一位 20 多岁的南亚裔男性、一位 40 岁左右的黑人女性），不与任何真实人物雷同。画面无可读文字、无 Logo、无挂绳或工牌。肖像采用 object-fit cover、8px 圆角、1px 细线绿灰描边。赞助商展示带采用纯排版通用风格：分三档排列字标式文字铭牌（不使用 Logo——全部为虚构名称纯字体排布）。图标仅用 lucide-react，描边宽度 1.75。站点图标为代码绘制 SVG。

## 页面与区块
### 活动主页（`index.html`）
1. **内容文件与文案规范** — 以下全部文案基于默认值编写（[EVENT] = Nightcompile，[DATE] = February 19, 2027，[SCENE] = 让校园生活少一点混乱的小工具）。将每一条文案、赛道、日程区块、评委、赞助商档位与 FAQ 问答存入 src/content.ts 并由此渲染。若任意变量发生变更，请同步重写 H1、赛道简介、日程演示名称、评委一句话简介与 FAQ 以贴合新主题，但保持数量不变（3 个赛道、12 个日程区块、4 位评委、3 档赞助商、5 条 FAQ）。赛道（名称 · 简介 · 示例奖金）：「校园日常」·「课表、洗衣机排队，以及失控的班级群」·「$1,500（示例）」；「高效学习」·「能自动建索引的笔记，和真正懂你的闪卡」·「$1,500（示例）」；「脑洞外卡」·「任何能让同学笑出声的作品——按欢呼分贝评奖」·「$500（示例）」（推荐标签：「最有趣」）。日程（时间 · 标题 · 类型）：「周五 18:00」·「入场签到、连 Wi-Fi、以及关于睡袋的善意谎言」FOOD；「周五 19:00」·「开场仪式 + 赛道宣讲」BUILD；「周五 20:00」·「自由组队；零食开抢」BUILD；「周五 22:00」·「导师巡场答疑开启」BUILD；「周六 00:00」·「午夜检查点；咖啡社交时间」FOOD；「周六 03:00」·「静谧一小时（摸黑调试代码）」BUILD；「周六 08:00」·「早餐补给；站立拉伸」FOOD；「周六 12:00」·「导师巡场；路演彩排」BUILD；「周六 16:00」·「官方推荐午睡窗口」SLEEP；「周六 20:00」·「演示演讲冲刺训练营」BUILD；「周日 09:00」·「最终提交截止；拼出演示稿」BUILD；「周日 12:00」·「现场演示、评委点评、热烈掌声」DEMOS。评委（姓名 · 身份 · 一句话简介）：「罗莎·德尔加多（Rosa Delgado）」·「研发工具团队首席工程师」·「只做大家用过就会一直留着的命令行工具」；「亨德里克·沃斯（Hendrik Vos）」·「计算机系半退休教授」·「打分很温和，但总会抛出一个直击要害的问题」；「阿琼·梅塔（Arjun Mehta）」·「Nightcompile 首届校友」·「当年靠一款洗衣房提醒应用夺冠，如今深耕金融科技」；「泰莎·博阿滕（Tessa Boateng）」·「校园软件工作室创始人」·「只要现场演示打动她两次，她就敢投资」。赞助商档位：一档（KEYSTONE）「冷萃云（Coldbrew Cloud）」；二档（KETTLE）「零食栈（Snackstack）」+「代码脑（Gitmind）」；三档（BREW）「纸迹出版（Papertrail Press）」+「独眼镜片（Cyclops Lenses）」+「宿舍搭档（Hallmate）」——全部为纯字体排布的虚构文字铭牌，绝无 Logo。FAQ：「队伍人数限制？」·「1 到 4 人均可，也热烈欢迎单枪匹马的独行侠。」；「硬件设备怎么算？」·「自带设备不限；前台也可借用类 Arduino 开发套件（示例）。」；「睡觉怎么安排？」·「现场设有官方午睡室以及周六专属小憩时段，请务必善用。」；「代码版权归谁？」·「100% 归你所有，我们只负责为你欢呼。」；「报名收费吗？」·「全程免费且包餐食；提前报名只是为了方便我们统计三明治份数。」所有姓名、奖金与规则均为虚构示例内容。
   布局：不适用
   动效：不适用
2. **页眉** — 左侧：置于等宽方括号内的字标「[EVENT]」（Space Grotesk 700 19px 骨白），下方小字「36 小时黑客松」（10px 等宽大写雾灰）。右侧导航（Inter 500 14px）：「赛道」→ #tracks、「日程」→ #schedule，以及紧凑主按钮「立即报名」→ #register。720px 以下仅保留字标与报名按钮。
   布局：顶部粘性定位，高 64px，92% 不透明度终端壳黑底配背景模糊，底部 1px 细线绿灰边框。
3. **首屏** — BracketTitle：用超大号电光酸橙等宽方括号包裹展示主标题 H1「[EVENT]」；导语「用 36 小时打造[SCENE]。22:00 导师巡场，周日正午现场演示，三明治按人头备足（示例）。」下方为倒计时组件（四个 CountCell —— 天 DAYS / 时 HOURS / 分 MINUTES / 秒 SECONDS —— 电光酸橙数字配细线分隔）。行动按钮行：主按钮「报名参加 [EVENT]」→ #register，次按钮「查看赛道」→ #tracks。最下方为一行等宽状态提示「> 周五 18:00 开放入场 · 全程线下 · 示例活动」并附带闪烁终端光标（减弱动效下光标停止闪烁）。
   布局：终端壳黑背景，倒计时后方叠加 12% 不透明度的柔和酸橙径向辉光；居中单列最大宽度 760px；顶部内边距 120px。
4. **赛道** — 区块 id='tracks'。眉标「三大赛道」；H2「选一条赛道，或者自创一条。」三张 TrackCard：赛道标题、简介、奖金数字（雾灰小字附注「（示例）」）、标签行（「导师辅导」「新手友好」——外卡赛道额外带电光酸橙「最有趣」标签）。卡片悬停上浮；脑洞外卡赛道常驻推荐用酸橙边框。
   布局：桌面端 3 列间距 24px（860px 以下转为 1 列）。
5. **日程表** — 区块 id='schedule'。眉标「36 小时赛程」；H2「咖啡社交全包。」暗绿面板上的十二行 BlockRow：时间（等宽 13px 雾灰，固定宽 96px）、环节标题（Inter 500 15px 骨白），以及类型标签（BUILD 酸橙薄雾底配细线；FOOD 紫罗兰色调；SLEEP 琥珀黄色调；DEMOS 电光酸橙填充配岩墨字）。下方附注：「以上为示例赛程——但大门真的会在 18:00 准时敞开（示例）。」
   布局：阅读列最大宽度 820px；单行 8px 圆角、10px 内边距；单列纵向排列。
6. **评委阵容** — 区块 id='judges'。眉标「评审团」；H2「四位真正把产品做出来的实干派。」四张 JudgeCard：3:4 肖像照、姓名（Space Grotesk 700 18px）、身份（13px 电光酸橙）、一句话简介（Inter 14.5px 雾灰）。底部说明：「占位肖像——均为 AI 生成的虚构人物。」
   布局：4 列间距 24px（1024px 以下 2 列，640px 以下 1 列）。
7. **赞助商** — 区块 id='sponsors'。眉标「支持伙伴（示例）」；H2「只放名字，不贴标志。」三行 TierRow：左侧或上方等宽档位标签（KEYSTONE / KETTLE / BREW），搭配铭牌芯片——虚构名称以 Space Grotesk 字标风格排印在暗绿面板芯片上（一档采用酸橙薄雾底且尺寸更大）。说明文字：「均为虚构赞助商；正式活动将在此展示真实合作方标识。」
   布局：阅读列最大宽度 860px；各档位纵向堆叠，铭牌在行内居中排列。
8. **报名表单** — 区块 id='register'。顶部带 1px 电光酸橙饰线的宽幅暗绿面板卡片：左侧为眉标「活动报名」、H2「两分钟填完，然后开写代码。」、说明正文「姓名、邮箱、赛道、组队人数——这就是全部表单。全程免费、包餐食、代码完全归你（示例规则）。」，以及诚实提示「本演示站仅在当前浏览器中保存你的报名信息。」右侧按「项目配置」构建表单并配主按钮「算我一个」。提交后切换为绿色确认面板；若倒计时已归零则显示赛后回顾名单文案。
   布局：终端壳黑背景；卡片最大宽度 1040px，两列布局内边距 40px（900px 以下上下堆叠）。
9. **常见问题与页脚** — 五条可展开的 FaqRow（加号旋转为叉号），铺设在暗绿面板行上。页脚：左侧为字标 + 'hello@' + emailDomain；右侧为「© [EVENT]。一场虚构的黑客松；但对三明治的热爱货真价实。」以及指向 https://vibefather.ai 的「Built with a VibeFather template」链接（或随 [CREDIT] 控制）。
   布局：FAQ 单列最大宽度 760px；页脚高 72px，顶部 1px 细线绿灰边框。

## 素材
- 图像：专为本设计制作的模板肖像（可随本模板自由再分发），全部为 AI 生成的虚构人物，不与任何真实个人雷同。请使用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/2ec629bd-055b-454e-9791-702acdfa3995/judge-rosa.webp → public/images/judge-rosa.webp（评委 1；alt「评委 Rosa Delgado 肖像」）；https://media.vibefather.ai/assets/2ec629bd-055b-454e-9791-702acdfa3995/judge-hendrik.webp → public/images/judge-hendrik.webp（评委 2；alt「评委 Hendrik Vos 肖像」）；https://media.vibefather.ai/assets/2ec629bd-055b-454e-9791-702acdfa3995/judge-arjun.webp → public/images/judge-arjun.webp（评委 3；alt「评委 Arjun Mehta 肖像」）；https://media.vibefather.ai/assets/2ec629bd-055b-454e-9791-702acdfa3995/judge-tessa.webp → public/images/judge-tessa.webp（评委 4；alt「评委 Tessa Boateng 肖像」）。共四个文件。
- 图像：在项目根目录编写 ASSETS.md，以表格形式记录路径、来源 URL、作者与许可协议——每张肖像一行（来源填写 'media.vibefather.ai, made for this template'，作者 'VibeFather'，许可 'Distributed with the template'），并补充 @fontsource-variable/space-grotesk、@fontsource-variable/inter、@fontsource/jetbrains-mono (OFL-1.1) 与 lucide-react (ISC) 的条目。文中须明确说明肖像为 AI 生成的虚构占位人物、赞助商名称为虚构内容。
- 图标：仅限使用 lucide-react：ArrowRight、Check、Coffee、Cpu、MoonStar、Plus、Users。描边宽度 1.75，尺寸 14–20px，颜色继承父级。public/favicon.svg：viewBox 0 0 32 32，32x32 圆角方块填充 `#0A0F0C`，配 1.5px `#A8E63C` 边框，居中绘制一个酸橙色终端尖括号 '>'。无任何品牌 Logo。
- 字体：安装 @fontsource-variable/space-grotesk、@fontsource-variable/inter 与 @fontsource/jetbrains-mono，并按「项目配置」在 src/fonts.ts 中引入。Vite 会将 woff2 文件打包进 dist/。

## 禁忌事项
- 无后端、无表单远程提交、无 API fetch 请求：报名信息仅保存于 localStorage 且文案如实告知；所有「示例」标注须完整保留。
- 所有内部链接必须指向具体文件名或页内锚点（./index.html、#tracks、#register）——绝不指向裸目录；全站严格保持单一页面。
- 严禁出现真实黑客松、赞助商、活动平台（MLH、Devpost）或其商标：活动名、赞助商、奖金与评委均须虚构；赞助商铭牌仅以字标风格纯排版呈现，严禁使用 Logo。
- 评委均为 AI 生成的虚构人物，年龄与族裔多元，不与任何真实个人相似；肖像中不得出现挂绳或工牌。
- 严禁将虚构奖金额度包装成真实承诺——须附带「（示例）」字样；FAQ 中的费用说明保持免费但虚构的口吻。
- 倒计时仅针对 [DATE] 变量运转；除示例日程的星期与时刻标签外，页面不得出现其他具体日期、宣称性时间或年份。
- 全面自托管资源：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，肖像下载至 public/images/。禁用任何 CDN `<script>` 或 `<link>` 标签、禁用 Google Fonts、禁用统计脚本。
- 生产构建：代码压缩、不输出 source map、不将 src/ 复制进 dist/，通过单条命令 npm run build 完成，dist/ 输出控制在 8 MB 以内。
- 除页脚署名链接外，站内正文不得提及 VibeFather；所有文案均为原创虚构内容。
- 严格尊重 prefers-reduced-motion：关闭显现动画、括号绘制与光标闪烁；倒计时保持运行，全部交互照常可用。
- 页面须在 1440x900 桌面端与 390x844 移动端均实现零控制台报错；导航、倒计时、表单、FAQ 与按钮须支持纯键盘操作且焦点轮廓清晰可见。

---
— Prompt by VibeFather · https://vibefather.ai/t/hackathon-event-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
