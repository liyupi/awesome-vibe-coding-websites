> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 刊物暖纸双月日期区间选择器

请严格按照以下规范构建该独立 UI 组件页面。使用你自己的内容替换方括号中的 [VARIABLES]，其余所有视觉、布局、交互与技术细节均保持不变。

## 简介
为 [BRAND]（[BOOKING_CONTEXT]）打造的纯舞台独立刊物风双月日期区间选择器，居中陈列在纯净均一的暖调档案亚麻纸画布（#F7F4EE）上，四周零常驻顶部导航栏、零侧边栏、零营销文案、零页脚。首屏即预选一段标志性的 5 晚区间（10 月 14 日 -> 10 月 19 日），以焦土赤陶端点圆章（[ACCENT_HEX]）与无缝流畅的高亮连带呈现；卡片顶部内置动态 [CHECKIN_LABEL] / [CHECKOUT_LABEL] 胶囊头并实时展示等宽晚数统计，支持跨周与跨月丝滑铺展的悬停区间预览连带、快捷区间预设（「本周末」「5 晚」「7 晚」「下个月」）及完整键盘日历网格导航；极简悬浮的「控制 | 代码」胶囊固定于外侧右下角 16px 内边距处，并由带有 `data-vf-stage-chrome` 属性的容器包裹，用于展开纸张色调/周起始日设置以及一键复制 TSX/Tailwind 源码。

- 目标受众：前端工程师、精品酒店与旅宿产品团队、设计工程师及 SaaS 开发者，需要在 React 19 与 Tailwind CSS 4 中打造优雅、克制且无障碍可用的双月日期区间选择器。
- 核心目标：在零冗余界面的暖调亚麻纸舞台上以真实可复用的 UI 尺寸聚焦呈现一款刊物美学双月日期区间选择器，首屏即预选标志性 5 晚高亮连带，提供流畅悬停区间预览、快捷预设、键盘导航与一键复制独立 React TSX 代码。
- 气质与语气：温润、刊物排版感、档案文具般的克制质感——清朗衬线月份标题、温润亚麻纸底、深浓缩咖啡墨色与焦土赤陶点缀。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/fraunces`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），严禁任何外部 CDN 链接。
  - 将项目清晰拆分为模块化文件：`src/content.ts`、`src/types/calendar.ts`、`src/lib/perennialCalendar.ts`、`src/lib/tones.ts`、`src/lib/codeExport.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useDateRangePicker.ts`、`src/hooks/useReducedMotion.ts`、`src/components/EditorialDateRangePicker.tsx`、`src/components/StayPillHeader.tsx`、`src/components/RangePresetBar.tsx`、`src/components/MonthGrid.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 和 `src/index.css`。
  - 将外侧右下角悬浮角标控制容器（包裹默认收起的「控制 | 代码」胶囊、控制浮层与代码抽屉触发器）固定在 `fixed bottom-4 right-4`（16px 内边距），并且必须在该外层容器上严格添加 `data-vf-stage-chrome` 属性，以便自动缩略图与悬停预览视频拍摄时将其干净隐藏，同时在实时演示中保持 100% 可交互。
  - 在 `src/lib/perennialCalendar.ts` 中实现一套无年份常青 12 月日历引擎（1 月至 12 月拥有准确天数与连续星期排布，默认双月视口展示「十月」与「十一月」并预选标志性 5 晚区间 10 月 14 日 -> 10 月 19 日，其中 10 月 14 日为周二、10 月 19 日为周日——严禁在月份标题、胶囊、aria 标签或提示文案中渲染任何 4 位公历年份，如 2024、2025、2026）。
  - 为每个日期单元格计算无缝区间连带几何状态（`'single' | 'start' | 'middle' | 'end' | 'hover-middle' | 'hover-end' | 'row-start' | 'row-end'`），使已选区间与悬停预览区间跨列连续铺展且在两端形成圆润胶囊端帽，列与列之间零断裂缝隙。
  - 在 `src/hooks/useDateRangePicker.ts` 中接入完整的无障碍键盘日历网格导航：`ArrowLeft`/`ArrowRight`（前/后 1 天）、`ArrowUp`/`ArrowDown`（前/后 7 天）、`PageUp`/`PageDown`（上/下一组月份）、`Home`/`End`（本周首/末日）、`Enter`/`Space`（遵循最短连住晚数约束确认起始或结束日期），以及 `Escape`（取消正在进行的退房日选择并恢复已提交区间）。
  - 在 `src/index.css` 中通过根节点 `[data-tone]` 与 `[data-accent]` 属性统一绑定三套档案纸张色调（默认暖亚麻 `#F7F4EE`、画廊象牙白 `#FAF9F6`、浓缩书房暗调 `#171412`）与三款点缀墨色（焦土赤陶 `[ACCENT_HEX]`、森苔绿 `#2D5A43`、深炭墨 `#1F1B18`）的 CSS 变量，并配置 `@media (hover: none), (pointer: coarse)` 隐藏触屏键盘提示（`.kbd-hint`）及完整的 `prefers-reduced-motion` 降级样式。
  - 保持 `src/components/EditorialDateRangePicker.tsx`（含 `StayPillHeader`、`RangePresetBar`、`MonthGrid`、`perennialCalendar`、`useDateRangePicker`）与 `StageCornerChrome` 100% 解耦，确保代码抽屉导出的是一份干净即拷即用的独立 React 19 + Tailwind CSS 4 TSX 模块。

