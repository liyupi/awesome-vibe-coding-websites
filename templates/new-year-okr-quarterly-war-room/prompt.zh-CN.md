> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年 OKR 季度战略作战室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余设计与功能细节保持不变。

## 简介
面向 [BRAND]（[WORKSPACE] · [CYCLE_EDITION]）打造的旗舰级深色季度 OKR 战略作战室 Web 应用。首屏即进入预置完整数据的个人与团队 Q1–Q4 战略指挥工作台，内含可展开的「目标（Objective）—关键结果（Key Result）」层级树、支持实时汇总计算的行内进度滑块、0–10 交通灯信心指数 LED 仪表、SVG 环形周期健康度图表、季度推进柱状图、Q1/Q2/Q3/Q4 与个人/团队多维筛选、以常青周期周（Cycle Week）索引的周度复盘记录、完整的目标与 KR 新增/编辑弹窗、localStorage 本地持久化、带静音开关的 Web Audio 触觉音效反馈，以及真正可用的一键 Markdown 与 JSON 文件导出。

- 目标受众：在新年度周期启动至 Q4 复盘期间，系统管理个人与团队季度 OKR 的创业创始人、研发与产品负责人、小型运营团队以及自律的独立开发者。
- 产品目标：交付一款开箱即用、达到商业旗舰水准的深色 SaaS 生产力 Web 应用，用户无需任何后端即可在浏览器离线浏览、拖拽进度、评估信心、筛选、复盘、增删改查、持久化保存并导出真实的季度 OKR 报告。
- 表达基调：沉静、高管级、利落、高精度的分析质感——拒绝空洞堆砌、拒绝鸡汤口号、严禁任何硬编码的公历年份或具体日期。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径下均可正常加载且不输出 source maps。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.ts` 中映射字体家族。
  - 将所有品牌变量、预置的 Q1–Q4 团队与个人目标、21 条真实感关键结果以及 4 条周期周复盘记录统一收敛在干净的 `src/content.ts` 单文件中，方便用户在两分钟内替换业务数据。
  - 在 `src/lib/audio.ts` 中编写零依赖的 Web Audio API 触觉音效合成器（机械棘轮点击、步进滑块微响、达标泛音提示、柔和删除低音），在首次用户手势后惰性初始化，并持久化保存静音偏好。
  - 将完整工作区状态（目标、关键结果、周度复盘、当前周期周、音效静音状态）持久化至基于 `[BRAND_SLUG]` 生成版本号键名的 `localStorage`，提供安全结构校验兜底回退至 `src/content.ts` 默认数据，并配备「重置示例数据」操作。
  - 在 `src/lib/export.ts` 中通过浏览器原生 Blob 实现真实文件下载：Markdown（`.md`）高管报告导出、JSON（`.json`）工作区快照备份、JSON 状态导入恢复以及带 Toast 提示的一键剪贴板复制。

## 变量
- [BRAND] — 应用名称（默认：「北辰 OKR」）。显示在左侧导航栏顶部与浏览器标签页中的虚构 OKR 战略作战室应用名称。
- [BRAND_SLUG] — URL 与文件标识（默认：「beichen-okr」）。小写连字符标识，用于 `localStorage` 存储键以及导出的 `.md` / `.json` 文件名。
- [WORKSPACE] — 工作区或团队名称（默认：「子午线产品公会」）。显示在作战室顶栏中的虚构公司、工作室或个人公会名称。
- [OWNER_NAME] — 默认负责人姓名（默认：「林昭」）。分配给个人目标及新建复盘记录的虚构工作区负责人姓名。
- [CYCLE_EDITION] — 常青周期标签（默认：「新年战略周期」）。不含任何公历年份的常青年度或季度版本标签（例如「新年战略周期」「年度航线计划」）。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/new-year-okr-quarterly-war-room 的轻量署名链接「Template by VibeFather」（默认：是；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请将所有标题、正文、标签与数据同步改写为对应业务语境，保持同等篇幅、语气与结构；布局、配色、字体与动效规范严格保持不变。
请将所有文案、素材路径与链接集中在单一内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-okr-quarterly-war-room?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
