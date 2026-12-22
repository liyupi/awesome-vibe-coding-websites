---
name: "季度业务回顾演示文稿"
name_en: "Quarterly Business Review Deck"
colors:
  studio_white: "#FFFFFF"
  graphite_ink: "#111827"
  indigo_signal: "#4F46E5"
  warm_amber: "#F59E0B"
  soft_mist: "#F3F4F6"
  emerald_on_track: "#059669"
  rose_alert: "#E11D48"
typography:
  display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_and_tables: { family: "Inter", weights: [400, 500, 600, 700] }
  financial_figures_and_slide_indices: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "桌面端呈现利落的 16:9 演播室画布（最大宽度 1320px，44px 内边距），外框环绕柔和冷灰底色（#EEF0F4）与底部 56px 演示控制栏。移动端（<768px）自然适配为单列卡片布局，交互控件尺寸 >=44px 且零横向溢出。"
radius: "数据面板 10px，部门标签与按钮 6px，红绿灯状态徽标 999px。"
---

# 季度业务回顾演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **影棚纯白** `#FFFFFF` — 主幻灯片画布背景
- **石墨深墨** `#111827` — 标题、核心数值与高对比度高管摘要面板
- **靛蓝信号** `#4F46E5` — 主强调色、ARR 柱条、激活筛选器与封面视觉顶栏
- **暖琥珀** `#F59E0B` — 需关注指标、风险中 OKR 与琥珀色重点标注
- **柔雾浅灰** `#F3F4F6` — 柔和卡片表面与图表网格底纹
- **翡翠正常** `#059669` — 正向增长差值与正常推进状态灯
- **玫红告警** `#E11D48` — 客户流失、合同缩减柱条与高危风险标识

## 字体排版
- **展示级大标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与数据表格** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **财务数据与页码索引** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端呈现利落的 16:9 演播室画布（最大宽度 1320px，44px 内边距），外框环绕柔和冷灰底色（#EEF0F4）与底部 56px 演示控制栏。移动端（<768px）自然适配为单列卡片布局，交互控件尺寸 >=44px 且零横向溢出。
- 圆角：数据面板 10px，部门标签与按钮 6px，红绿灯状态徽标 999px。

## 动效语言
- 流畅的带方向性切页过渡（200ms ease-out），并提供 prefers-reduced-motion 降级方案。
- 当第 02 页激活时，4 项核心 KPI 记分板数值呈现平滑递增计数动效。
- SVG 瀑布图、留存率曲线与资金燃烧图表支持悬停提示气泡及激活柱条高亮。
- 所有内容默认完整可见，不使用任何隐藏的滚动裁剪状态。

## 视觉与图像风格
纯代码绘制的瑞士风数据可视化：SVG ARR 瀑布桥图、同期群趋势微线图、烧钱与现金跑道双轴图、红绿灯 OKR 进度条与 Lucide 图标，零外部摄影图片。

## 品牌语气
干练、坦诚、数据驱动、高管汇报风；以直白数字搭配精准结论。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/quarterly-business-review-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
