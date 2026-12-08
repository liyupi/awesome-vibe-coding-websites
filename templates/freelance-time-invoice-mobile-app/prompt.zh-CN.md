> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 自由职业时间发票移动应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款面向 [BRAND]（[FREELANCER_NAME]）的快速、日常实用、响应式、移动优先的时间追踪与发票生成 PWA。关键要求：绝不要在应用周围绘制假的手机外框或边框——视口本身就是实时应用（<768px 移动端使用清晰的 4 标签底部栏，点击目标 >=44px：Timer、Projects、Invoices、Reports；>=768px 桌面端使用 236px 左侧栏 + 宽敞的分栏视图）。锐利的金融科技账本配色：雪花石膏画布（#F7F7F4）、清晰白色表面（#FFFFFF）、黑曜石墨色（#12151B）、账本祖母绿（#059669）、未开票琥珀色（#D97706）和活跃钴蓝（#2563EB）。加载时预填充丰富的真实数据（绝不为空）：(1) Timer 标签页：实时跳动的表格数字秒表（`01:24:18`），带 Project/Task 选择器、Start/Pause 与 'Log Session' 按钮、快速手动时间录入抽屉/表单，以及 Today's Logged Sessions 列表，显示实时可计费金额（`hrs x hourly rate`）并持久化到 localStorage；(2) Projects 标签页：4 个虚构客户项目（例如 NordGrid Cloud、Atelier Loom、Harbor Health、Kinetic Labs），显示小时费率、未开票小时数、未开票总额 $，并在任何有未开票时间的项目上提供醒目的一键 'Convert Unbilled Hours -> Invoice' CTA；(3) Invoices 标签页：Sent / Paid / Draft 编号发票列表（`INV-0104` 等，零日历年——使用 'Net 15' / 'Issued 4 days ago'）+ 点击预览清晰逐项发票单，带 Mark Paid 开关和 'Print / Save PDF Receipt'（`window.print()` 配合干净的 @media print 隐藏应用导航，以便只打印纯白色发票）；(4) Reports 标签页：干净的 SVG 月度可计费收入与利用率柱状图、Client Revenue Split 明细，以及 Effective Hourly Rate KPI 摘要。

- 受众：独立自由职业者、独立软件顾问、兼职设计师和精品承包商，他们追踪工时并开具清晰的客户发票。
- 目标：交付一款真正可用、响应式、零边框的时间与计费 PWA，可在数秒内从实时秒表 -> 一键逐项可打印发票，并具备 localStorage 持久化。
- 语气：清晰、可信、迅捷、零摩擦——为独立专业人士打造的冷静财务清晰感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中编写 @media print 规则，隐藏导航栏/标签页，以便点击 'Print / Save PDF' 时输出清晰锐利的干净 A4/Letter 逐项客户发票。
  - 在 src/content.ts 中集中管理初始客户项目、已记录会话和发票；在 localStorage 中干净地持久化所有计时器会话、项目和已转换的发票。

## 变量
- [BRAND] — 自由职业者计费应用名称（默认：“Billclock”）。虚构的自由职业时间与发票应用名称
- [FREELANCER_NAME] — 默认个人工作室名称（默认：“Owen Park Studio”）。虚构的自由职业者或咨询公司名称
- [DEFAULT_RATE] — 默认小时费率（默认：“$145/hr”）。默认顾问小时费率
- [STUDIO_EMAIL] — 账单联系邮箱（默认：“billing@owenpark.example”）。发票上使用的虚构账单邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/freelance-time-invoice-mobile-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/freelance-time-invoice-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
