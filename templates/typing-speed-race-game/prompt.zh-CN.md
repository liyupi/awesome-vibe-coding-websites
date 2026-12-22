> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 打字竞速游戏

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 构建一款完整的单页打字竞速游戏，配备标语 [TAGLINE]、原创段落合集 [PASSAGE_PACK] 以及按恒定配速推进的幽灵对手 [GHOST_NAME]。访客通过敲击文本段落驱动电光青赛车与幽灵车竞速，界面提供实时 WPM 与准确率统计、清晰的错误字符反馈、三档难度等级、本地个人最佳纪录，以及可下载的成绩分享卡。将所有变量值、界面文案、难度定义与竞速段落统一写入 `src/content.ts`。下方默认文案精准可用；变量变更时，须重写全部段落与依赖文案以契合新设定，同时完整保留布局、交互模型与视觉系统。

- 目标受众：学生、打字练习者、在课堂组织短时挑战的教师、想在编码间隙活动手指的开发者，以及无需注册即可直接开玩技能型小游戏的休闲玩家。
- 核心目标：让访客在首屏即可看懂规则并一键开赛，获得准确且跟手的输入反馈，跑完完整赛程，并沉淀可信赖的本地成绩记录与便携式成绩分享卡。所有控件须在纯静态环境下同时适配桌面端与移动端。
- 语气风格：专注、利落且富有节奏感，宛如友善的赛控中心仪表台。使用精炼的赛车术语，避免挑衅口吻、商业赞助感、虚假联机对战或浮夸宣传。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：原生 CSS（Vanilla CSS）
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用单一 `index.html` 入口与 `src/` 下的 React 应用。在 `vite.config.ts` 中将 `base` 设为 `'./'`、`build.sourcemap` 设为 `false`。保持 TypeScript 严格模式，仅发布生产 `dist/` 目录。
  - 以 `src/content.ts` 作为 [BRAND]、[TAGLINE]、[PASSAGE_PACK]、[GHOST_NAME]、导航标签、操作说明、结果文案、难度参数与所有段落的唯一数据源。为默认段落合集每档难度准备两篇原创段落，点击「下一段」时在两篇间切换。
  - 难度配速设定为：简单 = 幽灵 30 WPM、中等 = 幽灵 45 WPM、困难 = 幽灵 60 WPM。简单段落采用日常词汇与极少标点；中等段落加入分句与逗号；困难段落包含数字、混合标点与少量符号。绝不根据玩家速度动态调整幽灵车配速。
  - 将比赛状态建模为 `idle`、`countdown`、`racing`、`paused` 与 `finished`。使用 `performance.now()` 计算有效计时，剔除暂停时间与切出标签页的隐藏时长，并将所有计分逻辑封装在独立于 Canvas 渲染器的纯 TypeScript 函数中。
  - 使用单个 Canvas 2D 场景绘制赛道、赛车、发车灯与成绩分享卡画面。将 Canvas 的 `devicePixelRatio` 上限设为 2，通过 `ResizeObserver` 响应尺寸变化，不引入任何图形引擎或物理库。
  - 仅安装并打包所列依赖与字体。通过 Fontsource 导入 Chakra Petch 字重 500、600、700 及 IBM Plex Mono 字重 400、500、600。
  - 仅在 `localStorage` 中以带版本号的 [BRAND] 专属键名保存已完成场次与各难度个人最佳成绩。读取时校验解析数据，在存储不可用或数据损坏时安全降级，且最多保留最近 10 条完赛记录。

## 变量
- [BRAND] — 游戏品牌名（默认：「键道赛道」）。虚构的竞速名称，用于页头、成绩单、分享卡、本地存储命名空间与下载文件名。
- [TAGLINE] — 竞速标语（默认：「用指尖甩开回声。」）。简短原创的号召语，展示于品牌名下方及成绩分享卡上。
- [PASSAGE_PACK] — 段落合集名（默认：「夜航驰道」）。全部六篇竞速段落的写作主题，亦作为打字控制台上方的小标签。
- [GHOST_NAME] — 幽灵对手名（默认：「回声」）。简短虚构的非真人对手代号；界面始终明确提示它只是固定目标配速，而非在线真人玩家。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/typing-speed-race-game（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一处标题、段落、标签和图片描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分组，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 深夜墨蓝 `#080B18` — 页面背景与最深层赛道底色。
- 赛道深蓝 `#111A33` — 打字控制台与画布面板底面。
- 电光青 `#37E6F5` — 玩家赛车、正确字符、主操作控件与实时赛况指示。
- 信号珊瑚红 `#FF536B` — 错误字符、倒计时发车灯、赛道红白路肩与强辅助主色。
- 圈速金 `#FFC857` — 幽灵赛车、个人最佳徽标与终点线点缀。
- 维修站白 `#F4F7FF` — 标题与主要正文。
- 遥测灰蓝 `#A8B3CF` — 辅助文案与待输入字符；在深夜墨蓝与赛道深蓝上须满足 AA 级对比度。
- 车道网格线 `#2A3858` — 边框、车道标线、表格分隔线与未激活控件描边。

