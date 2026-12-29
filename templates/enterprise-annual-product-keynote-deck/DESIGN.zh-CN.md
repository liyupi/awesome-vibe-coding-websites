---
name: "企业年度产品发布会交互演示文稿"
name_en: "Enterprise Annual Product Keynote Deck"
rounded: "none"
colors:
  alabaster_paper: "#F4F4F0"
  monolith_void: "#0B0C0E"
  concrete_cell: "#E7E7E0"
  charcoal_panel: "#15171C"
  grid_hairline: "#CECEC6"
  signal_vermilion: "#FF3B1F"
  cobalt_telemetry: "#0052FF"
  carbon_slate: "#4B4F57"
typography:
  oversized_keynote_headlines_and_hero_kpi_numerals: { family: "Archivo", weights: [600, 700, 800] }
  executive_subheads_concise_bullet_callouts_and_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_counters_live_timer_architecture_specs_and_cli_snippets: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中 16:9 舞台内的严谨瑞士巨石网格（桌面端 `max-w-[1320px] aspect-[16/9]`，`p-6 sm:p-10 lg:p-12` 页内边距与 1px 细线边框）；`<768px` 窄屏下自动转为满宽可滚动建筑卡片且零横向溢出。"
radius: "锐利建筑几何语言：主网格单元与图表容器 `0px`–`4px`（`rounded-sm`），交互控制胶囊 `6px`（`rounded-md`），状态圆点 `9999px`。"
---

# 企业年度产品发布会交互演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪花石纸** `#F4F4F0` — 主浅色演示画布表层，兼顾大屏清晰度与清爽 PDF 打印
- **巨石玄黑** `#0B0C0E` — 外围演示舞台背景、深色章节页（01/04/08/12）与浅色页主墨色
- **混凝格底** `#E7E7E0` — 浅色页微凹技术面板、基准槽道与交互滑块底槽
- **炭石模块** `#15171C` — 深色章节页中的抬升网格单元与架构图容器
- **网格细线** `#CECEC6` — 浅色页 1px 瑞士建筑级分割线（深色页配 #262A33）
- **信号朱红** `#FF3B1F` — 主强调色，用于章节编号、进度条、ROI 亮点曲线与故障切换链路
- **钴蓝遥测** `#0052FF` — 第二工程强调色，用于选中架构节点、基准参照条与交互聚焦框
- **炭岩灰** `#4B4F57` — 浅色页次级技术标注、坐标轴刻度与页脚说明（WCAG AA）

## 字体排版
- **超大发布会标题与核心 KPI 数字** — Archivo（OFL），字重 600/700/800。请自托管字体文件。
- **高管副标题、要点卡片与演讲备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码计数、计时器、架构规格与命令行** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中 16:9 舞台内的严谨瑞士巨石网格（桌面端 `max-w-[1320px] aspect-[16/9]`，`p-6 sm:p-10 lg:p-12` 页内边距与 1px 细线边框）；`<768px` 窄屏下自动转为满宽可滚动建筑卡片且零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化建筑感 SVG 图形与数据可视化：第 01 页坐标点阵、第 02 页 KPI 微折线、第 03 页延迟栈图、第 04 页支柱徽标、第 05 页交互式 6 节点拓扑、第 06 页基准对比条、第 07 页实时 ROI 堆叠图与第 08 页同心安全环。零外部图片 URL。

## 形状与圆角
- 圆角规范：锐利建筑几何语言：主网格单元与图表容器 `0px`–`4px`（`rounded-sm`），交互控制胶囊 `6px`（`rounded-md`），状态圆点 `9999px`。（规范档位：`none`）

## 动效语言
- 240ms cubic-bezier(0.22, 1, 0.36, 1) 方向感翻页过渡（18px 横向位移 + 淡入），prefers-reduced-motion 下瞬时切换。
- 第 05 页分布式架构拓扑图沿激活边持续流动 SVG 数据脉冲，切换故障演练时实时重路由。
- 第 06 页基准标签与第 07 页 ROI 滑块触发 220ms SVG 柱宽与路径顺滑插值。
- 按 G 打开 12 页缩略图总览与按 N 展开演讲者备注面板采用 180ms 干脆模态展开。

## 品牌语气
建筑感、干脆利落、笃定且具瑞士平面编辑气质——零营销空话、克制文本密度与直击要害的工程遥测数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/enterprise-annual-product-keynote-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
