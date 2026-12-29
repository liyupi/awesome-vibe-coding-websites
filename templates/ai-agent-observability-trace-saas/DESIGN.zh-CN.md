---
name: "AI 智能体可观测性与链路追踪 SaaS"
name_en: "AI Agent Observability Trace SaaS"
rounded: "full"
colors:
  deep_obsidian_canvas: "#07080C"
  carbon_instrument_panel: "#0E1118"
  elevated_trace_surface: "#151A24"
  razor_structural_border: "#222A3A"
  luminous_ice_ink: "#F1F5F9"
  cool_telemetry_slate: "#94A3B8"
  luminous_cyan_signal: "#22D3EE"
  emerald_delta_green: "#10B981"
  amber_bottleneck_warning: "#F59E0B"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_interface_controls: { family: "Inter", weights: [400, 500, 600] }
  trace_waterfall_json_payloads_sdk_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大宽度 1320px 的居中精密容器，移动端 20px / 桌面端 36px 外边距，区块间以锐利 1px #222A3A 分割线界定，调试器面板内部采用 16px–24px 紧凑仪器级内边距，核心营销板块纵向间距 80px–104px。"
radius: "利落的开发者精密风格：主面板与调试器外壳 8px 圆角，代码块与卡片 6px 圆角，瀑布流条与微徽章 4px 圆角，9999px 全圆仅用于状态指示圆点与紧凑型胶囊开关。"
---

# AI 智能体可观测性与链路追踪 SaaS — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑曜石画布** `#07080C` — 主视口背景，并在首屏叠加克制的径向荧光网格氛围光晕
- **碳黑仪表盘面** `#0E1118` — 调试器外壳、Bento 指标卡、SDK 代码框、定价卡与弹窗表面
- **浮层链路高亮底** `#151A24` — 选中态瀑布流行、激活检验选项卡、下拉胶囊与悬停表面抬升
- **锐利 1px 结构边框** `#222A3A` — 1px 网格边框、时间轴标尺刻度、表格分割线与代码面板分隔线
- **冰白荧光主墨** `#F1F5F9` — 主标题、等宽 KPI 数值、激活选项卡标签与高对比度核心读数
- **冷灰遥测辅墨** `#94A3B8` — 次级说明文字、Span 元数据标注、坐标轴刻度与代码注释
- **荧光青信号色** `#22D3EE` — 主品牌强调色，用于 Planner/Retrieval 瀑布流条、聚焦描边与首屏光晕
- **翡翠成本差绿** `#10B981` — Synthesizer 链路条、降本增效徽章、通过态安全护栏评估与节省高亮
- **琥珀瓶颈告警** `#F59E0B` — 延迟热点链路条、冗余上下文提醒与工具调用重试遥测标记

## 字体排版
- **展示与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **链路瀑布流、JSON 载荷与 SDK 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大宽度 1320px 的居中精密容器，移动端 20px / 桌面端 36px 外边距，区块间以锐利 1px #222A3A 分割线界定，调试器面板内部采用 16px–24px 紧凑仪器级内边距，核心营销板块纵向间距 80px–104px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码原生绘制的开发者遥测视觉：交互式甘特追踪瀑布流条、自定义内联 SVG Token 消耗面积图、加密 VPC 数据流拓扑图、语法高亮 SDK 代码片段、几何 SVG 交织脉冲徽标与 Lucide 图标，零外部图片。

## 形状与圆角
- 圆角规范：利落的开发者精密风格：主面板与调试器外壳 8px 圆角，代码块与卡片 6px 圆角，瀑布流条与微徽章 4px 圆角，9999px 全圆仅用于状态指示圆点与紧凑型胶囊开关。（规范档位：`full`）

## 动效语言
- 切换 Trace 场景或开关「模拟前缀缓存优化」时，瀑布流甘特条以 260ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡宽度与偏移位置。
- 首屏调试器背后叠加 18s 缓慢循环的微弱青/翡翠径向渐变漂移（在 prefers-reduced-motion 下自动暂停）。
- Span 行、SDK 选项卡与定价卡提供 160ms 边框亮度提亮反馈，滑块拖动实时重算价格时采用 tabular-nums 等宽数字对齐。
- 弹窗采用 200ms 缩放淡入过渡，支持 Escape 键与遮罩点击关闭。

## 品牌语气
技术严谨、利落克制、以实测指标说话：由系统工程师写给系统工程师，杜绝空洞的 AI 营销辞藻。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-agent-observability-trace-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
