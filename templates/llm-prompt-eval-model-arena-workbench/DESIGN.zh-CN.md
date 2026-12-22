---
name: "LLM 提示词评估模型竞技场工作台"
name_en: "LLM Prompt Eval Model Arena Workbench"
colors:
  warm_alabaster: "#F9F8F5"
  pure_paper_card: "#FFFFFF"
  carbon_ink: "#111827"
  precision_cobalt: "#1D4ED8"
  signal_emerald: "#059669"
  regression_crimson: "#DC2626"
  amber_caution: "#D97706"
  stone_hairline: "#E5E3DC"
typography:
  section_titles_kpi_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_rubric_labels_case_descriptions: { family: "Inter", weights: [400, 500, 600, 700] }
  prompt_diffs_json_outputs_latency_ms_cost_1m: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端呈全宽高清工程控制台布局，含左侧吸顶紧凑用例集侧边栏（220px）、KPI 指标带、双栏帕累托散点图 + 提示词 Diff 查看器，以及全宽评分矩阵配滑出式检视抽屉；390x844 移动端整洁响应。"
radius: "通篇采用利落的瑞士 6px 卡片、4px 评分胶囊与 1px 细线边框。"
---

# LLM 提示词评估模型竞技场工作台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏** `#F9F8F5` — 瑞士日间工作台主背景底色
- **纯白纸面** `#FFFFFF` — 利落的浮起指标卡、评分矩阵与图表表面
- **碳黑墨水** `#111827` — 瑞士风格主标题、表格正文与提示词差异代码
- **精密钴蓝** `#1D4ED8` — 当前候选提示词高亮、帕累托前沿曲线与主操作按钮
- **信号翡翠绿** `#059669` — 评分通过徽标、时延优化与正向增幅
- **回归猩红** `#DC2626` — 评分未通过徽标、JSON Schema 违规与回归告警
- **警示琥珀** `#D97706` — 部分通过/告警单元格与 Token 预算飙升提示
- **浅石细线** `#E5E3DC` — 清晰的 1px 瑞士网格分割线

## 字体排版
- **区块标题与 KPI 数值** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件、评分标准标签与用例描述** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **提示词 Diff、JSON 输出、时延 ms 与每百万 Token 成本** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端呈全宽高清工程控制台布局，含左侧吸顶紧凑用例集侧边栏（220px）、KPI 指标带、双栏帕累托散点图 + 提示词 Diff 查看器，以及全宽评分矩阵配滑出式检视抽屉；390x844 移动端整洁响应。
- 圆角：通篇采用利落的瑞士 6px 卡片、4px 评分胶囊与 1px 细线边框。

## 动效语言
- 点击任意矩阵单元格时，200ms 顺滑滑出右侧详情检视抽屉
- 点击「运行评估扫描」触发模拟逐行重评扫描动画（严格尊重 prefers-reduced-motion）

## 视觉与图像风格
纯高水准代码绘制数据可视化：交互式 SVG 帕累托前沿散点图、微型横向通过率分布条，以及带语法高亮的提示词/JSON 差异对比视图。

## 品牌语气
瑞士技术专著风与精密可观测性交汇——利落网格线、等宽表格数字，摒弃任何暗黑霓虹花哨装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/llm-prompt-eval-model-arena-workbench · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
