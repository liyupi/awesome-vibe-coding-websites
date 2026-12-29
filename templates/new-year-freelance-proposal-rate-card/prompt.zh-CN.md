> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年自由职业与工作室报价方案生成器

请严格按照下方规范构建本网站。用你自己的内容替换所有 [VARIABLES]；其余布局、配色、排版与交互规范保持不变。

## 简介
为由 [PRINCIPAL_NAME] 主理的独立顾问与精品设计工作室 [BRAND]（[STUDIO_CITY]）打造的 Q1 新年交互式报价单与实时项目范围方案生成器。整体采用温润档案纸与瑞士编辑美学，潜在客户可自由勾选核心服务模块（品牌视觉体系、组件设计系统、旗舰营销官网、交互式 Web App MVP）、切换冲刺节奏（标准节奏 vs 加速冲刺）、选定 Q1 档期与持续顾问增值项，实时测算分项投资总额、三期里程碑付款计划与动态 SVG 冲刺甘特图；同时内置精选案例抽屉、一键 JSON 导出与出版级 `@media print` 正式 PDF 提案打印样式，全部业务内容由单一 `src/content.ts` 文件统一驱动。

- 目标受众：正在为 Q1 品牌升级、设计系统、旗舰官网或 Web 产品冲刺评估独立工作室预算的创始人、产品副总裁、市场总监与采购负责人。
- 核心目标：以透明直观的自助交互体验前置对齐客户预算与范围，即时生成可直接打印或分享的正式项目报价提案。
- 品牌语气：直接坦诚、手作工坊质感、沉着克制、财务高度透明且极度尊重客户时间。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径稳定运行且不含 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/newsreader`（400/500/600）、`@fontsource/dm-sans`（400/500/600/700）与 `@fontsource/jetbrains-mono`（400/500/600），实现 100% 字体自托管。
  - 将 100% 的工作室信息、Q1 档期席位、服务模块、单价、节奏乘数、顾问增项、预设方案、精选案例与采购 FAQ 集中存放于单一强类型文件 `src/content.ts`，方便 5 分钟内完成全站换皮。
  - 以基于 [BRAND] 派生的命名空间，将已选模块、冲刺节奏、顾问增项、所选 Q1 档期与个性化客户简报字段持久化保存至 `localStorage`。
  - 在 `src/index.css` 中编写完整的 `@media print` 样式表，自动隐藏未选模块与交互控件（`.no-print`），输出清爽的 US Letter / A4 正式工作室提案 PDF，包含客户封面抬头、分项报价总账、里程碑付款计划、SVG 排期甘特图与签署确认栏。

## 变量
- [BRAND] — 工作室或独立顾问名称（默认：「简墨设计事务所」）。虚构精品设计工作室或独立实践品牌名。
- [PRINCIPAL_NAME] — 主理人 / 首席顾问姓名（默认：「苏清澜」）。展示于工作室简介与提案签署确认栏的虚构主理人姓名。
- [STUDIO_CITY] — 工作室所在城市与时区（默认：「巴塞尔与布鲁克林」）。显示于报头与页脚的运营城市。
- [SPECIALTY_LINE] — 核心专业领域副标（默认：「品牌视觉体系、旗舰官网与交互产品冲刺」）。展示于首屏封面的精炼业务定位。
- [AVAILABILITY_STATUS] — Q1 档期余量徽章（默认：「Q1 档期开放 · 余 2/3 席位」）。不包含公历年份的常青季度排期状态。
- [CONTACT_EMAIL] — 方案联系邮箱（默认：「proposals@studioverve.example」）。虚构的工作室提案联络邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/new-year-freelance-proposal-rate-card（默认开启；删除本行即可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与案例说明；布局、色彩、字体与动效保持原规范不变。
请将全部文案、报价参数与链接集中在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-freelance-proposal-rate-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
