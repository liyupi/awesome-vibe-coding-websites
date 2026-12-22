---
name: "工单支持系统"
name_en: "Help Desk Ticketing App"
colors:
  inbox_surface_mist: "#F7F8FA"
  thread_paper_white: "#FFFFFF"
  operations_ink: "#111622"
  action_indigo: "#4338CA"
  internal_note_amber: "#FEF3C7"
  urgent_sla_crimson: "#DC2626"
  resolved_emerald: "#059669"
typography:
  app_header_ticket_subject_lines_and_analytics_headlines: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  conversation_messages_internal_notes_macros_and_customer_profiles: { family: "Inter", weights: [400, 500, 600] }
  ticket_ids_tkt_4082_sla_countdowns_response_times_and_mrr_figures: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "桌面端 1440x900 呈现全视口四栏式 B2B 收件箱（220px 队列栏、320px 工单列表、自适应对话流、290px 客户上下文）；移动端 390x844 采用清爽的逐级下钻导航（队列 -> 列表 -> 对话 -> 客户上下文抽屉）。"
radius: "利落的 8px-10px 企业级卡片，搭配 1px 石板灰分割线。"
---

# 工单支持系统 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **收件箱雾白底** `#F7F8FA` — 左侧队列导航栏与右侧客户上下文侧边栏背景
- **对话流纸白** `#FFFFFF` — 当前激活工单对话流、回复编辑器与分析卡片背景
- **运维深墨** `#111622` — 工单主题、对话正文与核心 KPI 数值
- **操作靛蓝** `#4338CA` — 激活队列高亮、发送回复主按钮与快捷宏标签
- **内部备注琥珀黄** `#FEF3C7` — 区分私密内部客服备注的暖色背景（搭配 #B45309 文字）
- **紧急 SLA 绯红** `#DC2626` — 临近违约的 SLA 倒计时胶囊与紧急优先级圆点
- **已解决翡翠绿** `#059669` — 已解决状态徽章与 CSAT 达标指示

## 字体排版
- **应用顶栏、工单主题行与分析模块标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **对话消息、内部备注、快捷宏与客户档案信息** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **工单编号（TKT-4082）、SLA 倒计时、响应时长与 MRR 金额** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：桌面端 1440x900 呈现全视口四栏式 B2B 收件箱（220px 队列栏、320px 工单列表、自适应对话流、290px 客户上下文）；移动端 390x844 采用清爽的逐级下钻导航（队列 -> 列表 -> 对话 -> 客户上下文抽屉）。
- 圆角：利落的 8px-10px 企业级卡片，搭配 1px 石板灰分割线。

## 动效语言
- 队列筛选瞬时切换、公开/内部回复切换时编辑器边框色调清晰变化、操作反馈轻提示流畅过渡，并遵循 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的 SVG 每日工单量与首次响应时长分析柱状图、SLA 达标率进度条，以及利落的几何首字母/企业徽章。

## 品牌语气
利落、临危不乱、高效、高信号密度——现代工程级技术支持运营体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/help-desk-ticketing-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
