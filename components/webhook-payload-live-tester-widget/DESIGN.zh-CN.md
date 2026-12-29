---
name: "Webhook 负载实时测试组件"
name_en: "Webhook Payload Live Tester Widget"
rounded: "none"
colors:
  obsidian_studio_void: "#050608"
  graphite_panel_surface: "#0C0E13"
  carbon_well: "#12161F"
  stark_grid_hairline: "#252B37"
  chalk_primary_ink: "#F3F5F8"
  slate_muted_ink: "#8B95A7"
  signal_emerald: "#10B981"
  throttle_amber: "#F59E0B"
  electric_cyan: "#38BDF8"
  fault_crimson: "#F43F5E"
typography:
  component_display_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_microcopy: { family: "Inter", weights: [400, 500, 600] }
  json_payload_hmac_digest_telemetry_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "零装饰居中工作室视口（min-h-screen flex items-center justify-center p-4 sm:p-8）。组件外壳锁定真实可复用卡片比例（w-full max-w-[740px]）。内部采用严格 1px 极简网格分割，单元格内边距 12px–16px，紧凑控件间距 8px，所有毫秒与字节计数均启用 tabular-nums 等宽数字对齐。"
radius: "克制建筑精度：主卡片外圆角 4px，内部控件徽章 2px，分栏与外框贴合的网格分割线 0px，仅实时遥测状态点与右下角迷你胶囊采用 9999px 全圆角。"
---

# Webhook 负载实时测试组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜画布深底** `#050608` — 默认深色模式下的纯平统一全视口舞台背景（无渐变或多余噪点干扰）
- **石墨面板表层** `#0C0E13` — Webhook 测试主卡片背景，通过利落 1px 极简细线与舞台深底分离
- **碳黑凹槽底色** `#12161F` — 代码编辑器凹槽、分段控件底座及遥测子单元格背景
- **极简网格细线** `#252B37` — 建筑感 1px 网格分割线、结构边框与分栏标尺
- **粉白主文字** `#F3F5F8` — 主要等宽数据、激活按钮与高对比度标题文字
- **石板灰辅色** `#8B95A7` — 字段标签、行号、次级遥测注释与未激活标签页
- **信号翡翠绿** `#10B981` — HTTP 200 OK 状态徽章、HMAC 已验签锁标、延迟脉冲柱状图及发送脉冲光束
- **限流琥珀黄** `#F59E0B` — HTTP 429 限流响应徽章、重试倒计时进度条与 JSON 数值高亮
- **电极天青** `#38BDF8` — JSON 键名高亮、HMAC 摘要轮换扫光与键盘焦点描边
- **故障绯红** `#F43F5E` — HTTP 503 临时故障徽章与异常追踪柱条

## 字体排版
- **组件展示标题与区块标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与微文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **JSON 负载、HMAC 摘要与遥测数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：零装饰居中工作室视口（min-h-screen flex items-center justify-center p-4 sm:p-8）。组件外壳锁定真实可复用卡片比例（w-full max-w-[740px]）。内部采用严格 1px 极简网格分割，单元格内边距 12px–16px，紧凑控件间距 8px，所有毫秒与字节计数均启用 tabular-nums 等宽数字对齐。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的开发者仪表视觉：含参考虚线与悬停提示的内联 SVG 延迟脉冲图、四段式耗时拆分条、16px 几何品牌徽标 SVG 与 Lucide 矢量图标。零外部图片或位图资源。

## 形状与圆角
- 圆角规范：克制建筑精度：主卡片外圆角 4px，内部控件徽章 2px，分栏与外框贴合的网格分割线 0px，仅实时遥测状态点与右下角迷你胶囊采用 9999px 全圆角。（规范档位：`none`）

## 动效语言
- 派发信号扫光：点击发送事件时沿顶部 1px 细线触发 320ms 翡翠绿或琥珀黄横向脉冲光束，同时按钮展示内联加载态并平滑切换至投递完成态。
- 脉冲折线柱跃升：每次投递完成时追加一根垂直 SVG 柱条，在 240ms cubic-bezier(0.22, 1, 0.36, 1) 内从基线升起并伴随端点微光脉冲。
- HMAC 密钥轮换闪烁：点击轮换密钥立即更新令牌、重算实时 SHA-256 十六进制摘要，并在签名串上触发 280ms 电极天青微光扫过。
- 触感按压阻尼：主发送事件按钮与分段控件按下时微缩（90ms 内 scale 0.98），悬停与键盘聚焦时呈现清晰的边框对比跃迁。
- 429 重试倒计时：模拟 429 限流响应时，琥珀黄进度条在 3 秒内平滑倒计时并点亮立即重试操作按钮。
- 所有动效均遵循 prefers-reduced-motion: reduce，自动降级为瞬时透明度或状态更新。

## 品牌语气
建筑感、外科手术般精准的高对比开发者仪表风格——利落单色细线网格搭配鲜明翡翠绿 200 遥测与高亮琥珀黄 429 限流信号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/webhook-payload-live-tester-widget · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
