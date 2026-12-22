---
name: "WebSocket 事件流调试器"
name_en: "WebSocket Event Stream Debugger"
colors:
  swiss_alabaster_canvas: "#F7F8FA"
  pure_instrument_white: "#FFFFFF"
  jet_precision_ink: "#111827"
  inbound_emerald: "#059669"
  outbound_cobalt: "#1D4ED8"
  backpressure_crimson: "#DC2626"
  hairline_technical_slate: "#E2E8F0"
typography:
  swiss_ui_chrome_filter_pills_inspector_tabs: { family: "Inter", weights: [400, 500, 600, 700] }
  endpoint_url_00_01_240s_offsets_bytes_json_payloads_p99_ms: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的分栏式开发者 IDE 工作台，在 1440x900 桌面端完整呈现；在 390x844 移动端切换为清爽的「帧流水 / 检查器」标签页布局。"
radius: "利落 6px 瑞士面板与 4px 方向/主题徽章。"
---

# WebSocket 事件流调试器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士雪花石画布** `#F7F8FA` — 主日间开发者工作台表面
- **纯净仪表白** `#FFFFFF` — 帧流水账、JSON 树面板与出站编辑器
- **墨玉精度黑** `#111827` — 事件名称、JSON 键名与毫秒时间戳
- **入站翡翠绿** `#059669` — 入站 `IN` 帧徽章、已连接脉冲状态与 JSON 差异新增项
- **出站钴蓝** `#1D4ED8` — 出站 `OUT` 客户端帧、激活筛选器及发送/导出操作按钮
- **背压绯红** `#DC2626` — 模拟断线重连帧、p99 抖动尖峰与 JSON 差异移除项
- **细线工程灰** `#E2E8F0` — 1px 瑞士分栏分隔线与表格边框

## 字体排版
- **瑞士风 UI 控件、筛选胶囊与检查器标签页** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **端点 URL、+00:01.240s 时间偏移、字节数、JSON 载荷与 p99 ms 指标** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的分栏式开发者 IDE 工作台，在 1440x900 桌面端完整呈现；在 390x844 移动端切换为清爽的「帧流水 / 检查器」标签页布局。
- 圆角：利落 6px 瑞士面板与 4px 方向/主题徽章。

## 动效语言
- 实时推流或注入 50 帧突发流量时，帧列表流畅追加新行且 SVG 抖动迷你柱图实时平移
- 切换选中帧时即时高亮呈现 JSON 差异变化

## 视觉与图像风格
交互式内联 SVG 吞吐量（msg/sec）与帧间 p50/p99 抖动迷你柱图。

## 品牌语气
瑞士日间工程精度——利落细线分隔、等宽毫秒级时间偏移、高信噪比的即时洞察力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/websocket-event-stream-debugger · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