### 字体排版
- 展示标题、控件与区块标题：Chakra Petch (OFL)，字重 500/600/700
- 竞速段落、计时器、统计数值与数据标签：IBM Plex Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：采用 8px 基础单位。桌面端内容最大宽度 1440px，左右留白 32px，面板间距 24px；移动端留白 16px，间距 12px。导航栏桌面端高 64px、移动端 56px。驾驶舱面板内边距桌面端 24px、移动端 16px。下方区块垂直间距桌面端 64px、移动端 40px。
- 圆角：两大驾驶舱主面板使用 14px 切角造型，按钮与难度标签使用 6px 圆角，数据格使用 2px 圆角。全圆角仅用于微型实时状态圆点与当前位置标记，绝不用于泛滥的圆角卡片。
- 动效：点击「开始比赛」后，居中依次播放 `3`、`2`、`1`、`GO` 发车倒计时，每步 650ms，配 160ms 透明度与缩放过渡；在 `GO` 出现前输入框保持禁用。
- 动效：赛车位移严格由真实赛程进度驱动。视觉平滑插值最多 100ms，但绝不可改变底层进度或比赛结果。幽灵车位置按有效耗时精确计算，绝非随机动画。
- 动效：当前待敲字符的光标每 800ms 轻柔脉冲一次，新输入的错误字符触发一次 120ms 水平微震。绝不抖动整个控制台。
- 动效：行内成绩面板以 220ms 透明度与 12px 垂直位移显现，随后将键盘焦点移至其标题。不使用突兀弹窗模态框。
- 动效：开启 `prefers-reduced-motion` 时，移除倒计时缩放、光标脉冲、错字微震、平滑滚动与插值补间。直接更新关键赛车位置且所有状态变化即刻呈现。
- 图像与视觉：全部视觉元素均为原创代码绘制。首屏 Canvas 呈现俯视双车道夜间直道赛道、电光青与信号珊瑚红路肩灯、方格终点带，以及两辆由简洁梯形、矩形与小圆形车轮构成的无品牌几何赛车；配以多层车道标线与微型维修区灯光细节，令画面第一眼即具赛道张力。玩家赛车为电光青，幽灵车为圈速金。不使用任何摄影图、真实车型剪影、吉祥物、人物、AI 生成图片或下载的游戏素材。

## 页面与区块
### 打字竞速驾驶舱、成绩单与本地纪录（`index.html`）
1. **页头与可玩竞速驾驶舱** — 页头：一枚原创方格线标志、Chakra Petch 700 字体的 [BRAND]，以及下方较小号遥测灰蓝字体的 [TAGLINE]。右侧锚点为「开始竞速」「本地纪录」「玩法说明」，分别指向 `./index.html#race`、`./index.html#records` 与 `./index.html#how-to-race`。紧凑本地状态标示「本地游玩 · 记录仅存本设备」。移动端保留品牌名与「玩法说明」锚点，不将游玩主区藏进折叠菜单。

竞速驾驶舱：顶部眉标为「[PASSAGE_PACK] / 打字赛道」。显眼操作提示：「输入下方段落，正确字符驱动赛车前进，按退格键修正错误。」三枚难度标签为「简单 · 幽灵 30 WPM」「中等 · 幽灵 45 WPM」「困难 · 幽灵 60 WPM」，初始默认选中中等。「下一段」在空闲或完赛时切换当前难度的另一篇段落。比赛进行中禁用难度切换与「下一段」；倒计时开始后「重新开始」始终可用。

Canvas 画面在青色车道标注「你」，金色车道标注「[GHOST_NAME] · 目标配速」。两车均从左侧起跑线发车。实时赛况说明在赛前显示「齐头并进」，领先时显示「你领先」，落后时显示「幽灵领先」，进度相等时显示「并驾齐驱」。该对比始终基于数学配速计算，绝非模拟真人。

