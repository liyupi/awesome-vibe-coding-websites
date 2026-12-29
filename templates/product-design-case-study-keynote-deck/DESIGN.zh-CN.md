---
name: "产品设计案例复盘演讲稿"
name_en: "Product Design Case Study Keynote Deck"
rounded: "none"
colors:
  stark_alabaster_sheet: "#F7F6F2"
  archival_rag_surface: "#ECEAE2"
  jet_monolith_ink: "#0B0C0E"
  editorial_graphite: "#52555C"
  vivid_cobalt_system: "#1E4BFF"
  signal_friction_vermilion: "#D92D20"
  validated_lift_emerald: "#12805C"
  monolith_hairline_grid: "#D4D1C7"
typography:
  swiss_display_slide_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_body_diagram_labels: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_tokens_metrics_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中 16:9 演示舞台（桌面端在 #ECEAE2 展陈底垫与 1px #D4D1C7 细框内以 max-w-[1280px] aspect-[16/9] 完整居中，全屏时无缝铺满），采用严谨的 12 栏瑞士模数网格、克制的单页信息密度与充裕留白，并在 390px 移动端平滑切换为纵向排布。"
radius: "严谨的瑞士极简纪律：幻灯片画框、基准网格与线框卡片采用 0px 至 2px 锐利直角；交互按钮与胶囊上限 4px；9999px 全圆仅用于微型状态圆点与单选圆钮。"
---

# 产品设计案例复盘演讲稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷白雪花石膏** `#F7F6F2` — 主 16:9 幻灯片画布、打印基底与编辑留白表面
- **档案棉纸浅灰** `#ECEAE2` — 次级线框容器、演讲控栏底色与总览缩略图卡片
- **曜石黑基准墨** `#0B0C0E` — 主瑞士风展示标题、第 10 页纯黑高对比反白展板与基准细线
- **编辑石墨灰** `#52555C` — 分析正文、用户访谈摘录、图表坐标轴刻度与讲者元信息
- **鲜明钴蓝系统色** `#1E4BFF` — 主交互系统强调色，用于新版流程态、激活图表柱条、底部进度轨与令牌聚焦
- **摩擦告警朱红** `#D92D20` — 旧版 UX 痛点标记、可用性流失标注与审计失败警示
- **验证增益翡翠绿** `#12805C` — 正向转化提升标注、WCAG AAA 对比度徽章与预检通过状态
- **极简基准细线** `#D4D1C7` — 1px 瑞士建筑网格分隔线，切分幻灯片分栏、数据表与控制台

## 字体排版
- **瑞士展示幻灯片标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **编辑正文与图示标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引、令牌、指标与计时器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中 16:9 演示舞台（桌面端在 #ECEAE2 展陈底垫与 1px #D4D1C7 细框内以 max-w-[1280px] aspect-[16/9] 完整居中，全屏时无缝铺满），采用严谨的 12 栏瑞士模数网格、克制的单页信息密度与充裕留白，并在 390px 移动端平滑切换为纵向排布。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码原生绘制的瑞士编辑图示与 UI 线框：精密内联 SVG 印刷裁切十字徽标、可点击系统架构图、实时可切换的改版前后界面线框、动态 SVG 漏斗提升图、交互式设计令牌卡片与 Lucide 图标，零外部图片。

## 形状与圆角
- 圆角规范：严谨的瑞士极简纪律：幻灯片画框、基准网格与线框卡片采用 0px 至 2px 锐利直角；交互按钮与胶囊上限 4px；9999px 全圆仅用于微型状态圆点与单选圆钮。（规范档位：`none`）

## 动效语言
- 切页采用 240ms 干脆的方向性水平微位移淡入淡出，在 prefers-reduced-motion 下瞬时硬切。
- 第 07 页切换可用性漏斗用户分群时，SVG 柱条高度与提升差值以 260ms 平滑过渡。
- 第 09 页微交互沙盒提供实时可切换的弹簧 / 干脆 / 减弱动效缓动曲线对比体验。
- G 键缩略图总览网格采用 220ms 缩放淡入，N 键演讲者备注抽屉采用平滑滑入过渡。

## 品牌语气
编辑化、理性分析、严谨克制且坦诚务实：兼具美术馆展签般的清爽质感、扎实可用性数据与资深级产品取舍思考。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/product-design-case-study-keynote-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