## 变量
- [BRAND] — 虚构精品旅宿或编辑室品牌名（默认值：「桦石别院」）。温和呈现在选择器顶部眉标与 TSX 导出示例中的简短虚构品牌名。
- [BOOKING_CONTEXT] — 简洁入住或预约副标题（默认值：「秋日驻留计划」）。2–6 字季节或预约场景词，不含公历年份。
- [CHECKIN_LABEL] — 起始日期胶囊标签（默认值：「入住」）。首个动态日期槽位的标签文案（如「入住」「抵达」「开始日期」）。
- [CHECKOUT_LABEL] — 结束日期胶囊标签（默认值：「退房」）。第二个动态日期槽位的标签文案（如「退房」「离开」「结束日期」）。
- [ACCENT_HEX] — 核心刊物点缀色十六进制值（默认值：「#B44C2E」）。用于点亮所选区间端点圆章与激活预设徽章的温润墨色。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/editorial-date-range-calendar-picker 的细小 "Template by VibeFather" 链接（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请同步按相近字数、语气和结构改写每一处标题、标签与说明；布局、配色、字体与动效严格保持不变。
请将全部文案、标签和预设配置集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可直接替换内容。

## 设计规范
### 色彩
- 暖调档案亚麻 `#F7F4EE` — 全视口 100dvh 均一摄影棚暖纸背景画布，提供舒缓呼吸留白
- 瓷白棉纸卡片 `#FFFDF9` — 居中悬浮的双月日历卡片主体表面，兼具细腻纸张温润质感
- 暖石纤细描边 `#E6DFD3` — 1px 精密卡片外框、双月中间分隔线与轻盈胶囊边框
- 深浓缩咖啡墨 `#1F1B18` — Fraunces 衬线月份标题、激活日期数字与高对比胶囊正文（对比度 >14:1）
- 哑光赭石灰 `#786E62` — 星期栏标题、卡片眉标与未激活预设文案（对比度 >4.8:1，满足 WCAG AA）
- 焦土赤陶主色 `#B44C2E` — 核心刊物点缀色（`[ACCENT_HEX]`），用于起止日期圆章、聚焦胶囊边框与晚数徽章
- 暖杏仁区间连带 `#F3E2D4` — 无缝连接已选起始与结束日期的通栏高亮色带
- 柔沙悬停预览带 `#F7ECE2` — 选定起始日后随光标滑动实时铺展的悬停区间预览连带
- 森苔绿辅助墨色 `#2D5A43` — 可预订微指示点、备选点缀墨色与「已复制」状态反馈
- 浓缩书房深色 `#171412` — 控制面板可选的暗调刊物纸张主题，搭配 `#211D1A` 卡片与 `#F4EFE7` 暖奶油墨字

