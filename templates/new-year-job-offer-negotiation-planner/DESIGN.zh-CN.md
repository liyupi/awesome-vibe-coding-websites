---
name: "新年 Offer 总包对比与谈薪规划器"
name_en: "New Year Job Offer Negotiation Planner"
rounded: "full"
colors:
  alpine_porcelain_canvas: "#F4F6FA"
  crisp_paper_surface: "#FFFFFF"
  swiss_graphite_ink: "#0D1522"
  alpine_cobalt: "#1E40AF"
  swiss_signal_red: "#DC2626"
  mint_ledger_emerald: "#047857"
  cerulean_bonus_sky: "#0284C7"
  equity_violet: "#6D28D9"
  stipend_amber: "#D97706"
typography:
  swiss_editorial_display_ui_sans: { family: "Instrument Sans", weights: [400, 500, 600, 700] }
  tabular_financial_ledger_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "严谨的 max-w-[1320px] 瑞士网格容器，桌面端外边距 20px–28px，移动端边距 16px，卡片间距 16px、内边距 20px–24px，以 1px 水平细线清晰区隔输入区与实时核算区。"
radius: "精密瑞士几何圆角：外层工作台卡片 18px，内嵌指标子板与输入槽 12px，紧凑操作按钮 8px，状态徽章 9999px 全圆角胶囊。"
---

# 新年 Offer 总包对比与谈薪规划器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阿尔卑斯瓷白画布** `#F4F6FA` — 主磨砂日光工作区画布，叠印淡雅 24px 瑞士建筑细点网格。
- **澄净纸面** `#FFFFFF` — 利落抬升的瑞士卡片与台账表面，配 1px 板岩细边框（#D8E1EC）。
- **瑞士石墨墨黑** `#0D1522` — 核心标题、数值读数与台账正文主色，确保 WCAG AAA 对比度。
- **阿尔卑斯钴蓝** `#1E40AF` — 核心分析强调色，代表堆叠柱状图基本年薪层、激活态开关与基准 Offer 标识。
- **瑞士信号红** `#DC2626` — 锐利瑞士编辑强调色，用于新年特辑徽标、打印导出焦点及负差额/通勤损耗警示。
- **薄荷台账绿** `#047857` — 正向净现金差额胜出徽章、有效时薪冠军标识与谈薪准备度进度条。
- **蔚蓝奖金青** `#0284C7` — 交互式 SVG 堆叠柱状图与图例中的目标绩效奖金层配色。
- **股权深紫** `#6D28D9` — SVG 堆叠柱状图中估值折算年股票授予层与 0.7x/1.0x/1.5x 倍数标识色。
- **补贴琥珀** `#D97706` — 堆叠柱状图中签字费与远程/健康补贴层配色。

## 字体排版
- **瑞士编排展示与界面无衬线** — Instrument Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **财务台账等宽体** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：严谨的 max-w-[1320px] 瑞士网格容器，桌面端外边距 20px–28px，移动端边距 16px，卡片间距 16px、内边距 20px–24px，以 1px 水平细线清晰区隔输入区与实时核算区。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯瑞士矢量工艺，零外部照片或图床资源：几何光圈十字徽标 SVG、交互式多层 SVG 堆叠柱状图、横向 SVG 通勤折算 vs 名义时薪对比条及 1.5px Lucide 矢量图标。

## 形状与圆角
- 圆角规范：精密瑞士几何圆角：外层工作台卡片 18px，内嵌指标子板与输入槽 12px，紧凑操作按钮 8px，状态徽章 9999px 全圆角胶囊。（规范档位：`full`）

## 动效语言
- 所有仪表盘卡片、图表与输入控件首屏即刻可见（opacity: 1，无 clip-path 隐藏陷阱）。
- 切换保守 0.7x、基准 1.0x、乐观 1.5x 估值情景或调整 Offer 参数时，SVG 堆叠柱高与各分段以 300ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡。
- 视图切换器、基准 Offer 选择与核对清单勾选提供 180ms 利落高亮过渡与 active:scale-[0.98] 触感反馈。
- 全部 SVG 过渡与微交互全面尊重 prefers-reduced-motion。

## 品牌语气
理性分析、沉静克制、透明严谨、瑞士编辑感且赋权于人——宛如按建筑网格纪律精雕细琢的私人财富核算表。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-job-offer-negotiation-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
