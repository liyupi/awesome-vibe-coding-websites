> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 自由职业全栈顾问简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[ROLE_TITLE]）打造一份锐利的双模式全栈工程顾问简历与客户预约简报，集中整洁地放在 src/content.ts 中，便于 2 分钟编辑。精准技术编辑风配色：干净的制图纸（#F8F9FA）、纯白表面（#FFFFFF）、石板碳墨（#10141B）、工程钴蓝（#1D4ED8）、已验证可用性翡翠绿（#059669），以及细微发丝边框（#DCE1E8）。区块：（1）粘性工具与预约栏（在 @media print 中隐藏）：字母组合徽章 + [BRAND]、实时可用性状态点（'Open for 2-Week Sprint · Booking Window 2'）、浅色/深色主题切换、'Copy Email' 按钮，以及醒目的 'Print / Save PDF CV' CTA（`window.print()`）；（2）高管顾问 Hero 与已验证技术栈条：左侧设置 [BRAND]、[ROLE_TITLE]、简洁的 2 句工程专长，以及 3 个头条交付 KPI（'14 Shipped Production Systems'、'99.98% Uptime SLA'、'<120ms Median P95'）；右侧显示交互式冲刺可用性日历条（接下来 4 个双周冲刺档位，显示 Booked / Open 状态——零日历年）+ 'Book Discovery Call' 模态触发按钮；（3）透明合作模式与交互式范围估算器：在日费率（[DAY_RATE]）与固定范围冲刺套餐（Architecture Audit 1 wk / MVP Build 3 wks / Performance Rescue 2 wks）之间切换，外加用于周数与技术栈复杂度的交互式滑块，实时计算预估投入与交付物；（4）可衡量客户成果与系统索引：可按技术栈领域（All / Backend & APIs / Frontend & Perf / Cloud Infra）筛选 4 个虚构客户合作案例（例如 HarborPay、MetricFlow、Kestrel Logistics、PulseDoc），展示挑战、已交付架构，以及表格化的前后对比 SVG 指标条；（5）经验时间线、核心技术栈与教育账本：使用任职时长的清晰表格化历史（零日历年）；（6）严格的 ATS 友好 @media print CSS，隐藏交互式估算器滑块、筛选器和顶部工具栏，使 Print / Save PDF 输出一份锐利的 1-2 页黑墨白底 A4/US Letter 承包商能力表与简历（[CONTACT_EMAIL]）。

- 受众：独立全栈开发者、兼职技术负责人、DevOps 顾问和自由软件架构师，用于推销工程顾问长期合作与固定冲刺。
- 目标：交付一个高信任度的工程顾问网站，通过清晰的冲刺定价与成果转化 CTO/创始人访客，同时可打印为干净的 1-2 页 ATS PDF 简历。
- 语气：直接、资深、指标驱动、零炒作——可靠的首席工程权威。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将顾问简介、冲刺窗口、套餐、客户成果、技术栈矩阵和经验历史集中到 src/content.ts 中。
  - 在 src/index.css 中编写严格的 @media print CSS，在纯白 A4/Letter 纸张上以纯黑墨水格式化，使用 break-inside: avoid 并隐藏交互式界面元素。

## 变量
- [BRAND] — 顾问全名（默认："Daniel Cho"）。虚构的独立顾问姓名
- [ROLE_TITLE] — 工程专业头衔（默认："Principal Full-Stack & Cloud Consultant"）。资深咨询定位语
- [DAY_RATE] — 标准咨询日费率（默认："$1,250 / day"）。透明的顾问日费率
- [CONTACT_EMAIL] — 直接预约邮箱（默认："daniel@cho-systems.example"）。虚构的联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/freelance-fullstack-consultant-cv（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/freelance-fullstack-consultant-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
