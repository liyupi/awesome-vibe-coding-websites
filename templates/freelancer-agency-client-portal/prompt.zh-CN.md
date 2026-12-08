> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Freelancer Agency Client Portal

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个完整的客户交付门户 Web 应用，面向 [BRAND]——一家位于 [CITY] 的 [STUDIO_ROLE]，预置了两个活跃项目：[CLIENT_A] 和 [CLIENT_B]。包含项目切换器、里程碑进度概览、可视化交付物审阅界面（带可点击的编号反馈标记，以及 Approve/Request Revisions 状态）、共享文件库、带可打印发票弹窗的发票表格、按项目分组的消息线程，以及持久化在 localStorage 中的深色/浅色切换。

- 受众：自由职业者、精品代理机构及其付费客户，用于跟踪项目里程碑、设计审阅、文件和发票。
- 目标：为客户提供一个平静、高信任度的工作空间，用于审阅交付物、留下标记反馈、下载文件并查看发票。
- 语气：清晰、可靠、有条理、平静且适合直接呈现给客户。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 Tailwind darkMode: 'class'，并使用 localStorage 持久化（默认浅色模式，以确保客户界面清晰）。
  - 将两个预置客户合作项目（[CLIENT_A] 和 [CLIENT_B]）、里程碑、交付物、置顶评审备注、文件、发票和消息集中到 src/content.ts 中，并将变更持久化到带版本号的 localStorage 键下，同时提供“Reset Demo Data”操作。
  - 包含一条简洁的 @media print 规则，以便在任何发票模态框中点击“Print / Save PDF”时，仅在白纸上输出清晰格式化的发票单页。

## 变量
- [BRAND] — 工作室或代理机构名称（默认：“Vellum & Code”）。虚构的工作室或自由职业者品牌
- [STUDIO_ROLE] — 工作室专长（默认：“product design and frontend engineering studio”）。服务的简短描述
- [CLIENT_A] — 主要客户合作（默认：“Harborline Logistics”）。第一个预置的客户公司
- [CLIENT_B] — 第二个客户合作（默认：“Solstice Botanicals”）。第二个预置的客户公司
- [CITY] — 工作室所在城市（默认：“Denver, Colorado”）。打印在发票上的地址城市
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/freelancer-agency-client-portal（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/freelancer-agency-client-portal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
