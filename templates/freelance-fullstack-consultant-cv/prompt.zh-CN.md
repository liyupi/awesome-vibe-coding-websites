> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自由职业全栈顾问简历

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[ROLE_TITLE]）打造的利落双模式全栈工程顾问个人简历与客户预约简报，全部内容集中维护在 `src/content.ts` 中，2 分钟即可完成个性化编辑。采用精密技术刊物级配色：制图纸浅灰（#F8F9FA）、纯净白卡片面（#FFFFFF）、石板碳墨黑（#10141B）、工程钴蓝（#1D4ED8）、档期可用翡翠绿（#059669）与克制的细线边框（#DCE1E8）。页面包含六大核心结构：(1) 吸顶工具与预约栏（在 `@media print` 打印态下隐藏）：字母徽标 + [BRAND]、实时档期状态绿点（“开放 2 周冲刺档期 · 第 2 预约窗口”）、浅色/深色主题切换、“复制邮箱”按钮与醒目的“打印 / 导出 PDF 简历”主按钮（`window.print()`）；(2) 资深顾问首屏与认证技术栈带：左侧呈现 [BRAND]、[ROLE_TITLE]、精炼的两句工程专长综述与 3 项核心交付 KPI（“14 套上线生产系统”、“99.98% 可用性 SLA”、“<120ms 中位 P95 延迟”）；右侧展示交互式冲刺档期日历带（未来 4 个双周冲刺窗口，清晰标注已约满 / 可预约状态——不含任何公历年份）+ “预约探索通话”抽屉触发按钮；(3) 透明合作模式与交互式范围估价器：在按日计费（[DAY_RATE]）与固定范围冲刺包（架构审计 1 周 / MVP 构建 3 周 / 性能急救 2 周）间切换，并配交互式周数与技术栈复杂度滑块，实时计算预估预算与交付物清单；(4) 可量化客户成果与系统案例索引：支持按技术领域筛选（全部 / 后端与 API / 前端与性能 / 云基础设施），覆盖 4 家虚构客户合作项目（如 HarborPay、MetricFlow、Kestrel Logistics、PulseDoc），清晰呈现业务挑战、落地架构以及带优化前后对比的等宽 SVG 指标条；(5) 履历时间线、核心技术栈与教育背景台账：利落的表格化履历，使用任职时长而非具体公历年份；(6) 严格的 ATS 友好 `@media print` 样式表，自动隐藏交互式估价滑块、筛选器与顶部工具栏，确保“打印 / 保存 PDF”输出 1–2 页纯白纸黑字的锋利 A4/US Letter 顾问能力说明书与简历（[CONTACT_EMAIL]）。

- 受众：独立全栈工程师、兼职技术负责人、DevOps 顾问，以及承接长期顾问与固定周期冲刺项目的自由软件架构师。
- 目标：打造高信任感的工程顾问主页，既能通过透明冲刺定价与量化成果直接转化 CTO 与创始人访客，又能一键打印成规范的 1–2 页 ATS 兼容 PDF 简历。
- 调性：直接坦诚、资深沉稳、数据说话、零浮夸——令人安心的首席工程师专业权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将顾问档案、冲刺窗口、合作方案、客户成果、技术栈矩阵与工作履历集中维护在 `src/content.ts` 中。
  - 在 `src/index.css` 中编写严格的 `@media print` CSS，以纯白底纯黑字排版 A4/Letter 纸张，设置 `break-inside: avoid` 并隐藏所有交互界面壳层。

## 变量
- [BRAND] — 顾问全名（默认：“周明远”）。虚构的独立技术顾问姓名
- [ROLE_TITLE] — 工程专长头衔（默认：“首席全栈与云架构顾问”）。资深顾问专业定位语
- [DAY_RATE] — 标准日薪报价（默认：“$1,250 / 天”）。公开透明的顾问日费率
- [CONTACT_EMAIL] — 直连预约邮箱（默认：“daniel@cho-systems.example”）。虚构的商务联系邮箱
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/freelance-fullstack-consultant-cv（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/freelance-fullstack-consultant-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
