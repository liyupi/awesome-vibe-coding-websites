---
name: "交互式 16:9 种子轮融资路演演示文稿"
name_en: "Interactive 16x9 Seed Pitch Deck"
rounded: "full"
colors:
  daylight_glacier_mist: "#F3F5F8"
  architectural_white: "#FFFFFF"
  frosted_slate_panel: "#E9EEF4"
  swiss_obsidian_ink: "#0D1117"
  slate_graphite: "#4F5B6B"
  swiss_signal_vermilion: "#E13C2A"
  precision_cobalt: "#1F56D8"
  hairline_grid_rule: "#D7DFE9"
typography:
  swiss_grotesque_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  deck_body_notes: { family: "Inter", weights: [400, 500, 600] }
  kpi_numerals_grid_indices: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "桌面端（>=768px）在 1440x900 视口内居中锁定 16:9 比例幻灯片，上下配 48px 磨砂顶栏与 44px 底部进度栏，页内遵循 12 列瑞士网格与 48px 留白；移动端（<768px）优雅适配为全宽纵向卡片与左右触控切页，零横向溢出。"
radius: "利落瑞士建筑几何：16:9 幻灯片外框 12px，磨砂指标卡与架构节点 8px，快捷键提示帽 6px，交互滑块手柄 9999px。"
---

# 交互式 16:9 种子轮融资路演演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光冰川雾灰** `#F3F5F8` — 外围演示舞台底色与柔和磨砂日光控制栏衬底。
- **建筑纯净白** `#FFFFFF` — 核心 16:9 幻灯片画布表面、抬升数据卡及清爽 PDF 打印底色。
- **磨砂板岩浅灰** `#E9EEF4` — 通透日光 Bento 卡片、架构图容器、对比矩阵条带与缩略图底板。
- **瑞士曜石墨** `#0D1117` — 粗重左对齐 Space Grotesk 展示标题、醒目 KPI 大数字与高对比正文。
- **板岩冷石墨** `#4F5B6B` — 次要注释、坐标轴标签、演讲者备注正文与低调运行页脚。
- **瑞士信号朱红** `#E13C2A` — 经典瑞士平面强调色：幻灯片编号（01–12）、关键标尺线、痛点高亮与核心融资诉求锚点。
- **精密钴蓝** `#1F56D8` — 交互式 ARR 跑道曲线、滑块激活轨道、可点击架构信号链路与 SAM/SOM 选中环。
- **精密细网格线** `#D7DFE9` — 1px 瑞士分栏网格线、幻灯片外框细描边、图表基线与快捷键徽章边框。

## 字体排版
- **瑞士无衬线展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **演示正文与备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **KPI 数字与网格索引** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端（>=768px）在 1440x900 视口内居中锁定 16:9 比例幻灯片，上下配 48px 磨砂顶栏与 44px 底部进度栏，页内遵循 12 列瑞士网格与 48px 留白；移动端（<768px）优雅适配为全宽纵向卡片与左右触控切页，零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 锐利定制内联 SVG 图形与瑞士平面视觉锚点：封面几何数据网格、可点击 4 层架构图、Cycle Q1–Q6 增长曲线、嵌套 TAM/SAM/SOM 市场图、实时交互 ARR 跑道曲线、2x2 竞争象限及资金用途环形图，零外部照片或位图。

## 形状与圆角
- 圆角规范：利落瑞士建筑几何：16:9 幻灯片外框 12px，磨砂指标卡与架构节点 8px，快捷键提示帽 6px，交互滑块手柄 9999px。（规范档位：`full`）

## 动效语言
- 220ms cubic-bezier(0.22, 1, 0.36, 1) 方向性水平淡入切页（prefers-reduced-motion 下瞬时切换）。
- 180ms SVG 路径高亮与指标卡交叉淡入（第 5 页架构与第 7 页市场交互）。
- 拖动第 9 页 ARR 跑道与单位经济滑块时 60fps 实时重绘 SVG 折线与 KPI。
- 200ms 磨砂背景淡入与轻缩放展开 G 缩略图总览网格与 N 演讲者备注抽屉。

## 品牌语气
瑞士国际主义排版的克制权威与磨砂日光的通透明晰：利落左对齐层级、克制的单页信息密度、精准等宽数据呈现，零创业空话与浮夸修辞。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-16x9-seed-pitch-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
