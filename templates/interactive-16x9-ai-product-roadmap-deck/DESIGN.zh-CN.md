---
name: "交互式 16:9 AI 产品路线图演示文稿"
name_en: "Interactive 16x9 AI Product Roadmap Deck"
rounded: "full"
colors:
  deep_carbon_obsidian: "#090B0E"
  architectural_panel: "#11151C"
  recessed_grid_surface: "#171C26"
  swiss_signal_vermilion: "#FF4D2E"
  precision_ice_cyan: "#38BDF8"
  verified_emerald: "#10B981"
  pure_swiss_white: "#F8FAFC"
  technical_slate_ink: "#94A3B8"
  swiss_hairline_rule: "#242B38"
typography:
  neo_grotesque_swiss_display_sans_for_slide_headlines_big_kpi_numerals_and_cover_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_neutral_sans_for_concise_slide_points_architecture_specs_and_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  strict_swiss_monospace_for_slide_indices_01_12_quarter_tags_q1_q4_dependency_ids_and_presentation_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440×900 桌面端在 100vh 舞台内居中呈现严格 16:9 演示画布（最大 1240×698），上下搭配 44px 纤薄控制条实现首屏零滚动完整展示；390×844 移动端优雅切换为全宽可滚动单页卡片，保持 16px 外边距与严格 0px 横向溢出。"
radius: "克制的瑞士极简几何圆角：16:9 演示外框与总览卡片 8px，交互模块与按钮 6px，柱状图与编号条 2px，仅微型状态胶囊使用 999px。"
---

# 交互式 16:9 AI 产品路线图演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深碳黑曜底** `#090B0E` — 具备博物馆级瑞士高对比度的演示主舞台与 16:9 幻灯片底色
- **建筑面板层** `#11151C` — 抬升幻灯片模块、路线图泳道格、交互模拟器卡片与总览缩略图卡片
- **凹嵌网格面** `#171C26` — 激活按钮、交互漏斗阶梯、演讲者备注抽屉与 KPI 磁贴背景
- **瑞士朱砂红** `#FF4D2E` — 标志性瑞士主强调色，用于幻灯片编号竖条、关键依赖路径、主焦点状态与风险标识点
- **精密冰晶青** `#38BDF8` — 技术第二强调色，用于预测影响曲线、架构数据流线、激活筛选态与进度条填充
- **核验翡翠绿** `#10B981` — 已交付里程碑状态、评测基准达标项与转化率提升标注
- **瑞士纯白字** `#F8FAFC` — 锐利幻灯片主标题、核心数据大字与瑞士排版视觉锚点（满足 WCAG AAA）
- **技术岩灰字** `#94A3B8` — 辅助要点说明、图表坐标刻度与元信息注脚（满足 WCAG AA）
- **瑞士网格细线** `#242B38` — 1px 模数网格线、表格分隔线与 16:9 幻灯片外框边线

## 字体排版
- **幻灯片主标题、大号 KPI 数字与封面标题使用的新无衬线瑞士展示体** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **精炼幻灯片要点、架构参数与演讲者备注使用的中性无衬线体** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引（01 / 12）、季度标识（Q1–Q4）、依赖编号与演讲计时器使用的严格等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：1440×900 桌面端在 100vh 舞台内居中呈现严格 16:9 演示画布（最大 1240×698），上下搭配 44px 纤薄控制条实现首屏零滚动完整展示；390×844 移动端优雅切换为全宽可滚动单页卡片，保持 16px 外边距与严格 0px 横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 锐利纯代码瑞士风格内联 SVG 图形（神经坐标地平线封面图、2x2 定位象限图、路线图依赖连边、四层架构栈、动态影响预测曲线、五阶段采用漏斗、基准对比条、护城河飞轮）与 Lucide 图标。零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：克制的瑞士极简几何圆角：16:9 演示外框与总览卡片 8px，交互模块与按钮 6px，柱状图与编号条 2px，仅微型状态胶囊使用 999px。（规范档位：`full`）

## 动效语言
- 前后翻页时干脆的方向性淡入与 14px 水平微移（220ms cubic-bezier(0.22, 1, 0.36, 1)）
- 第 05 页点击任意路线图里程碑节点时，SVG 依赖连线即时点亮高亮
- 第 07 页拖动资源分配滑块时，SVG 季度影响预测曲线以 200ms 平滑插值重绘
- G 键 12 页总览缩略图网格与 N 键演讲者备注抽屉的利落浮现过渡（180ms）
- 完整遵循 prefers-reduced-motion：无位移瞬时切页并关闭所有脉冲微动效

## 品牌语气
严谨、建筑感、高管视角且以证据为锚——纯粹瑞士精密排版质感，拒绝冗长文字墙与空洞创业热词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-16x9-ai-product-roadmap-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