### 字体
- 双月刊物月份标题与已选区间日期：Fraunces (OFL)，字重 400/500/600
- 入住胶囊标签、预设芯片、日历日期与控件文案：Plus Jakarta Sans (OFL)，字重 400/500/600
- 等宽晚数统计、日期格数字、快捷键徽标与 TSX 代码视图：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距与比例：全视口 100dvh 居中 Flexbox 舞台，在 `#F7F4EE` 暖纸画布正中央陈列唯一一张精致双月日历卡片，四周保留充裕档案画廊留白。在 1440x900 桌面端，卡片保持真实可复用的 UI 宽度 720px（`max-w-[720px] w-full`），内边距 24px，依次容纳 64px 动态入住/退房胶囊头、42px 快捷预设胶囊带、由 1px 暖石细线与 28px 间距分隔的双 7 列 304px 月份网格，以及 42px 底部摘要条。在 390x844 移动端，卡片宽 `calc(100vw - 24px)`，收拢为单月舒适视图配前后翻月箭头（保证 >=40px 触控格高）、自动换行的精巧预设胶囊且严格 0px 横向溢出。右下角角标严格内收 16px（`bottom-4 right-4`）。
- 圆角：暖纸日历外卡片 24px 圆角；38px 起止日期圆章与连带外端帽为 9999px 正圆/半胶囊；动态入住/退房胶囊槽 16px 圆角配 12px 滑动聚焦胶囊；快捷预设芯片与右下角悬浮胶囊 9999px；控制浮层 18px；代码抽屉左侧 16px 圆角。
- 动效：动态入住/退房胶囊头——点击任一槽位或由选择入住日转入选择退房日时，抬升感白纸高亮胶囊在 220ms `cubic-bezier(0.22, 1, 0.36, 1)` 缓动下丝滑滑向 `[CHECKIN_LABEL]` 或 `[CHECKOUT_LABEL]`，同时等宽晚数徽章柔和交叉切换。
- 动效：流畅悬停区间高亮连带——点击起始日期后，指针移过任意候选结束日期时在所有中间单元格上无缝铺展柔沙预览连带（`#F7ECE2`），悬停终点呈现细腻虚线赤陶圆环并在 `[CHECKOUT_LABEL]` 胶囊内以斜体实时预览日期与晚数。
- 动效：触感日期格微阻尼——悬停未选日期浮现 36px 暖石柔晕（`#EFE8DC`），点击时以 0.94 -> 1.0 微弹性按压反馈落入焦土赤陶（`#B44C2E`）实心端点圆章。
- 动效：清爽翻月过渡——点击前后翻月箭头或「下个月」预设时，双月网格以 180ms 轻柔横向淡入位移动效切换。
- 动效：右下角控制浮层与右侧代码抽屉分别以 180ms–220ms 顺滑展开，按 Escape 或点击遮罩即可关闭；`prefers-reduced-motion` 下降级为利落直接的透明度切换。
- 视觉表现：100% 代码工艺绘制的档案暖纸质感、精细 1px 分隔线、无缝 CSS 区间连带几何形态、微缩植物/状态点标识与 Lucide 图标（零照片、零位图、零外部素材）。

## 页面与区块
### [BRAND] — 刊物暖纸双月日期区间选择器（`index.html`）
1. **纯暖纸舞台与动态入住退房胶囊头** — 全视口 100dvh 纯净均一暖调档案亚麻画布（`#F7F4EE`），无常驻网站顶部导航栏、无侧边栏、无营销大标题、无常驻展开控制台、无页脚。正中央悬浮唯一一张高质感暖纸双月日历卡片（`#FFFDF9`，`max-w-[720px] w-full`）。卡片顶部为一体化编辑眉标与动态胶囊区：左侧呈现温和眉标（`[BRAND] · [BOOKING_CONTEXT]` 配 6px 森苔绿可用状态点，绝不出现公历年份），主体为核心动态 `[CHECKIN_LABEL]` / `[CHECKOUT_LABEL]` 分段胶囊选择器——在暖米凹槽轨道（`#F5F0E6`）内并列两个可点击槽位（「`[CHECKIN_LABEL]`」显示「周二，10 月 14 日」与「`[CHECKOUT_LABEL]`」显示「周日，10 月 19 日」），以纤细 `ArrowRight` 箭头相连，底部配平滑滑动的白色高亮胶囊指示当前拾取槽位。右侧紧邻一枚焦土赤陶（`#B44C2E`）等宽晚数徽章「5 晚」（随指针悬停候选日期或点击预设实时刷新）以及一枚轻盈的重置/清空微按钮。
   布局：全屏 `min-h-dvh w-full flex items-center justify-center p-3 sm:p-6 bg-[var(--stage-bg)] transition-colors duration-250`。居中卡片 `max-w-[720px] w-full rounded-[24px] p-5 sm:p-6 border border-[var(--card-border)] bg-[var(--card-bg)] shadow-[0_24px_60px_rgba(42,34,24,0.08),0_2px_8px_rgba(42,34,24,0.04)]`。sm 以下断点胶囊头自然纵向叠放，在 390x844 移动端零横向溢出。
   动效：首屏即完全可见并预选在 10 月 14 日 -> 10 月 19 日（5 晚）；点击槽位或落定起止日时高亮胶囊顺滑滑动。
