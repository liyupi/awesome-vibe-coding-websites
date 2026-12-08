> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 帮助台工单应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款面向 [BRAND]（[TEAM_NAME]）的高速 B2B 客户支持收件箱与 SLA 工单 Web 应用。在 1440x900 分辨率下首屏即刻打开，进入一个实时、预填充的 3 栏支持工作台（加载时绝不为空）：(1) 左侧队列与导航栏（桌面端 220px，390px 移动端为抽屉式）：耳机勾选标记 + [BRAND]、实时队列筛选器（带自动更新的未读/打开徽标：'Unassigned'、'Urgent SLA'、'Assigned to Me'、'All Open'、'Resolved'）、'CSAT & SLA Analytics' 标签页，以及坐席状态徽标（[AGENT_NAME] · Online）；(2) 工单列表栏（320px）：搜索输入框、优先级/标签筛选器，以及 9 条逼真的虚构客户工单（例如 'SSO SAML certificate rotation failing'、'Webhook retry spikes on batch import'、'Seat proration invoice inquiry'——虚构公司、相对时间 '12m left SLA'、'1h ago'、零日历年），并带有紧急红色 SLA 倒计时胶囊标签；(3) 实时工单会话与编辑区面板：头部含工单 ID（`TKT-4082`）、实时状态下拉菜单（Open / Pending / Resolved）、优先级下拉菜单（Urgent / High / Normal）、负责人切换器，以及可编辑标签；按时间顺序排列的会话消息，清晰区分纯白客户/公开气泡与暖琥珀色内部坐席备注；底部编辑区包含简洁的 'Public Reply' 与 'Internal Note' 标签切换、可点击的 'Macros' 下拉菜单（一键插入预写的故障排查回复）、'KB Snippet' 选择器（插入简短帮助文章引用），以及可用的 'Send Reply / Resolve' 按钮，可立即更新会话和队列计数并保存至 localStorage；(4) 右侧客户上下文侧边栏（290px）：虚构客户资料、组织套餐层级（'Enterprise · 140 Seats'）、MRR、近期产品健康指标，以及可点击的历史工单列表；(5) 支持分析视图：专用 KPI 条（首次响应中位数 `6m 14s`、SLA 合规率 `97.4%`、CSAT `4.88 / 5.0`）+ 清晰的 SVG 每日工单量与响应时间柱状图，并通过 localStorage 持久化实时已解决工单计数。

- 受众：B2B SaaS 支持团队、客户成功负责人、技术客户经理，以及内部 IT 服务台。
- 目标：交付一个快速、无干扰的多栏帮助台收件箱，让 SLA 队列、公开与内部回复、预设宏、客户上下文和 CSAT 分析在离线状态下无缝运作。
- 基调：清晰、压力下保持冷静、高效、高信号——现代工程级支持运营。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中集中管理 9 个丰富的虚构 B2B 支持工单、6 个预设回复宏、5 个知识库片段、客户账户资料和分析数据；将所有回复、内部备注、状态/负责人更新和已解决工单持久化到 localStorage。

## 变量
- [BRAND] — 帮助台产品名称（默认："RelayDesk"）。虚构的客户支持平台名称
- [TEAM_NAME] — 支持团队标签（默认："Enterprise Support Ops"）。工作区队列团队标题
- [AGENT_NAME] — 已登录的支持坐席（默认："Samira Haddad"）。虚构的支持负责人姓名
- [SLA_TARGET_MIN] — 紧急首次响应 SLA（默认："15m SLA"）。紧急工单 SLA 徽章标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/help-desk-ticketing-app（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
