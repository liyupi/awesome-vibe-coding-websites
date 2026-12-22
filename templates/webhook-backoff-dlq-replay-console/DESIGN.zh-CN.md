---
name: "Webhook 退避与 DLQ 重放控制台"
name_en: "Webhook Backoff & DLQ Replay Console"
colors:
  institutional_alabaster: "#F8FAFC"
  pure_console_white: "#FFFFFF"
  slate_ink: "#0F172A"
  delivered_emerald: "#059669"
  retry_amber: "#D97706"
  dlq_crimson: "#DC2626"
typography:
  swiss_console_headings_queue_filters_metric_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  http_status_codes_ms_delays_hmac_hex_signatures_json_payloads: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 列瑞士系统控制台，在 1440x900 桌面端完整容纳 KPI 指标条 + 退避 SVG 图表 + DLQ/HMAC 工作台；在 390x844 移动端转为清爽的纵向标签页布局。"
radius: "利落 6px 卡片与 4px HTTP 状态徽章。"
---

# Webhook 退避与 DLQ 重放控制台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机构雪花石** `#F8FAFC` — 主日间瑞士工作区背景
- **纯净控制台白** `#FFFFFF` — 退避图表、HMAC 验签器与 DLQ 事件台账卡片
- **岩板墨蓝** `#0F172A` — 主标题、HTTP 链路日志与利落瑞士网格边框
- **投递翡翠绿** `#059669` — HTTP 200 成功投递事件、有效 HMAC 徽章与重放成功状态
- **重试琥珀黄** `#D97706` — 在途指数退避队列与 HTTP 429 限流链路记录
- **死信绯红** `#DC2626` — 耗尽重试的死信队列事件、HTTP 502/504 故障与无效签名告警

## 字体排版
- **瑞士风控制台标题、队列筛选器与指标标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **HTTP 状态码、毫秒延迟、HMAC 十六进制签名、JSON 载荷** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 列瑞士系统控制台，在 1440x900 桌面端完整容纳 KPI 指标条 + 退避 SVG 图表 + DLQ/HMAC 工作台；在 390x844 移动端转为清爽的纵向标签页布局。
- 圆角：利落 6px 卡片与 4px HTTP 状态徽章。

## 动效语言
- 批量重放进度动画依次扫过已勾选的 DLQ 事件，将 HTTP 502/504 实时过渡为 200 OK 并显示实时延迟 ms
- 切换「无抖动」与「完全抖动」时，退避时间线 SVG 上的分散散点柱条即时过渡

## 视觉与图像风格
纯粹的瑞士技术矢量图表：指数退避与惊群抖动分散 SVG 及投递漏斗遥测图。

## 品牌语气
瑞士日间系统可靠性美学——手术室级雪花石白清澈度、利落的翡翠绿/琥珀黄/绯红投递语义色、等宽 HTTP 链路日志，零暗黑霓虹冗余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/webhook-backoff-dlq-replay-console · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