2. **快捷区间预设胶囊带** — 紧贴动态入住胶囊头下方的一行精巧暖纸预设胶囊，包含：「本周末」（周五 10 月 17 日 -> 周日 10 月 19 日 · 2 晚）、「5 晚」（首屏默认激活：周二 10 月 14 日 -> 周日 10 月 19 日）、「7 晚」（周二 10 月 14 日 -> 周二 10 月 21 日）以及「下个月」（顺滑切换至十一月/十二月视口并选中周四 11 月 13 日 -> 周二 11 月 18 日 · 5 晚）。点击任意预设即刻以赤陶描边与浅杏底色点亮对应芯片，联动更新顶部胶囊头与双月区间连带。
   布局：横向 `flex-wrap items-center gap-2 py-3 border-y border-[var(--card-border)]/80`，触感胶囊按钮高 `h-8 px-3.5 rounded-full text-xs font-medium`，1440px 端齐整舒展，390px 端自动换行无裁切。
   动效：150ms 利落边框/底色过渡配 0.97 按压微阻尼。
3. **双月刊物日历网格与流畅悬停连带** — 居中核心双月日历主体：桌面端左右并排展示相邻两个常青月份（默认左侧「十月」、右侧「十一月」，采用 Fraunces 衬线月份标题且严格不显示任何 4 位公历年份；390px 窄屏移动端收拢为单月大触控格视图，配便捷翻月箭头以确保 >=42px 舒适触控与零溢出）。月份标题外侧分置圆形上一月/下一月按钮，可在 12 个常青月份间循环切换。每月上方排布大写星期栏（`日 一 二 三 四 五 六` 或控制面板切换为周一开头）与 7 列交互日期格。首屏 10 月 14 日与 10 月 19 日呈现焦土赤陶（`#B44C2E`）圆章与暖白数字，中间由不断裂的通栏暖杏仁（`#F3E2D4`）高亮连带紧密衔接（跨行换行处自动圆角收口）。点击任一日期进入结束日选择态：光标滑过后续日期时（即使跨十月延伸至十一月！）即刻铺展柔沙色（`#F7ECE2`）悬停区间连带，并在悬停格上显现赤陶虚线圆环。完整支持键盘网格导航（方向键、PageUp/PageDown、Enter/Space、Escape），焦点以清晰赤陶环随格移动。卡片底部辅以轻盈细线摘要栏同步回显已选或预览区间（`10 月 14 日 – 10 月 19 日 · 共 5 晚`）以及触屏自动隐藏的桌面端快捷键微提示（`.kbd-hint`：`← ↑ ↓ → 移动 · ↵ 选择 · Esc 取消`）。
   布局：桌面端 `grid-cols-2 gap-7 pt-5 pb-4`，双月间设 1px 暖石细竖线；日期网格横向 `gap-x-0 gap-y-1.5` 确保区间连带跨相邻日期无缝衔接。390x844 移动端呈现单月全宽舒适格高（>=40px）与 0px 横向溢出。
   动效：指针滑入实时铺展悬停连带、点击日期 0.94 微阻尼落点、翻月 180ms 柔滑位移动效。
