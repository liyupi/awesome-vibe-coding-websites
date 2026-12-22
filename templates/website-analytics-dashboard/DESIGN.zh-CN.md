---
name: "网站分析仪表盘"
name_en: "Website Analytics Dashboard"
colors:
  paper: "#FFFFFF"
  slate: "#0F172A"
  indigo: "#4F46E5"
  soft_amber: "#F59E0B"
typography:
  navigation_and_report_titles: { family: "Instrument Sans", weights: [400, 500, 600, 700] }
  numbers_and_chart_labels: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "208px 侧边导航栏、28px 内容槽距与 20px 图表内边距。所有数字沿统一基线对齐；移动端将侧栏折叠为菜单。"
radius: "控件 5px、面板 10px、分隔线 1px。"
---

# 网站分析仪表盘 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸页纯白** `#FFFFFF` — 浅色报告画布
- **深岩板蓝** `#0F172A` — 正文、暗色模式表面与侧边导航
- **靛蓝** `#4F46E5` — 主数据序列、当前激活链接与焦点态
- **柔琥珀** `#F59E0B` — 上一周期虚线对比曲线、对照图例与深色文字标记

## 字体排版
- **导航与报告标题** — Instrument Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **数字与图表坐标标签** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：208px 侧边导航栏、28px 内容槽距与 20px 图表内边距。所有数字沿统一基线对齐；移动端将侧栏折叠为菜单。
- 圆角：控件 5px、面板 10px、分隔线 1px。

## 动效语言
- 趋势线首屏立即绘出，后续数据切换在 180ms 内平滑插值过渡；支持键盘与触控逐点检视。
- 实时访客计数器保持克制微动，并遵循减弱动态效果偏好。

## 视觉与图像风格
原创双序列 SVG 趋势图，配细腻辅助网格、区分度清晰的线型与柔和靛蓝面积填充；绘制清晰可辨的矢量世界地图，支持区域点选、悬浮提示及旁侧带标签国家排行；所有迷你趋势线均由真实聚合数据绘制。

## 品牌语气
冷静、理性、排版层级利落，采用务实的编辑部业务用语。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/website-analytics-dashboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