Canvas 下方三个等宽数据格分别显示「WPM」「准确率」「用时」，初始值分别为 `0`、`100.0%` 与 `0:00.0`。实时 WPM 为 `(当前正确匹配前缀字符数 / 5) / 有效耗时分钟数` 并四舍五入为整数。准确率为 `正确可打印字符输入次数 / 全部可打印字符输入次数 × 100`（保留一位小数）；退格键不计入可打印输入，已修正的错误仍计入输入分母。

打字控制台采用单个视觉移出屏幕但始终可聚焦且无障碍的原生文本输入框（绝不使用 `display: none`），设置 `autocapitalize='none'`、`autocomplete='off'`、`autocorrect='off'`、`spellcheck='false'`。点击段落区或「轻点输入」可聚焦并唤起手机键盘。不拦截系统或浏览器快捷键，忽略粘贴与拖拽输入。按单个 Unicode 码点逐一比对输入与段落：已匹配字符呈电光青，下一个待敲字符带高亮下划线光标，首个错误字符带信号珊瑚红底色并保留预期字符可见。最多允许存在一个未解决的错字，在按退格键清除前阻止后续可打印字符输入。玩家进度等于匹配前缀长度除以段落总长度。

倒计时进入 `GO` 后，首次敲入可打印字符时启动有效计时器。幽灵进度为 `min(1, activeElapsedSeconds × ghostWpm × 5 / 60 / passageLength)`。若幽灵率先冲线，提示「幽灵已冲线——继续敲完本段」并允许玩家完赛。点击「暂停」或页面切换至后台隐藏时同步冻结玩家计时与幽灵进度；点击「继续比赛」无缝恢复且不计入暂停时间。整篇段落完全精准匹配后方算完赛。

主操作按钮包括「开始比赛」、按需切换的「暂停比赛」/「继续比赛」、「重新开始」，以及触屏设备上的「轻点输入」。仅当「重新开始」会丢弃已有进度时要求二次点击确认。附辅助说明：「无需登录 · 无在线对手 · 纪录仅保存于本浏览器。」

默认简单段落 1：The street is quiet before the signal turns green. Cool air moves through the open window. Your hands settle over the keys as the first lane lights appear ahead. Keep your eyes on the words, find a steady rhythm, and let every clean sentence carry you toward the finish.

默认简单段落 2：A silver moon hangs above the empty avenue. The road curves past dark windows and sleeping gardens. There is no need to hurry at the beginning. Relax your shoulders, breathe evenly, and trust the small movements of your fingers. Smooth typing will always take you farther than a rushed start.

默认中等段落 1：At the edge of the city, the circuit glows with reflected color. Every correct word sends a pulse through the console, while a small mistake asks for patience rather than panic. Release the wrong key, step back, and repair the line. The best drivers know that control is not the opposite of speed; it is the reason speed can last.

默认中等段落 2：Your rival holds a measured pace through the electric night. You can see the gap change with each phrase, but the track never decides the result for you. Read one word ahead, keep your movements light, and give every comma the same attention as a letter. A clean run is built from hundreds of ordinary choices made well.

默认困难段落 1：By 02:17, the rain had polished the circuit into a mirror of cyan, coral, and gold. The telemetry read 96.8% accuracy; one careless keystroke could still undo a flawless sector. Hold the rhythm through brackets, numbers, and punctuation: (breathe) → read → respond. Precision is a sequence, not a mood, and the finish line rewards the driver who protects it.

默认困难段落 2：Sector 3 begins where the old tramway crosses the floodlit docks. At 58 WPM, hesitation costs more than a corrected error, yet frantic typing costs both time and control. Watch the next 3 words, keep 2 light fingers near the home row, and do not chase the ghost's signal. Your own clean output is the only engine in this race.
   布局：页头通栏居顶。竞速驾驶舱设 `id='race'`，填满页头下方的桌面首屏，左侧 5/12 宽度为 Canvas 赛道面板，右侧 7/12 宽度为打字控制台。难度标签通栏跨于两面板上方。1440×900 下 Canvas 面板高度不低于 430px，包含操作提示条与实时赛况说明。打字控制台上方排列三个数据格，中间为宽敞段落显示区，底部对齐操作按钮。桌面端段落字号 27px、行高 1.7。390×844 移动端将画布叠于控制台之上，画布高缩至 168px，段落字号 19px、行高 1.65，数据格维持三栏，所有触控热区高度不低于 44px。无需打开任何浮层即可直接触达「开始比赛」与段落开头。
   动效：发车灯执行指定倒计时序列。赛车仅依据匹配前缀与幽灵公式推进。每次正确敲击可在玩家车道闪过一次 120ms 微型青色脉冲，错字仅触发局部字符微震。玩家空闲时绝无虚假高速背景流动。