4. **右下角悬浮角标、控制浮层与代码抽屉（data-vf-stage-chrome）** — 严格固定于外侧右下角 16px 内边距处（`fixed bottom-4 right-4 z-30`），由唯一外层容器包裹并严格标注 `data-vf-stage-chrome` 属性（确保自动缩略图与悬停视频干净隐藏角标，同时实时演示中 100% 可交互）。默认收起为一枚高 38px 的半透明暖纸悬浮胶囊，仅含以 1px 细线隔开的两个入口：「控制」（`SlidersHorizontal` 图标）与「代码」（`Code2` 图标）。点击「控制」在胶囊正上方弹出紧凑暖纸浮层，提供：（1）唯一统一的纸张色调切换器（「暖亚麻」`#F7F4EE` 默认、「画廊象牙」`#FAF9F6`、「浓缩书房」`#171412`，全页零重复主题开关）；（2）点缀墨色色块选择（「焦土赤陶」`#B44C2E`、「森苔绿」`#2D5A43`、「深炭墨」`#1F1B18`）；（3）每周起始日切换（「周日」|「周一」）；（4）最短连住晚数分段切换（「1 晚」|「2 晚」|「3 晚」）；（5）「恢复默认 5 晚区间」按钮。点击「代码」自右侧滑出抽屉（`max-w-[560px]`），完整展示动态同步当前纸张色调、点缀墨色、周起始日、最短连住与 `[BRAND]` 文案的零 CDN 独立 React 19 + Tailwind CSS 4 TSX 组件源码（`EditorialDateRangePicker.tsx`），配本地语法高亮与一键「复制 TSX」按钮（点击切换为森苔绿「已复制 ✓」确认态）。
   布局：外层容器带 `data-vf-stage-chrome` 属性。收起胶囊：`fixed bottom-4 right-4 z-30 h-[38px] inline-flex items-center rounded-full border backdrop-blur-xl`。控制浮层：`fixed bottom-[64px] right-4 z-40 w-[308px] max-w-[calc(100vw-32px)] rounded-[18px] p-4 border backdrop-blur-2xl`。代码抽屉：`fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l backdrop-blur-2xl`。
   动效：角标胶囊悬停轻抬与 0.97 按压微弹；控制浮层 180ms 轻弹出现；代码抽屉 220ms 右侧滑入；按 Escape 或点击遮罩利落关闭。

## 素材
- font：通过 `@fontsource/fraunces`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）在 `src/main.tsx` 本地自托管 OFL 字体，零 CDN 字体外链。
- icon：全部界面图标本地引入 `lucide-react`（ISC 协议：`ChevronLeft`、`ChevronRight`、`ArrowRight`、`CalendarRange`、`SlidersHorizontal`、`Code2`、`Copy`、`Check`、`RotateCcw`、`X`）。
- image：100% 代码工艺绘制暖调档案纸表面、连续日历区间连带几何形态、纤细分隔线与 Lucide 图标；零外部图片或位图。

## 禁忌事项
- 务必在固定于外侧右下角 16px 内边距（`bottom-4 right-4`）的角标外层容器（包裹「控制 | 代码」胶囊、控制浮层与代码抽屉）上添加精确属性 `data-vf-stage-chrome`，确保自动智能镜头缩略图与悬停预览视频干净隐藏它。
- 严禁在 `#F7F4EE` 纯暖纸摄影棚舞台上渲染任何常驻顶部网站导航栏、侧边栏、大段营销标题文字、常驻展开控制台或页脚。
- 严禁在实时预览界面中渲染任何 `VibeFather` 或 `Template by VibeFather` 署名文字、徽章或链接——在此纯舞台组件中省略 `[CREDIT]` 渲染。
- 严禁在月份标题、入住退房胶囊、aria 标签、预设或底部摘要中渲染任何 4 位公历年份（如 2024、2025、2026）或版权年份；严格使用无年份常青刊物日历（「十月」「十一月」「周二，10 月 14 日」）。
- 严禁首屏呈现未选中空态；必须默认预选标志性 5 晚区间（10 月 14 日 -> 10 月 19 日），清晰呈现焦土赤陶圆章与连续暖杏仁连带。
- 严禁让已选或悬停区间连带在相邻日期格之间出现断裂缝隙；连带必须跨连续日期形成一体流畅的横向胶囊带。
- 严禁在收起的控制浮层之外重复放置第二套纸张色调或主题切换开关。
- 严禁在触屏/粗指针设备上显示键盘快捷键提示（`.kbd-hint`），必须通过 `@media (hover: none), (pointer: coarse)` 干净隐藏。
- 严禁使用真实酒店、旅行或民宿品牌名称、外部 CDN 链接、商业字体、后端代码或生产环境 Source Map（`build.sourcemap: false`）。
- 严禁在 1440x900 桌面端与 390x844 移动端出现横向溢出或日期格裁切，全部过渡严格遵循 `prefers-reduced-motion`。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/editorial-date-range-calendar-picker · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
