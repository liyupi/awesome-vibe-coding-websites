> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 城市骑行通勤与保养追踪应用

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你的自定义值，其余视觉与交互规范保持不变。

## 简介
面向城市骑行通勤者的暗色触觉精密仪表风移动端实用 Web 应用，为 `[BRAND]` 打造。它将交互式 SVG 通勤海拔剖面与速度区间遥测图、与实时骑行记录联动的单车零件磨损寿命环、前后轮独立胎压 PSI/BAR 计算器，以及每周减碳与公交车费节省看板融为一体。作为真正的三断点响应式 Web 应用交付，移动端采用原生手感的底部标签栏，平板与桌面端自适应切换为左侧导航栏与多栏分屏工作台——绝不套用任何假手机边框外壳——并内置完整 `localStorage` 本地持久化与可选的 Web Audio 机械触觉音效。

- 目标受众：需要快速、可离线使用的路线遥测、传动系统保养追踪与精准胎压建议的日常城市骑行者、通勤车手、技师及电助力通勤用户。
- 产品目标：为用户提供一个首屏即预置丰富数据的零延迟实用工具，让拖动查看路线海拔、记录一次通勤、检视零件磨损百分比、调校前后轮胎压以及追踪每周减碳与车费节省，都拥有操作阳极氧化精密骑行码表般的顺滑质感。
- 语气风格：专业、沉静、触觉化、实用主义——克制的仪表盘标签、等宽表格数字精度，无社交信息流干扰，无浮夸营销话术。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, outDir: 'dist' }`，确保所有静态资源在任意子路径下都能正确加载且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk` (500, 600, 700)、`@fontsource/plus-jakarta-sans` (400, 500, 600, 700) 与 `@fontsource/jetbrains-mono` (400, 500, 600, 700)，并在 `tailwind.config.js` 中分别映射到 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部品牌信息、默认单车档案、预置通勤路线（每条路线含 32 个海拔与速度遥测采样点）、初始零件磨损数据、近期通勤记录及省费换算参数集中在单一 `src/content.ts` 模块中，方便单文件替换变量与文案。
  - 在 React 状态中实现与 `window.location.hash` 双向同步的 Hash 路由（`#/`、`#/maintenance`、`#/psi`、`#/impact`），保证深链访问与浏览器前进/后退在纯静态托管下完全一致。
  - 在 `src/lib/storage.ts` 中实现带版本号的 `localStorage` 持久化，覆盖已记录通勤、零件磨损里程、自定义零件、保养记录、已保存胎压预设、当前单车、单位制偏好（公制/英制）、单程交通费率及音效静音状态，并提供一键「重置演示数据」操作。
  - 在 `src/lib/audio.ts` 中通过 Web Audio API 实现克制的程序化机械音效（切换标签与开关的 18ms 滤波机械棘轮轻响、图表拖动时按 60ms 节流的 10ms 轻滴答、记录通勤或重置保养时的双谐波清脆完成提示音）。仅在首次用户手势后初始化 `AudioContext`，增益保持柔和（`<= 0.08`），并严格遵循持久化的静音开关。
  - 所有数字读数、计数器、图表刻度、PSI 数值与里程显示均启用 `font-variant-numeric: tabular-nums`，并在全部过渡动画和 SVG 环形动画中尊重 `prefers-reduced-motion: reduce`。

## 变量
- `[BRAND]` — 应用品牌名称（默认值：「踏频城市」）。展示在导航栏、顶部徽标与页面标题中的虚构骑行工具品牌。
- `[BIKE_MODEL]` — 主力通勤单车型号（默认值：「轻铝通勤 8S」）。显示在当前单车切换胶囊与保养工作区中的虚构车型名称。
- `[HOME_CORRIDOR]` — 默认通勤路线名称（默认值：「港湾绿道」）。海拔与速度遥测图默认首条展示的预置城市通勤走廊。
- `[UNIT_SYSTEM]` — 默认计量单位制（默认值："metric"）。填 `'metric'`（km、km/h、m、kg、PSI/BAR）或 `'imperial'`（mi、mph、ft、lb、PSI/BAR）；骑行者也可在应用内实时切换。
- `[TRANSIT_FARE]` — 单程公共交通票价（默认值："3.25"）。每次单程骑行通勤节省的票价数值，用于动态计算周度及滚动节省金额。
- `[CREDIT]` — 在页脚保留小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/bike-commute-maintenance-tracker-app（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请保持相同长度、语气与信息结构，同步改写所有标题、段落、标签与图示内容；布局、色彩、排版与动效规范保持不变。
请将全部文案、资源路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bike-commute-route-maintenance-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