2. **行内成绩单与分享卡** — 完赛前保持隐藏。眉标为「正式完赛」，主标题「比赛完成」。展示最终 WPM、最终准确率、有效用时、所选难度，以及玩家与 [GHOST_NAME] 谁先冲线。若最终 WPM 刷新该难度历史最佳，显示圈速金「新个人最佳」标签；否则温和展示与现有最佳的差距，绝不贬损玩家。底部按钮为「再跑一次」「下一段」「下载 PNG」「复制成绩」。「再跑一次」经倒计时重跑同段；「下一段」载入同难度的另一篇段落。

完全通过 Canvas 2D 生成 1200 × 630 PNG 分享卡，沿用深夜墨蓝底色、青色玩家赛车、金色幽灵赛车、珊瑚红终点带、等待 `document.fonts.ready` 后渲染本地字体，并绘入 [BRAND]、[TAGLINE]、最终 WPM、准确率、用时、难度与个人最佳状态。不放日历日期、网址、二维码、头像或外部 Logo。下载文件名由 [BRAND]、难度与最终 WPM 派生。「复制成绩」复制包含同样真实数据的纯文本摘要；若 Clipboard API 不可用，则在可见文本框内选中文本供手动复制。绝不宣称成绩已发布至任何平台。
   布局：紧接驾驶舱下方展开宽幅赛道深蓝面板，左侧 1/3 为成绩摘要，右侧 2/3 为微缩分享卡预览，摘要下方排布四个操作按钮。移动端纵向堆叠摘要、预览与两栏按钮网格。预览区保持 `1200/630` 宽高比并完整显示无横向滚动。完赛后将键盘焦点移至「比赛完成」标题，绝不以弹窗遮挡赛道。
   动效：采用规定的 220ms 显现过渡，减弱动态下即时定位滚动，否则柔和滚动入镜。下载与复制按钮在 1.5 秒内以行内文字确认状态，不使用飘浮 Toast 动画。
3. **个人最佳与近期纪录** — 眉标：「本地纪录」。标题：「你的专属配速。」导语：「已完成的场次仅保存在当前浏览器中。」个人最佳表格含简单、中等、困难三行，列为「最佳 WPM」「最佳准确率」「最近用时」。未完赛前以破折号占位并展示诚实空状态：「尚无完赛记录，你的第一场冲线将写入纪录。」绝不预填虚假分数。

下方「近期场次」按最新优先最多列出 10 条真实完赛记录，每行含顺序场次编号、难度、WPM、准确率、有效用时、段落编号，以及适用时的小型「个人最佳」标记。绝不展示公历日期。「清空纪录」按钮需二次点击「确认清空」方生效，清除 [BRAND] 下的全部纪录与最佳成绩并恢复空状态。若存储不可用，在当前会话期内保留成绩并提示：「本地存储不可用；当前纪录仅在本次访问期间保留。」
   布局：设 `id='records'`。桌面端左侧 7/12 放置三难度最佳成绩表，右侧 5/12 放置近期场次列表，顶边对齐、间距 24px。采用紧凑等宽字体数据行，而非零散悬浮卡片。移动端纵向堆叠，必要时仅行内微滚，杜绝页面级横向溢出。「清空纪录」置于近期列表下方，采用珊瑚红描边而非抢眼实心按钮。
   动效：新纪录触发一次 400ms 金色底色淡隐提示。列表即时更新并遵守减弱动态偏好；不对旧行施加动画，不用数字跳动延迟真实成绩呈现。
4. **玩法说明与计分规则** — 标题：「三步直抵终点。」步骤 01「选定配速」——挑选简单、中等或困难，开赛前即可明确查看幽灵车速度。步骤 02「精准敲击」——紧跟光标，遇到珊瑚红错字按退格修正，视线提前落到下一个词。步骤 03「刷新纪录」——跑完完整段落，本地沉淀成绩，并可下载分享卡留念。

