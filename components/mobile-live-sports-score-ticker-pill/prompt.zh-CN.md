> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端实时体育比分悬浮胶囊组件

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [HOME_TEAM]（[HOME_CODE]）对阵 [AWAY_TEAM]（[AWAY_CODE]）的 [LEAGUE_LABEL]（[PERIOD_LABEL]）构建一款纯净零多余外壳的独立「移动端实时体育比分悬浮胶囊」UI 组件，居中呈现于黑曜展台（#090B10）之上。该悬浮岛通过弹簧缓动在紧凑型实时计时比分胶囊与展开态赛事数据详卡之间丝滑形变，内置纯代码几何 SVG 队徽、垂直滚动等宽数字比分、半场/节次遥测徽章、动态控球率分条、实时赛况播报滚动条以及带手势解锁 Web Audio 音效的模拟进球/得分电光青柠庆祝脉动；右下角 fixed bottom-4 right-4 仅保留单一紧凑的 Controls 与 Code 浮动胶囊。

- 目标受众：移动端产品工程师、设计系统架构师与创意前端开发者，用于在 React 与 TypeScript 中打造触感实时活动胶囊、弹簧形变界面与高对比度暗色遥测 UI。
- 核心目标：交付一款博物馆级、开箱可交互的实时赛事比分悬浮岛，兼具丝滑的胶囊/详卡弹簧形变、滚动比分数字切换、电光青柠庆祝冲击波、实时走动比赛计时器、控球率分析、逐条赛况播报流以及可一键复制的自包含 TSX 源码。
- 语气与风格：精密暗色 SaaS 融合电光青柠金融科技遥测美学：利落的 1px 碳素倒角、高能酸青柠亮色点缀、等宽转播级清晰度与富有弹性的物理形变触感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态资源在任意子路径稳定解析且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在 tailwind.config.ts 中映射 sans/display 与 mono 字体族。
  - 将全部默认变量（[LEAGUE_LABEL]、[HOME_TEAM]、[HOME_CODE]、[AWAY_TEAM]、[AWAY_CODE]、[PERIOD_LABEL]）、初始比分（2 - 1）、实时比赛计时起点（74:18）、控球统计（58% / 42%）、射正次数、势头指标、逼真虚构的实时赛况文字播报（零真实俱乐部、零日期），以及 3 套暗色电光金融科技主色预设（电光青柠 #C8FF2E、信号冰青 #38BDF8、激光琥珀 #FBBF24）集中维护在 src/content.ts。
  - 在 src/lib/tickerAudio.ts 中实现纯 Web Audio API 触感音效合成器，仅在用户首次手势后解锁并遵循静音开关，合成利落的弹簧形变点击音、细腻的播报切换轻响以及令人振奋的双音和声进球/得分庆祝提示音。
  - 使用精细调校的 CSS 弹簧贝塞尔曲线（cubic-bezier(0.22, 1, 0.36, 1) / cubic-bezier(0.34, 1.4, 0.64, 1)）实现紧凑实时比分胶囊与展开态赛事详卡之间的丝滑几何形变（宽度、圆角、高度投影及错落渐显的内部遥测层），并完整支持键盘无障碍操作（Enter/Space 切换形变，清晰 Tab 焦点环）。
  - 在实时呼吸红点、庆祝冲击波、滚动数字槽与形变过渡上全面遵循 @media (prefers-reduced-motion: reduce)。

## 变量
- [LEAGUE_LABEL] — 虚构赛事头标（默认：「巅峰杯 · 半决赛」）。展示在展开态赛事顶栏中的简短虚构锦标赛与赛段标签（严禁真实联赛与年份）。
- [HOME_TEAM] — 主队虚构俱乐部全称（默认：「北谷竞技」）。展示在展开态赛事卡片中的主队虚构全称。
- [HOME_CODE] — 主队三字母代码（默认：「NVL」）。同时用于紧凑胶囊与展开态卡片的利落大写三字母转播缩写。
- [AWAY_TEAM] — 客队虚构俱乐部全称（默认：「至点联队」）。展示在展开态赛事卡片中的客队虚构全称。
- [AWAY_CODE] — 客队三字母代码（默认：「SOL」）。同时用于紧凑胶囊与展开态卡片的利落大写三字母转播缩写。
- [PERIOD_LABEL] — 实时半场或节次徽章（默认：「下半场」）。与走动等宽比赛计时器并排展示的简短赛段标识（严禁公历日期）。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-live-sports-score-ticker-pill（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-live-sports-score-ticker-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
