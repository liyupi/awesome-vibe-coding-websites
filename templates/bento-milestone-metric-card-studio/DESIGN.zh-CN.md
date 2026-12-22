---
name: "Bento 里程碑指标卡片工作室"
name_en: "Bento Milestone Metric Card Studio"
colors:
  studio_canvas_mist: "#F3F4F8"
  electric_cobalt: "#2563EB"
  tangerine_pop: "#F97316"
  emerald_signal: "#10B981"
  obsidian_ink: "#0F172A"
  crisp_hairline: "#E2E8F0"
typography:
  giant_milestone_numbers_bento_card_display_titles: { family: "Bricolage Grotesque", weights: [600, 700, 800] }
  tile_labels_customer_quotes_studio_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  delta_percentages_chart_ticks_export_resolution: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用清爽分栏工作台：左侧 340px 可滚动属性检查器 + 中右侧画板舞台，按所选精确宽高比居中呈现实时 Bento 卡片；390x844 移动端切换为流畅的分页堆叠布局。"
radius: "通过实时滑块自由调节 Bento 磁贴圆角（12px–28px），搭配利落的 10px 工作室控件。"
---

# Bento 里程碑指标卡片工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作台雾灰画布** `#F3F4F8` — 工作台外部画板背景
- **电光钴蓝** `#2563EB` — 默认钴蓝 Bento 主题主强调色与激活态控件
- **亮橘活力橙** `#F97316` — 辅助增长活力高亮与预设强调色
- **翡翠信号绿** `#10B981` — 正向环比增长胶囊与目标完成进度环
- **曜石墨黑** `#0F172A` — 高对比工作室顶栏与暗色主题画布
- **利落细线** `#E2E8F0` — 属性检查器边界与细腻画板点阵网格

## 字体排版
- **超大号里程碑数字与 Bento 卡片展示标题** — Bricolage Grotesque（OFL），字重 600/700/800。请自托管字体文件。
- **磁贴标签、客户证言与工作室控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **增长百分比、图表刻度与导出分辨率** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用清爽分栏工作台：左侧 340px 可滚动属性检查器 + 中右侧画板舞台，按所选精确宽高比居中呈现实时 Bento 卡片；390x844 移动端切换为流畅的分页堆叠布局。
- 圆角：通过实时滑块自由调节 Bento 磁贴圆角（12px–28px），搭配利落的 10px 工作室控件。

## 动效语言
- 实时预览舞台上的主题与宽高比切换具备流畅的 220ms cubic-bezier 形变过渡（开启 prefers-reduced-motion 时即时切换）
- 一键切换预设时伴随趋势折线实时插值过渡

## 视觉与图像风格
100% 锐利的程序化 SVG/Canvas 数据图形嵌入模块化 Bento 磁贴（渐变面积趋势线、环形目标进度表、渠道占比迷你柱状图、细腻画板噪点/点阵网格）。

## 品牌语气
现代编辑级设计工具——明快考究的色彩工艺、锐利的等宽数字排版、毫不费力的细腻触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-milestone-metric-card-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