下方紧凑计分说明：「WPM 按正确匹配前缀中每 5 个字符折算 1 个词计。准确率计入全部可打印误击（即便后续已修正）。暂停时段永不计时。」末行注明：「[GHOST_NAME] 为固定目标配速，并非在线真人对手。」
   布局：设 `id='how-to-race'`。三步骤以等宽三栏排布并用细车道网格线分隔，每栏含大号珊瑚红序号、Chakra Petch 标题与两行简洁说明。计分规则置于下方通栏等宽条带。移动端步骤纵向堆叠，序号居左、说明居右。
   动效：无需滚动劫持或分段显现动画，悬停时 160ms 边框变色即足够克制。
5. **页脚** — 左侧：[BRAND] 与 [TAGLINE]。右侧：「专为本地游玩打造 · 无需账号 · 无远程排行榜」，其后附可选的 [CREDIT] 链接。全部界面文案保持简体中文，且所有品牌相关文案随变量同步更新。
   布局：顶部设一条车道网格线，上下内边距 28px，桌面端左右两端对齐，移动端以 8px 间距纵向堆叠。不添加订阅表单、社交图标或无关导航。
   动效：无。

## 素材
- image：不使用任何位图或 AI 生成图片。完全用 Canvas 2D 绘制夜间赛道、两辆原创几何赛车、车道灯光、方格终点带以及 1200 × 630 成绩分享卡。渲染代码留在项目中，不引入下载的游戏素材。
- icon：仅使用本地打包的 `lucide-react` 图标：`Play`、`Pause`、`RotateCcw`、`Download`、`Copy`、`Trash2`、`Keyboard`、`Flag` 与 `ArrowRight`。方格线品牌标志为原创 CSS/SVG 几何图形，不使用 Lucide 或第三方 Logo。
- font：通过 `@fontsource/chakra-petch` 本地托管 Chakra Petch（字重 500/600/700），通过 `@fontsource/ibm-plex-mono` 本地托管 IBM Plex Mono（字重 400/500/600），均为 OFL-1.1 许可。在 `ASSETS.md` 中一并记录这两个字体包与 `lucide-react` (ISC)；无其他第三方媒体文件。

## 禁忌事项
- 禁止添加后端、API 路由、账号系统、数据库、统计分析、远程表单、第三方 API、全球排行榜、实时联机，或宣称 [GHOST_NAME] 是真实在线玩家。
- 禁止照搬现有打字游戏或赛车系列游戏的名称、Logo、口号、吉祥物、布局、段落、代码、图标、音效、赛道或界面元素。
- 禁止使用真实汽车品牌、可辨识量产车轮廓、赞助商涂装、授权角色、真人肖像、摄影照片、图库图片、占位图服务或下载的游戏精灵图。
- 禁止从 CDN 或外部 URL 加载字体、脚本、样式、图标或媒体。本地打包所列依赖，运行时绝不请求 Google Fonts。
- 禁止引入超出清单的依赖、商业字体、受限组件源码，或非商用、相同方式共享、授权不明及缺失许可证的资源。
- 禁止伪造个人最佳、近期场次、准确率、WPM、在线活跃度或分享成功提示。所有统计数值均须来自当前真实赛局或有效本地历史。
- 禁止让粘贴、自动纠错、后台切页时长、暂停时长或动画补间扭曲计分。禁止拦截浏览器快捷键，也不得强迫移动端用户使用非原生自定义软键盘。
- 禁止用营销宣传首屏、纯排版静态页、通用 Bento 落地页或营销卡片流取代开箱即玩的首屏驾驶舱。
- 禁止滥用圆角卡片、玻璃拟态、无关渐变、永动装饰动画、滚动劫持或频闪效果。必须尊重 `prefers-reduced-motion`。
- 禁止在比赛历史或分享卡中展示公历日期。内部排序元数据可存储，但前端绝不显示日期。
- 禁止输出 source map、将 `src/` 复制到 `dist/`、令 `dist/` 超过 20 MB、使用裸目录链接或依赖后端服务器。采用相对资源路径，确保 `index.html` 可直接托管于静态对象存储。
- 禁止留有失效控件、空白结果、控制台报错、横向溢出、不可访问焦点态或小于 44px 的触控目标。须在 1440×900 与 390×844 下完整验证简单/中等/困难、重新开始、暂停/继续、清空历史、PNG 下载与移动端打字体验。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/typing-speed-race-game · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
