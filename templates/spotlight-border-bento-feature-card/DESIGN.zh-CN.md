---
name: "聚光边框 Bento 特性卡片"
name_en: "Spotlight Border Bento Feature Card"
rounded: "full"
colors:
  carbon_studio_stage: "#090B10"
  obsidian_card_interior: "#11151F"
  optical_cyan_beam: "#38BDF8"
  amber_signal_node: "#F59E0B"
  brushed_slate_body: "#1E2534"
  frosted_porcelain_stage: "#F4F6F9"
  anodized_bronze_body: "#241D18"
  crisp_optical_ink: "#F1F5F9"
  cool_steel_subtext: "#94A3B8"
typography:
  display_card_heading: { family: "Sora", weights: [500, 600, 700] }
  body_studio_controls: { family: "Inter", weights: [400, 500, 600] }
  schematic_metrics_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "max-w-5xl 居中工作室构图；紧凑顶栏桌面端高 56px（移动端 52px）；首屏舞台居中承载最大宽度 520px 的 SpotlightCard，内边距 24px（移动端 18px），确保卡片、微缩拓扑图、实时遥测与顶栏一键复制 TSX 在 1440x900 与 390x844 首屏完整呈现。"
radius: "外层聚光边框容器 24px（rounded-3xl）配 1.5px 边框环与 22.5px 内遮罩圆角；拓扑舱室 16px（rounded-2xl）；材质芯片与调校控件 10px–12px；遥测与坐标胶囊 999px。"
---

# 聚光边框 Bento 特性卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **碳黑工作室舞台** `#090B10` — 默认黑曜石外观工作室背景，配 4% 透明度细线刻度基准与克制顶部漫射光
- **黑曜石卡片内腔** `#11151F` — 默认哑光卡片内表面，精准遮罩于 1.5px 径向聚光边框之内
- **光学青色光束** `#38BDF8` — 主径向聚光边框峰值高光与 SVG 数据包动态脉冲色
- **琥珀信号节点** `#F59E0B` — 辅助光学强调色，高亮当前聚焦区域节点光环与故障切换遥测徽章
- **拉丝板岩机身** `#1E2534` — 拉丝板岩材质卡片内腔，搭配冷钛银 #CBD5E1 聚光边缘与 #121722 画布
- **磨砂白瓷舞台** `#F4F6F9` — 浅色磨砂白瓷工作室画布，搭配 #FFFFFF 卡片内腔、#0F172A 深墨主字与 #0284C7 光学蔚蓝聚光边框
- **阳极青铜机身** `#241D18` — 温润阳极青铜材质卡片内腔，搭配 #16120F 画布与 #E5A96F 香槟古铜径向聚光边框
- **光学霜白主字** `#F1F5F9` — 深色材质下的高对比主标题与核心指标读数（对比度 >14:1）
- **冷钢辅字** `#94A3B8` — 辅助说明、拓扑图标注与指针坐标元信息（WCAG AA 对比度 >6:1）

## 字体排版
- **展示标题与卡片主标题** — Sora（OFL），字重 500/600/700。请自托管字体文件。
- **界面正文与调校控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **拓扑标注、遥测指标与代码** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：max-w-5xl 居中工作室构图；紧凑顶栏桌面端高 56px（移动端 52px）；首屏舞台居中承载最大宽度 520px 的 SpotlightCard，内边距 24px（移动端 18px），确保卡片、微缩拓扑图、实时遥测与顶栏一键复制 TSX 在 1440x900 与 390x844 首屏完整呈现。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创精密矢量工艺：内联 SVG EdgeRoutingDiagram 拓扑图、24px 几何棱镜 SVG 品牌徽标、<= 4% 透明度校准网格肌理（零外部图片、零抢眼背景光球或生硬渐变丝带）。

## 形状与圆角
- 圆角规范：外层聚光边框容器 24px（rounded-3xl）配 1.5px 边框环与 22.5px 内遮罩圆角；拓扑舱室 16px（rounded-2xl）；材质芯片与调校控件 10px–12px；遥测与坐标胶囊 999px。（规范档位：`full`）

## 动效语言
- 指针追踪径向聚光边框通过 requestAnimationFrame（lerp 0.18）平滑插值指针坐标，支持调节半径（180px–420px，默认 280px）与边框光强（40%–100%，默认 85%），保持 60fps 丝滑光学响应。
- 指针移入前或触屏状态下，温和的利萨如环境轨道以 12s 周期沿卡片边缘巡航，悬停或触控拖拽时平滑交接给实时坐标。
- SVG 路由拓扑图内置三层微视差，随指针反向位移校准网格（±2px）、贝塞尔导流通道（±5px）与节点芯片（±9px），支持关闭/细腻/深景三档调节并在减弱动效时归零。
- SVG stroke-dashoffset 光脉每 2.4s 沿激活通道流转，点击节点后 220ms 内平滑切换强调路径。
- 可选 Web Audio API 光学轻响合成器在节点切换、材质切换与复制确认时输出 14ms 带通脉冲微音，首次交互后初始化并由顶栏静音开关控制。
- 全面遵守 prefers-reduced-motion: reduce，冻结环境巡航、SVG 光脉与视差位移，同时保留清晰聚焦聚光边框与瞬时材质切换。

## 品牌语气
光学精密、工程化、沉静且富触感——宛如精密机加工光学仪器，而非浮夸的营销渐变页。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spotlight-border-bento-feature-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
