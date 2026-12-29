---
name: "赛博朋克霓虹 HUD 轨道遥测站"
name_en: "Cyberpunk Neon HUD Telemetry Site"
rounded: "none"
colors:
  deep_carbon_ground: "#07080D"
  tactical_chassis_surface: "#0E111A"
  recessed_terminal_well: "#05060A"
  electric_cyan_signal: "#00F0FF"
  hot_signal_magenta: "#FF2A85"
  warning_amber: "#FACC15"
  tactical_grid_slate: "#1E293B"
  polar_signal_white: "#E2F1F8"
  muted_telemetry_steel: "#8BA3B5"
typography:
  angular_chamfered_hud_display: { family: "Chakra Petch", weights: [500, 600, 700] }
  tactical_ops_body_briefings: { family: "Space Grotesk", weights: [400, 500, 600] }
  clearance_terminal_orbital_coordinates: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "在 max-w-[1360px] 居中布局内构筑锐利战术仪表网格，纪律严明的 16px–24px 模块间距、紧密精准的倒角描边，以及 60px–80px 桌面端区块节奏（390px 移动端 40px）。"
radius: "零柔圆胶囊膨胀：锐利 45° 倒角切边（机箱面板采用 12px–20px clip-path 多边形切角，按钮采用 8px 倒角），搭配 0px 锐利内部终端分隔线。"
---

# 赛博朋克霓虹 HUD 轨道遥测站 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深碳黑曜底** `#07080D` — 主夜间虚空黑曜背景，最大化发光 HUD 信号对比度
- **战术机箱面** `#0E111A` — 45° 倒角模块舱提升表面，用于雷达控制板、防火墙节点卡与规范展板
- **终端深井黑** `#05060A` — 深度下沉内腔底色，承托 HTML5 Canvas 轨道雷达视窗与交互式安全终端
- **电光青信号** `#00F0FF` — 核心战术遥测高光，用于雷达扫描光束、正常中继锁定、激活边框与终端提示符
- **高能信号洋红** `#FF2A85` — 高优先级入侵探测脉冲、隔离告警徽章、威胁矢量线与危急遥测高亮
- **警示琥珀黄** `#FACC15` — 警戒权限横幅、高负载节点提醒与轨道漂移提示
- **战术网格灰** `#1E293B` — 精密 1px 结构框线、雷达测距环与非激活 HUD 分割线
- **极地信号白** `#E2F1F8` — 超高可读性主展示标题、数字指标与终端输出正文（在 #07080D 上达 WCAG AAA）
- **静谧遥测钢灰** `#8BA3B5` — 次级轨道坐标、延迟注记与技术说明文字（在 #07080D 上达 WCAG AA）

## 字体排版
- **棱角倒角 HUD 展示体** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **战术作战正文与简报** — Space Grotesk（OFL），字重 400/500/600。请自托管字体文件。
- **权限终端与轨道坐标等宽体** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1360px] 居中布局内构筑锐利战术仪表网格，纪律严明的 16px–24px 模块间距、紧密精准的倒角描边，以及 60px–80px 桌面端区块节奏（390px 移动端 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的赛博 HUD 可视化：带荧光余晖轨迹、卫星轨道与锁定准星的实时交互 HTML5 Canvas 轨道雷达仪、配锐利内联 SVG L 型边角支架的 CSS 45° 倒角面板、交互式 SVG 神经防火墙拓扑导管，以及三幅原创内联 SVG 战术架构线图——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：零柔圆胶囊膨胀：锐利 45° 倒角切边（机箱面板采用 12px–20px clip-path 多边形切角，按钮采用 8px 倒角），搭配 0px 锐利内部终端分隔线。（规范档位：`none`）

## 动效语言
- 干脆无过冲的战术锁定过渡（140ms–200ms cubic-bezier(0.2, 0.8, 0.2, 1)），呼应军规级 HUD 目标捕获手感。
- 实时 HTML5 Canvas 轨道雷达以 60fps 旋转电光青（#00F0FF）荧光扫描扇区，掠过同心测距环与运行中的卫星光点，并将动态十字准星瞬间锁定至操作员点击的光点或扇区。
- 神经防火墙 SVG 导管在正常流态下脉动青色数据包，在模拟入侵探测期间闪烁洋红预警矢量，并在 prefers-reduced-motion 下平稳静止。
- 所有区块在首屏绘制即完整可见（严禁使用 opacity: 0 或 clip-path 的 IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
锐利、战术化、夜间静谧且克制严谨——精确的轨道公里数、毫秒级数据包延迟、节点状态码与清晰的三色信号层级，严禁出现任何公历年份或老套科幻年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cyberpunk-neon-hud-telemetry-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
