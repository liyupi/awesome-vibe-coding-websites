> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 键盘优先看板与迭代速率工作台

请严格按照以下规范构建本网站。将方括号中的 [VARIABLES] 替换为你自己的内容，其余设计、布局、交互与技术实现保持一致。

## 简介
[BRAND] 是一款极致敏捷、零后端、键盘优先的研发迭代看板与实时交付速率分析工作台，专为 [TEAM_NAME] 执行 [CYCLE_LABEL] 而打造。打开页面即进入锁死视口高度的黑曜石磨砂玻璃驾驶舱，默认预载 14 条以 [ISSUE_PREFIX] 为编号前缀的逼真虚构研发任务：内置四列丝滑拖拽看板（待办 Backlog、进行中 In Progress、评审中 Review、已交付 Shipped）、可实时调节的每列在制品 WIP 上限护栏、即时呼出的 `Cmd+K` 快速建单与状态指令面板、负责人与优先级筛选胶囊、侧滑任务详情检查抽屉、随卡片移动实时重算的交互式 SVG 燃尽图（Sprint Burndown）与交付周期散点图（Cycle-Time Scatter）、一键 CSV/JSON/Markdown 迭代总结导出以及完整的 `localStorage` 本地持久化。

- 目标受众：追求触感敏锐的键盘流看板操作、并希望即时洞察迭代燃尽曲线与周期耗时反馈的研发负责人、资深工程师、技术创始人与高吞吐产品团队。
- 产品目标：让访客打开页面即可立刻操控一场真实感十足的研发迭代——拖拽或用键盘移动任务卡、实时触发 WIP 超限护栏警报、观察燃尽图与周期散点图同步重算、使用 `Cmd+K` 指令面板执行快捷动作，并一键导出结构化迭代报告。
- 语气与气质：专注、凌厉、工程化且沉静——将黑曜石暗色磨砂玻璃的克制美学与荧光青、流光紫遥测强调色融合，摒弃一切营销干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要求：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下正确加载且不输出 source map。
  - 在 `src/main.tsx` 中直接导入 `@fontsource/inter`（400、500、600、700）、`@fontsource/space-grotesk`（500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），零外部字体 CDN 链接。
  - 在桌面端与移动端均将应用外壳严格锁定于视口高度（`html, body, #root { height: 100dvh; overflow: hidden; }`），采用清晰的三行 CSS Grid 布局（52px 顶部指令栏、`minmax(0, 1fr)` 主工作区、30px 底部状态与快捷键细条），为内部看板列配置 `min-height: 0` 与独立纵向滚动，确保 `document.documentElement.scrollHeight` 绝不超过视口高度且页面下方零空白溢出。
  - 将全部默认品牌文案、两套可切换虚构迭代周期（Cycle 14 与 Cycle 15）、14 条以上虚构研发工单、虚构工程师成员名单、子系统标签与初始 WIP 上限集中于单一文件 `src/content.ts`。
  - 将完整工作区状态（迭代数据、工单列表、列排序、WIP 上限、当前筛选条件、分析区折叠状态）持久化到 `localStorage`（键名由品牌 slug 派生），具备安全结构校验回退与一键重置工作区功能。
  - 实现全局键盘快捷键监听（`Cmd/Ctrl+K` 打开指令面板、`C` 快速新建任务、`J/K` 上下选中任务卡、`H/L` 左右跨列移动选中卡片、`Enter` 打开详情检查抽屉、`Escape` 关闭弹窗与抽屉、`?` 切换快捷键浮层），当焦点位于 `input`、`textarea` 或 `select` 内时自动安全忽略单键触发。

## 变量
- [BRAND] — 工作台品牌名称（默认："极速看板 VelocityBoard"）。展示在顶部导航栏、页面标题、导出文件名前缀与可选页脚署名条。
- [TEAM_NAME] — 研发团队名称（默认："核心运行时研发组"）。展示在工作区徽章与导出的迭代总结报告中。
- [CYCLE_LABEL] — 当前迭代周期标题（默认："第 14 周期 · 边缘内核"）。仅使用相对周期编号，严禁出现公历日期或年份。
- [ISSUE_PREFIX] — 工单编号前缀（默认："VB"）。2–4 位大写字母，用于生成工单编号（如 VB-101、VB-102）。
- [ACCENT_COLOR] — 主荧光遥测强调色 HEX（默认："#22D3EE"）。用于激活聚焦描边、实时燃尽曲线与激活胶囊的电光青色。
- [CREDIT] — 在页脚保留一行小字 "Template by VibeFather" 链接至 https://vibefather.ai/t/kanban-sprint-velocity-studio（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量取值不同，请按相同长度、语气与信息结构全面改写标题、正文与标签，同时保持布局、配色、字体与动效不变。
所有文案、数据与链接统一存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-kanban-sprint-velocity-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
