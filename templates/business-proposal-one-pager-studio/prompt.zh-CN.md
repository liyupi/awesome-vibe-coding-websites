> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 商业提案单页工作室

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
面向 [BRAND]（虚构的工作室提案制作台）的商业实用型分屏客户提案与高管单页方案生成器。在 1440x900 视口首屏即刻进入利落的双栏起草工作台：（1）吸顶 56px 顶部操作栏，配备几何文档 SVG 徽标 + [BRAND] 字标、4 个一键视觉主题胶囊（瑞士网格 / 刊物专论 / 黑曜高管 / 技术蓝图）、纸张尺寸切换（A4 / 美式信纸 US Letter）、「导出高清 PNG」按钮（使用内置字体将当前提案单页真实绘制至干净的 2 倍离屏 HTML5 Canvas 并下载清晰 .png，绝无画布污染问题）、「打印 / 保存 PDF」按钮（触发专用单页 @media print CSS 隐藏所有编辑器界面元素），以及由 localStorage 持久化的「已存草稿 (N)」抽屉按钮；（2）左侧实时编辑栏（桌面端 420px，390px 移动端切换为编辑/预览标签页），条理清晰地分为 4 个可折叠/标签切换区块——项目与客户页眉（工作室名称 [STUDIO_NAME]、客户名称 [CLIENT_NAME]、提案标题 [PROPOSAL_TITLE]、有效期窗口、强调色色块选择器）、范围与交付物（增删改排具体交付项并附工时/负责人标签）、分阶段排期（4 个可编辑的第 1 周–第 4 周里程碑），以及三档报价与条款（编辑基础版 / 推荐版 / 驻场版方案与报价金额、切换推荐高亮、调节首付比例 25%–50%，实时自动计算应付定金及 14 天账期条款）；（3）右侧实时纸张画板，精准按比例呈现 A4 / 美式信纸提案单页并带柔和纸张悬浮阴影，随每次键入与主题切换即时刷新——包含工作室抬头与提案编号、高管目标摘要、结构化交付物清单、可视化横向四周里程碑条、高亮推荐档位的三列报价矩阵、实时定金明细，以及简洁的双栏签字确认区；（4）滑出式「已存草稿」抽屉，在 localStorage 中预置 2 份逼真的代理商提案，支持保存新草稿、复制、载入与删除。

- 受众：设计代理机构、自由开发者、战略顾问，以及需要促成高客单价常年顾问服务与冲刺项目的 B2B 创始人。
- 目标：为顾问与设计机构提供极速、设计工作室水准的单页提案工具，完全离线即可导出真正高清的 PNG 与单页 PDF 客户交付文件。
- 调性：利落、高管级、实用、高信任感——瑞士刊物印刷工艺与零摩擦 SaaS 效率的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/lib/exportPng.ts 中采用纯离屏 HTML5 Canvas 2D 绘制（A4 为 1654x2339 / US Letter 为 1700x2200），直接读取实时提案状态与当前主题配色，确保「导出高清 PNG」在完全离线环境下 100% 稳定运行且零 DOM 污染报错。
  - 内置专用 @media print 样式表（@page { size: A4 portrait; margin: 0; }），打印时隐藏所有编辑器与顶栏外框，仅干净输出单页提案纸张；在 src/content.ts 中集中管理初始示例提案，并将草稿持久化至 localStorage。

## 变量
- [BRAND] — 工作室工具名称（默认：「一页提案所」）。虚构的单页提案生成应用名称
- [STUDIO_NAME] — 默认发起方工作室（默认：「北极星产品工作室」）。发送初始提案的虚构代理机构
- [CLIENT_NAME] — 默认客户名称（默认：「维伦商贸」）。初始提案中的虚构客户公司
- [PROPOSAL_TITLE] — 默认提案标题（默认：「结账体验重构与设计系统冲刺方案」）。逼真的客户项目标题
- [STUDIO_EMAIL] — 默认工作室邮箱（默认：「proposals@northstarstudio.example」）。提案单页上的虚构机构联系邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/business-proposal-one-pager-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/business-proposal-one-pager-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
