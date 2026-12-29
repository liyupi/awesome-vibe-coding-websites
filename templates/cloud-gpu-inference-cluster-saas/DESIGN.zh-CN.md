---
name: "云端 GPU 推理集群 SaaS"
name_en: "Cloud GPU Inference Cluster SaaS"
rounded: "none"
colors:
  obsidian_canvas: "#06070A"
  graphite_panel: "#0D1016"
  carbon_recessed: "#131822"
  hairline_grid: "#1F2633"
  active_hairline: "#303B4F"
  volt_lime: "#C8FF2E"
  signal_cyan: "#22E3FF"
  thermal_amber: "#FFB020"
  titanium_white: "#F4F7FB"
  slate_mist: "#94A3B8"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_interface_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  telemetry_code_pricing_figures: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "精密 1440px 最大宽度建筑感容器，桌面端水平内边距 24px（移动端 16px），核心区块间 1px 结构发丝框线分隔，桌面端纵向节奏 88px–112px（移动端 56px），面板内部填充 16px–24px。"
radius: "硬朗工业几何线条：卡片、按钮与输入框使用 2px–6px 细微切角；全圆角胶囊仅用于微型在线状态灯与指标徽章。"
---

# 云端 GPU 推理集群 SaaS — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石画布** `#06070A` — 全站主背景色
- **石墨面板** `#0D1016` — Bento 卡片、计算器面板与弹窗的浮起表面色
- **炭黑内凹** `#131822` — 代码终端内凹槽、滑块轨道与表头底色
- **发丝网格线** `#1F2633` — 1px 结构网格边框与区块分隔线
- **激活边框线** `#303B4F` — 悬停与聚焦状态下的面板描边
- **伏特青绿** `#C8FF2E` — 主转化 CTA 按钮、实时遥测脉冲与关键基准高亮
- **信号青** `#22E3FF` — 首屏次级视觉主色、边缘路由弧线与吞吐图表曲线
- **热感琥珀** `#FFB020` — 突发流量峰值告警、延迟提醒与活跃负载指示
- **钛白** `#F4F7FB` — 主标题与高对比度数字读数
- **岩灰雾** `#94A3B8` — 正文文案、说明文字与次级标签（曜石底色满足 WCAG AA）

## 字体排版
- **展示与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与界面文案** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **遥测、代码与价格数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：精密 1440px 最大宽度建筑感容器，桌面端水平内边距 24px（移动端 16px），核心区块间 1px 结构发丝框线分隔，桌面端纵向节奏 88px–112px（移动端 56px），面板内部填充 16px–24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的工程视觉质感：自定义 HTML5 Canvas 2D 等轴测 GPU 集群遥测可视化、高精度点阵 SVG 全球边缘网络拓扑图、内联 SVG 基准图表、原理级能力示意图与 Lucide 图标。零外部图片请求、零图库摄影、零厂商 Logo。

## 形状与圆角
- 圆角规范：硬朗工业几何线条：卡片、按钮与输入框使用 2px–6px 细微切角；全圆角胶囊仅用于微型在线状态灯与指标徽章。（规范档位：`none`）

## 动效语言
- 首屏 HTML5 Canvas 以 60fps 渲染伏特青绿（#C8FF2E）与信号青（#22E3FF）等轴测 GPU 网格及实时流式 Token 波形，点击「模拟流量洪峰」时直观加速副本扩缩容。
- 交互式计算器滑块与加速卡档位卡片采用 240ms cubic-bezier(0.22, 1, 0.36, 1) 缓动，平滑更新等宽表格数值与 SVG 对比条形图。
- 全球边缘延迟拓扑图沿 SVG 贝塞尔弧线持续流动数据包脉冲，点击「运行延迟探针」时扩散清脆雷达波纹环。
- 伏特青绿主按钮带微压触感反馈（scale 0.985）与悬停发丝线亮边；全部内容默认可见、零 clip-path 隐藏，完整支持 prefers-reduced-motion。

## 品牌语气
技术化、精准克制、笃定专业、数据优先、杜绝营销空话；用扎实清晰的工程语言与等宽表格数值说话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cloud-gpu-inference-cluster-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
