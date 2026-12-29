---
name: "创作者订阅营收 CRM 仪表盘"
name_en: "Creator Subscription CRM Dashboard"
rounded: "full"
colors:
  ceramic_canvas: "#F8FAFC"
  pure_frost_surface: "#FFFFFF"
  deep_fintech_navy: "#0B1120"
  slate_card_dark: "#131C31"
  royal_cobalt: "#2563EB"
  luminous_emerald: "#059669"
  signal_amber: "#D97706"
  deep_slate_ink: "#0F172A"
  precision_hairline: "#E2E8F0"
typography:
  workspace_titles_card_headings_and_navigation_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_prose_filter_labels_and_workflow_descriptions: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_financial_figures_mrr_deltas_percentages_and_cohort_matrices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "固定 248px 桌面左侧导航栏配自适应主工作区（max-w-7xl，桌面端内边距 24px，390px 移动端 16px），卡片间距 16px–20px，卡片内边距 20px。"
radius: "仪表盘卡片与弹窗 14px，导航项与按钮 10px，热力图单元格与输入框 8px，等级与状态徽章 999px。"
---

# 创作者订阅营收 CRM 仪表盘 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **陶瓷浅灰白** `#F8FAFC` — 浅色模式主工作台背景
- **纯净霜白** `#FFFFFF` — 浅色模式 KPI 卡片、图表面板、账本行与左侧导航栏
- **深邃金融藏青** `#0B1120` — 通过顶栏主题开关切换后的深色模式工作台背景
- **暗岩卡片蓝** `#131C31` — 深色模式悬浮卡片、侧边导航栏与抽屉面板
- **皇家钴蓝** `#2563EB` — 核心金融科技强调色，用于 MRR 面积曲线、激活导航、图表高亮与主 CTA
- **流光祖母绿** `#059669` — 第二强视觉强调色，用于 NRR 增长徽章、高留存热力格、挽回 MRR 与启用规则标签
- **警示琥珀橙** `#D97706` — 逾期账单警告、高流失风险会员标签与流失提醒
- **深岩墨蓝** `#0F172A` — 浅色模式主标题与高对比度等宽财务数字
- **精密浅框线** `#E2E8F0` — 浅色模式 1px 清晰边框（深色模式下配对 #23304A）

## 字体排版
- **工作台标题、卡片标题与导航标签** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **正文文案、筛选标签与工作流描述** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽财务数字、MRR 增幅、百分比与群组矩阵** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：固定 248px 桌面左侧导航栏配自适应主工作区（max-w-7xl，桌面端内边距 24px，390px 移动端 16px），卡片间距 16px–20px，卡片内边距 20px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 定制内联 SVG 面积图/柱状图/环形图、留存热力矩阵、宝石色调首字母头像与 Lucide 图标，零外部图片 URL。

## 形状与圆角
- 圆角规范：仪表盘卡片与弹窗 14px，导航项与按钮 10px，热力图单元格与输入框 8px，等级与状态徽章 999px。（规范档位：`full`）

## 动效语言
- 在概览、群组、账本与自动化视图之间执行 180ms 利落切换过渡
- 支持悬停追踪的交互式 SVG 图表十字准星与悬浮明细提示卡
- 在流光浅色与深邃藏青深色模式间切换时呈现 200ms 平滑色彩过渡
- 订阅者档案检查抽屉以 220ms cubic-out 曲线从右侧滑入
- 全面遵循 prefers-reduced-motion 减少动态效果偏好

## 品牌语气
通透流光、权威清晰、冷静克制，兼具金融科技级精度与极佳等宽数字可读性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/creator-subscription-crm-dashboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
