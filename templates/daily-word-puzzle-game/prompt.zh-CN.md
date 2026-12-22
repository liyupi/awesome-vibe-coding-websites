> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 每日单词拼图游戏

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
打造一款名为 [GAME] 的单页猜词游戏：在六次机会内猜出隐藏的五字母单词。具备翻牌动画、实时映射字母状态的虚拟键盘、`localStorage` 战绩统计、可一键复制的原创纯文本战绩排布、玩法说明弹窗，并在每局结束后从围绕 [FLAVOR] 打造的原创精选词库中提供下一题。整站仅一个 `index.html` 页面，全部逻辑在浏览器本地运行。

- 目标受众：手边有四分钟空闲与键盘的玩家——通勤族、排队候场者以及「再来一局」爱好者。他们追求利落干脆的反馈与零阻力开玩。
- 核心目标：即刻开玩、通关、分享。十秒内敲出第一轮猜测；一局之内顺手查看战绩或复制战绩结果。
- 语调风格：暖调街机感——简短、友善、失利时带一点轻巧调侃；帮助弹窗里留一句冷幽默点睛。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，自 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化（若最新模板升级主版本请锁定兼容版本），仅保留单一真实 HTML 页面 `index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content` 设为 `['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以短横线键名扩展到 `theme.extend.colors`（`cream`、`panel`、`card`、`line`、`ink`、`softink`、`marigold`、`marigold-deep`、`marigold-mist`、`hit`、`near`、`miss`、`slateink`、`good`），配置 `fontFamily`：`display: ['Bricolage Grotesque Variable', 'system-ui', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将默认 `borderRadius.DEFAULT` 设为 `12px`，并新增 `maxWidth: { shell: '560px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/bricolage-grotesque'` 与 `'@fontsource-variable/inter'`；在入口文件优先导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（游戏名称、帮助文案、统计标签、所有界面字符串以及两份词表——`answers`：40 个围绕 [FLAVOR] 精选的五字母单词；`accepted`：上述答案加 80 个额外常见五字母单词，两份均为纯字符串数组）、`src/lib/brand.ts`（`gameSlug`：由 [GAME] 派生的稳定小写键名，连续非字母数字字符替换为 `'-'` 并保证非空回退，`storageKey = gameSlug + ':stats'`）、`src/lib/game.ts`（纯逻辑：`pickAnswer(index)`、`judge(guess, answer)` → 精确处理重复字母的五格状态判定、`isValid(word)`）、`src/lib/share.ts`（`buildResultRow(statesByRow)` → 使用 `▉` `◪` `▢` 等 Unicode 方框字符拼出原创多行纯文本结果，首行为 `[GAME] — 4/6 猜中（示例题库）`，绝不使用彩色方块 Emoji）。
  - 状态管理：`src/store/game.ts` 为轻量外部 store（`useSyncExternalStore`），维护 `{ rowIndex, rows: string[]（已提交猜测）, current: string（输入中字母）, status: 'playing'|'won'|'lost', answerIndex, shakeAt }` 以及持久化在 `localStorage`（键名 `storageKey`）中的统计 `{ played, wins, streak, best, distribution: number[6] }`。
  - `src/components/` 组件：`TopBar.tsx`（`Wordmark`、`HelpButton`、`StatsButton`）、`Board.tsx`（`TileRow.tsx`、`Tile.tsx`）、`Keyboard.tsx`（`Key.tsx`）、`ResultPanel.tsx`（`StatsBlock.tsx` 含 `DistributionRow.tsx`、`ShareRow.tsx`）、`HelpModal.tsx`（`ExampleTile.tsx`）、`Toast.tsx`。由 `src/pages/Game.tsx` 组装。
  - 输入处理：单一 `window` `keydown` 监听——字母 `a–z` 追加输入（最多 5 位）、`Enter` 提交（无效词时更新 `shakeAt` 并弹出轻提示「词库里没有这个词」）、`Backspace` 删除；屏幕虚拟键盘镜像相同操作。无论焦点是否在虚拟键盘上，实体键盘均可直接输入；每个 `Key` 均为真实 `<button>` 以便触屏点按。
  - 翻牌动画：提交后，该行五枚方格依次翻转（`rotateX 0→90→0`，单格总长 520ms，每格错开 110ms），在 90° 中点切入对应状态底色；虚拟键盘上的对应按键随每格落地实时更新颜色。无效词抖动：整行左右平移 `±6px` 往返三次（300ms）。减少动态模式：状态立即切换，无抖动位移（仍以轻提示说明无效）。
  - 结算态：翻牌结束后，`ResultPanel` 在面板内向上滑出（非居中遮罩弹窗）：展示体大号揭晓答案、标题「{n}/6 猜中」或「答案是……」、`StatsBlock`（已玩局数、胜率 %、当前连胜、最高连胜，以及六柱猜中次数分布图，本局胜出柱体以金盏花色高亮）、`ShareRow`（「复制战绩」写入剪贴板并弹轻提示「已复制——随时粘贴分享」），以及「下一题」按钮调用 `pickAnswer(next)`，下方附克制注释「示例轮换 · 第 7 / 40 题（无日期限制）」。
  - 虚拟键盘：三行 QWERTY 排布加 `Enter`/`Backspace` 键；按键字母状态分为：`hit`（金盏花填充、板岩墨字）、`near`（可可色描边 + 圆点）、`miss`（未中灰、文字 40% 不透明度）。实体键盘通过棋盘获得同等反馈，虚拟键盘本身不额外保存输入中状态。
  - 帮助弹窗（`HelpModal`）：四行简洁规则配一组示例方格 `ExampleTile`（命中、错位、未中各一格并附单行释义）、一句冷幽默（「除非答案本身重复该字母，否则不会重复计分——公平比花哨更重要。」）及关闭按钮 `X`。锁定焦点，支持 `Escape` 关闭。
  - 战绩跨局持久化；「重置战绩」作为低调的文字链置于 `StatsBlock` 内，点击展开二次确认气泡。
  - 按「素材」章节编写 `public/favicon.svg`。`index.html`：设置 `lang="zh-CN"`、`<meta name='theme-color' content='#FBF3E4'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[GAME] — 五字母猜词谜题</title>`。
  - 按「素材」章节要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、`woff2` 字体与 `favicon.svg`，总大小控制在 3 MB 以内。

## 变量
- [GAME] — 游戏名称（默认：「云雀词」）。原创简短游戏名，用于文字标、页面标题、分享文本与 `localStorage` 键名，绝不使用真实游戏名。
- [FLAVOR] — 词库主题（默认：「日常英语五字母词」）。点明答案词表风格的简短主题词组；据此改写 40 个答案词（与帮助示例），确保每个词均常见且严格为五个字母。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/daily-word-puzzle-game 的小型「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同长度、语调与结构改写所有标题、段落、标签与示例词；布局、配色、字体与动效保持如下规范不变。
将全部文案、词表与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 奶油纸 `#FBF3E4` — 页面底色——温暖晴朗的日光街机氛围。
- 暖面板 `#FFFBF0` — 结算面板、帮助弹窗底色。
- 卡片白 `#FFFFFF` — 未提交方格、键盘按键与轻提示背景。
- 浅麦线 `#E5D9C0` — 2px 方格与按键边框（面板用 1px）。
- 炭墨 `#241F16` — 未提交字母、标题与正文。
- 柔墨 `#6E6552` — 辅助提示、统计标签与示例轮换注释。
- 金盏花 `#E8A33C` — 唯一主强调色：命中方格、主按钮、本局胜出分布柱、焦点环与文字标圆点。
- 深金盏 `#C4842A` — 主按钮悬停与按压态。
- 浅金雾 `#F8E8CB` — 轻提示底色与选中态背景。
- 命中金 `#E8A33C` — 字母与位置全对的方格填充（与品牌强调色合一）。
- 错位杏 `#F3D9A4` — 字母存在但位置不对的方格填充：浅金盏底配 2px 可可色描边，避免与命中色混淆。
- 未中灰 `#D8CFBC` — 答案中不存在的字母方格底色与失效按键。
- 板岩墨 `#241F16` — 金盏花底面上的深色文字，保持整体暖意。
- 连胜绿 `#5E8C4A` — 连胜标记与已复制确认提示。

### 字体排版
- 展示体：文字标、结算标题、大号答案揭晓 —— Bricolage Grotesque：Bricolage Grotesque (OFL)，字重 400/600
- 正文与界面：方格、按键、统计与帮助 —— Inter；统计数据启用等宽数字：Inter (OFL)，字重 400/500/700

### 布局与动效
- 间距规范：8px 基准单位。外框最大宽 560px 居中；棋盘宽 350px（单格 62px、间距 8px；小屏自适应至 `92vw`，单格 `min(62px, 16vw)`）；虚拟键盘撑满外框宽度，按键高 40px、间距 6px。顶栏高 56px。字号层级：文字标 22px Bricolage 600；方格字母 Inter 700 26px 大写；按键字母 Inter 600 14px 大写；结算标题 24px Bricolage 600；统计数字 Inter 700 22px 等宽数字；正文与帮助 `14.5px / 1.6`；轻提示 13px。按钮高 44px、Inter 600 13.5px；主按钮金盏花底配板岩墨字，次按钮 1px 浅麦线描边。全局焦点态统一为 2px 金盏花外框、偏移 3px。
- 圆角规范：方格与主按钮 12px；键盘按键 10px；面板与弹窗 8px；轻提示与状态胶囊 999px。
- 动效规范：缓动曲线：`--ease-io`（`cubic-bezier(0.65, 0, 0.35, 1)`）用于翻牌；弹簧（`stiffness: 420`, `damping: 26`）用于结算面板。爽利如街机，毫不拖泥带水。
- 动效规范：键入字母：每输入一个字母，方格轻弹一下（`scale 0.9→1`，90ms）。
- 动效规范：方格翻转：该行五格依次翻转（每格间隔 110ms、单格 520ms，`rotateX 0→90→0`），在中点揭示状态色；按键随每格落定同步变色。
- 动效规范：无效词抖动：整行左右 `±6px` 往返三次，总时长 300ms 后归位。
- 动效规范：通关雀跃：答对当行的五枚方格依次轻跳一次（`translateY -8px`，每格 80ms，依次错开）——克制的小喜悦，不撒彩纸。
- 动效规范：结算面板（`ResultPanel`）：以弹簧动效在面板内滑出；分布柱体在 400ms 内自 0 展开、每柱间隔 40ms；胜出柱体呈金盏花填充。
- 动效规范：帮助弹窗：遮罩 160ms 淡入，面板以弹簧动效由 `scale 0.96→1` 弹出。
- 动效规范：轻提示（`Toast`）：上浮 6px、160ms 显现，2.2s 后自动消失。
- 动效规范：`prefers-reduced-motion: reduce`：状态直接切换（无翻转、无抖动位移、无跳动），柱状图直接呈最终宽度，面板仅淡入淡出，整款游戏保持完全可玩。在 `index.css` 中结合 CSS `@media` 与 Motion 的 `useReducedMotion` 双重落实。
- 图像与视觉风格：完全不使用图片：方格、按键、标签、分布图与网站图标全部由代码绘制。分享格式采用纯文本 Unicode 方框字符，绝不使用彩色方块 Emoji。图标仅使用 `lucide-react`，统一描边宽度 1.75。

## 页面与区块
### 游戏主界面（`index.html`）
1. **内容文件与文案规则** — 下述全部文案均基于默认值编写（`[GAME]` = 云雀词，`[FLAVOR]` = 日常英语五字母词）。将每条字符串与两份词表集中写入 `src/content.ts` 并由此渲染。若变量变更，须同步改写 40 个答案词与 80 个可接受补充词以契合 [FLAVOR]（均须严格五个字母、常见美式拼写），并相应调整帮助示例词。帮助文案：「在六次机会内猜出隐藏的五字母单词。」/「每次提交都必须是词表收录的五字母词（词表贴心友好，不刁钻）。」/「每次猜测后，方格颜色会提示你的接近程度。」/ 示例：`STARE` — `S` 在答案中且位置正确（金盏花实心格）；`CRANE` — `R` 在答案中但位置不对（浅色格配描边与圆点）；`PLUMB` — `U` 不在答案里（未中灰格）。/ 冷幽默结语：「除非答案本身重复该字母，否则不会重复计分——公平比花哨更重要。」/ 失利文案：「本局答案是 {answer}。明天的题会原谅一切。（不过这里不用等明天——直接点下一题就好。）」示例 40 个答案词（全部写入 `content.ts`）：`CRANE`, `PLANT`, `BRICK`, `MOUSE`, `DRIFT`, `SPARK`, `GLOVE`, `TIDAL`, `MARCH`, `QUITE`, `FROST`, `GRAPE`, `SWORD`, `HONEY`, `PEARL`, `CLOUD`, `SHINE`, `BREAD`, `RIVER`, `STONE`, `LEAFY`, `MIRTH`, `VOCAL`, `WIDEN`, `ZESTY`, `BLAZE`, `CHARM`, `DWELL`, `EAGER`, `FLINT`, `GRASP`, `HABIT`, `IVORY`, `JOUST`, `KNEEL`, `LUNAR`, `MEDAL`, `NOBLE`, `ORBIT`, `PIQUE`。补充可接受词（另写 80 个同风格的常见五字母英语单词）。统计标签：「已玩」「胜率 %」「连胜」「最佳」；分布图标题「猜中次数分布」；示例轮换提示「示例轮换 · 第 {n} / 40 题 · 无日期限制」。
   布局：不适用
   动效：不适用
2. **顶部栏** — 左侧：文字标「[GAME]」（Bricolage 600 22px）配一枚金盏花圆点。右侧：两枚图标按钮——`HelpButton`（`CircleHelp`）与 `StatsButton`（`ChartNoAxesColumn`），分别用于打开帮助弹窗与（局间）查看 `ResultPanel` 统计。窄于 400px 时文字标适度缩小，两枚按钮始终保留。
   布局：56px 高单行，奶油纸底色，浅麦线底边，吸顶定位。
3. **猜词棋盘** — 六行 `TileRow`，每行五枚 `Tile`。空方格为卡片白填充、2px 浅麦线描边、无字母。键入时逐格填入当前行字母并轻弹显现。已提交行保留字母与状态底色（命中金盏花 / 错位浅金配描边与圆点 / 未中灰）以及高对比度文字。当前行静置待命。游玩期间棋盘下方保留一行安静的状态提示：「第 {n} 题 · 共六次机会」（柔墨、12.5px）。
   布局：居中排布；棋盘宽 `min(350px, 92vw)`，距下方键盘 28px。
4. **虚拟键盘** — 三行排布：`QWERTYUIOP` / `ASDFGHJKL` / `(Enter) ZXCVBNM (Backspace)`。按键均为真实按钮；按「设计规范」映射状态底色；`Enter` 加宽主位（70px），`Backspace` 配 `Delete` 图标。悬停上浮 1px，按下下沉 1px。
   布局：位于底部并撑满外框宽度；按键高 44px（含 Enter 行 52px）、间距 6px；底边距适配安全区。
5. **结算面板与帮助弹窗** — `ResultPanel`（面板内展示，单局结束后替代键盘区）：标题「{n}/6 猜中」或「次数用尽」；Bricolage 600 26px 揭晓答案；`StatsBlock`（四项核心数字 + 六柱分布图）；`ShareRow`（主按钮「复制战绩」+ 低调次按钮「下一题」及示例轮换说明）；「重置战绩」文字链点击弹出二次确认气泡（「确定重置战绩？方格忘得可比你快。」）。`HelpModal`：玩法规则、三行 `ExampleTile` 示例、冷幽默结语与关闭按钮 `X`；可由 `HelpButton` 打开，并在访客首次进入游戏时自动弹出一次（以 `localStorage` 标记控制）。
   布局：`ResultPanel` 最大宽 420px 居中；帮助弹窗 420px 居中覆盖于遮罩之上。

## 素材
- 图像：完全不使用图片：所有视觉均由代码绘制，禁止拉取或外链任何图像。
- 图像：在项目根目录编写 `ASSETS.md`，列出全部代码绘制资源（方格、按键、分布柱、网站图标——注明「原创代码绘制」）及 npm 包：`@fontsource-variable/bricolage-grotesque` 与 `@fontsource-variable/inter`（OFL-1.1）、`lucide-react`（ISC），并声明词表为原创精选列表。
- 图标：仅使用 `lucide-react`：`ChartNoAxesColumn`、`Check`、`CircleHelp`、`Copy`、`Delete`、`X`。描边宽度 1.75、尺寸 16–20px、颜色继承当前字色。`public/favicon.svg`：`viewBox="0 0 32 32"`，32×32 圆角矩形填充 `#241F16`，内绘一枚金盏花色（`#E8A33C`）五格连排微标（五个小圆角方块，中间一枚金盏花实心填充，其余四枚空心描边）。无其他品牌 Logo。
- 字体：安装 `@fontsource-variable/bricolage-grotesque` 与 `@fontsource-variable/inter`，按「项目配置」在 `src/fonts.ts` 中导入，由 Vite 将 `woff2` 打包进 `dist/`。

## 禁忌事项
- 禁止后端、表单提交、API 请求或网络依赖：战绩与状态仅存于 `localStorage`，分享按钮直接写入剪贴板。
- 所有站内链接均指向游戏本身（`./index.html`），绝不使用裸目录链接；整站有且仅有一页。
- 禁止雷同 Wordle 或任何现有猜词游戏：必须采用原创名称、配色、方格形态、纯文本 Unicode 方框分享格式（严禁彩色方块 Emoji）与原创词表，绝不抓取现成词典。
- 禁止按日锁题或显示真实日期：每完成一局自动切入下一题，并诚实标注「示例轮换」；页面任何位置不输出当天日期或年份。
- 禁止图片、照片或第三方 Logo；一切均由代码绘制。
- 一切资源自托管：字体通过 Fontsource，图标来自 npm 包或内联 SVG。禁止任何 CDN `<script>` 或 `<link>` 标签、Google Fonts 或统计埋点。
- 生产构建规范：代码压缩、无 sourcemap、不将 `src/` 拷入 `dist/`、单一命令 `npm run build`、`dist/` 总体积控制在 3 MB 以内。
- 除键盘下方角落低调单行署名「Built with a VibeFather template」（链接至 https://vibefather.ai ）外，游戏内绝不提及 VibeFather。
- 严格尊重 `prefers-reduced-motion`：即时切换状态、取消抖动与跳动，确保键盘与触屏全程顺畅可玩。
- 游戏必须在 `1440×900` 桌面端与 `390×844` 移动端零控制台报错运行；实体键盘与屏幕键盘均可完整游玩；帮助弹窗、统计与复制按钮均支持纯键盘操作与清晰焦点环。
- 无障碍要求：每枚方格附带描述字母与状态的 `aria-label`；状态变化通过 `aria-live="polite"` 播报；虚拟键盘全部采用真实 `<button>`；绝不单纯依靠颜色传递信息（错位格额外配备边框与圆点）。

---
— Prompt by VibeFather · https://vibefather.ai/t/daily-word-puzzle-game · CC BY-NC 4.0（非商业使用；商业使用需 VibeFather Pro 许可） · 撤稿申请：https://vibefather.ai/takedown
