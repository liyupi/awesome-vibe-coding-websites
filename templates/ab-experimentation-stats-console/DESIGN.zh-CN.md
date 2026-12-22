---
name: "AB 实验统计控制台"
name_en: "AB Experimentation Stats Console"
colors:
  alabaster_paper: "#F8F7F4"
  pure_white_card: "#FFFFFF"
  deep_indigo: "#1E1B4B"
  stat_sig_emerald: "#059669"
  guardrail_crimson: "#DC2626"
  caution_amber: "#D97706"
  grid_hairline: "#E5E7EB"
typography:
  experiment_headlines_statistical_kpi_totals: { family: "Space Grotesk", weights: [500, 600, 700] }
  hypothesis_descriptions_guardrail_labels_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  p_values_z_scores_credible_intervals_sample_sizes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端呈现舒展通栏的分析控制台（左侧 260px 实验台账栏 + 主分析舞台，依次包含 KPI 指标条、贝叶斯后验 SVG + 样本量计算器、分组拆解表及护栏安全矩阵）；390x844 移动端流畅响应式适配。"
radius: "利落的瑞士风 8px 分析面板、4px 结论胶囊与精致 1px 网格线。"
---

# AB 实验统计控制台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪花石膏纸** `#F8F7F4` — 日间瑞士风实验工作台主背景色
- **纯白卡片** `#FFFFFF` — 抬升的后验曲线、样本量计算器与护栏矩阵卡片底色
- **深邃靛蓝** `#1E1B4B` — 核心分析权威锚点、激活实验选中框与主按钮
- **显著翡翠绿** `#059669` — 胜出实验组分布曲线、可放量徽章及正向提升
- **护栏警示红** `#DC2626` — 劣化护栏指标告警、SRM 异常预警与负向尾部阴影
- **审慎琥珀黄** `#D97706` — 尚无定论/样本效能不足的实验徽章
- **网格细线** `#E5E7EB` — 利落的 1px 瑞士统计网格线

## 字体排版
- **实验标题与核心统计 KPI 汇总值** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **实验假设说明、护栏指标标签与操作控件** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **p 值、z 值、可信区间与样本量数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端呈现舒展通栏的分析控制台（左侧 260px 实验台账栏 + 主分析舞台，依次包含 KPI 指标条、贝叶斯后验 SVG + 样本量计算器、分组拆解表及护栏安全矩阵）；390x844 移动端流畅响应式适配。
- 圆角：利落的瑞士风 8px 分析面板、4px 结论胶囊与精致 1px 网格线。

## 动效语言
- 切换实验或切换贝叶斯/频率学派视角时，SVG 后验钟形曲线以 220ms 丝滑重绘（在 prefers-reduced-motion 下瞬时完成）
- 拖动参数滑块时实时瞬时重算所需样本量

## 视觉与图像风格
纯数学 SVG 数据可视化：带零基准竖线与 95% CI 误差须的平滑阴影贝叶斯提升后验密度曲线、逐日累计转化率折线图及护栏差值仪表条。

## 品牌语气
瑞士统计学期刊与现代产品可观测性交融——极致洁净的雪花石膏纸面、深靛蓝专业权威感与精准等宽表格排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ab-experimentation-stats-console · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
