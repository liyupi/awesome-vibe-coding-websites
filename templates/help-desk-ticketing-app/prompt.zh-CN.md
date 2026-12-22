> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工单支持系统

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向 [BRAND]（[TEAM_NAME]）的高速 B2B 客户支持收件箱与 SLA 工单系统 Web 应用。在桌面端 1440x900 首屏即刻打开预填充数据的实时三栏支持工作台（加载时绝不留空）：（1）左侧队列与导航栏（桌面端 220px，移动端 390px 抽屉）：耳机勾选徽标 + [BRAND]、带自动更新未读/待处理角标的实时队列筛选器（「未分配」、「紧急 SLA」、「指派给我」、「全部待处理」、「已解决」）、「CSAT 与 SLA 分析」标签页以及客服在线状态栏（[AGENT_NAME] · 在线）；（2）工单列表栏（320px）：搜索输入框、优先级/标签筛选，以及 9 条写实的虚构企业客户工单（如「SSO SAML 证书轮换失败」、「批量导入触发 Webhook 重试激增」、「席位按比例折算发票咨询」——均为虚构企业，采用相对时间如「距 SLA 剩余 12 分钟」、「1 小时前」，零日历年份），并配有醒目的红色紧急 SLA 倒计时胶囊；（3）实时工单对话流与回复编辑器面板：顶栏包含工单编号（`TKT-4082`）、实时状态下拉框（待处理 / 等待中 / 已解决）、优先级下拉框（紧急 / 高 / 普通）、负责人切换器与可编辑标签；按时间顺序排列的对话消息清晰区分纯白客户/公开回复气泡与暖琥珀色内部客服备注；底部回复编辑器提供清爽的「公开回复」与「内部备注」切换标签、可点击的「快捷宏」下拉菜单（一键插入预设排障话术）、「知识库片段」选择器（插入精简帮助文档引用）以及可用的「发送回复 / 标记已解决」按钮，操作后立即同步更新对话流、队列计数并持久化至 localStorage；（4）右侧客户上下文侧边栏（290px）：虚构客户档案、企业套餐等级（「企业版 · 140 席位」）、MRR 指标、近期产品健康状态以及可点击查看的历史工单列表；（5）支持效能分析视图：专属 KPI 指标条（首次响应中位数 `6m 14s`、SLA 达标率 `97.4%`、CSAT 满意度 `4.88 / 5.0`）+ 锐利的 SVG 每日工单量与响应时长柱状图，与 localStorage 中实时已解决工单数保持联动持久化。

- 受众：B2B SaaS 技术支持团队、客户成功负责人、技术客户经理以及企业内部 IT 服务台。
- 目标：交付一款迅捷、无干扰的多栏工单收件箱，让 SLA 队列管理、公开回复与内部备注切换、快捷宏模板、客户上下文与 CSAT 数据分析在纯离线环境下无缝运转。
- 调性：利落、临危不乱、高效、高信号密度——现代工程级技术支持运营体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中集中定义 9 条详实的虚构 B2B 支持工单、6 套快捷回复宏、5 条知识库片段、客户企业档案以及分析图表数据；并将所有回复、内部备注、状态/负责人变更与已解决工单持久化至 localStorage。

## 变量
- [BRAND] — 工单系统产品名称（默认值：「中继台」）。虚构的客户支持平台名称
- [TEAM_NAME] — 支持团队标签（默认值：「企业级支持运维组」）。工作区队列团队标题
- [AGENT_NAME] — 当前登录支持客服（默认值：「林若汐」）。虚构的支持主管姓名
- [SLA_TARGET_MIN] — 紧急工单首次响应 SLA（默认值：「15 分钟 SLA」）。紧急工单 SLA 徽章文案
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/help-desk-ticketing-app（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
