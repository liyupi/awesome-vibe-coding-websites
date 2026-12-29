---
name: "交互式滚动叙事气候数据纪实档案"
name_en: "Scrollytelling Climate Dossier"
rounded: "none"
colors:
  warm_newsprint_stone: "#F5F1E8"
  stark_grid_ivory_paper: "#FBF8F1"
  editorial_ink_black: "#141517"
  archive_graphite_muted: "#52565E"
  stark_hairline_rule: "#D6CFC2"
  deep_atlantic_cobalt: "#1B4B8A"
  signal_ochre: "#C96D1F"
  glacier_slate_wash: "#DCE7F3"
  ochre_thermal_wash: "#F4E2CC"
typography:
  broadsheet_display_headlines_chapter_titles_drop_caps_and_pull_quotes: { family: "Newsreader", weights: [400, 500, 600, 700] }
  navigation_ui_filter_tabs_labels_and_crisp_explanatory_deck_copy: { family: "Inter", weights: [400, 500, 600] }
  coordinates_telemetry_deltas_chart_axes_phase_markers_and_tabular_grid_metrics: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "严谨的大报瑞士网格节律：由 1px #D6CFC2 发丝边框界定的 1360px 最大宽度档案框架，移动端 20px / 桌面端 40px 栏距，叙事卡片内 64ch 舒适阅读行宽，各大纪实展区垂直留白 88px–120px。"
radius: "克制犀利的印刷网格锐度：大报分栏、数据表与图表框采用 0px–2px 利落直角，交互筛选按钮采用 4px 微倒角，仅章节跳转圆点与分帘把手使用 9999px 极简圆角。"
---

# 交互式滚动叙事气候数据纪实档案 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调新闻纸** `#F5F1E8` — 贯穿整篇长文纪实档案的档案馆暖石色新闻纸主背景
- **极简格象牙纸** `#FBF8F1` — 悬浮图版框体、叙事长文卡片、方法论抽屉与数据表格表面
- **编辑刊印墨黑** `#141517` — 高对比度文学衬线展示标题与长篇正文主墨色
- **档案石墨灰** `#52565E` — 图注、坐标轴刻度、记者署名、经纬网格与方法论脚注色
- **发丝网格线** `#D6CFC2` — 利落的 1px 瑞士编辑分栏线、表格分隔线与图表底格线
- **深海大西洋钴蓝** `#1B4B8A` — 标志性主数据强调色，用于深海冷流矢量、冰川质量等高线、清洁能源占比与当前激活章节
- **信号赭橙** `#C96D1F` — 标志性次级数据强调色，用于表层暖流异常、+1.4°C 偏移高亮、摘录引文竖线与交互分帘滑块把手
- **冰川岩蓝淡底** `#DCE7F3` — 柔和海洋测深图版底色与基准期冷异常方差填充区
- **赭石热区淡底** `#F4E2CC` — 暖热异常高亮带与编辑强调摘录底纹

## 字体排版
- **大报展示标题、章节题目、首字下沉与编辑摘录引文** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **导航界面、筛选标签、控件说明与利落导语正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **经纬坐标、遥测增减量、图表坐标轴、阶段标记与等宽电网指标** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：严谨的大报瑞士网格节律：由 1px #D6CFC2 发丝边框界定的 1360px 最大宽度档案框架，移动端 20px / 桌面端 40px 栏距，叙事卡片内 64ch 舒适阅读行宽，各大纪实展区垂直留白 88px–120px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 本地原创矢量 SVG 编辑制图（风格化大洲投影、动态温盐环流样条、高山冰川地形等高线、热力等温线场）、定制 SVG 多层遥测图表与极简网格排印卷首扉页。零外部地图瓦片、零商业图库摄影、零外部资源链接。

## 形状与圆角
- 圆角规范：克制犀利的印刷网格锐度：大报分栏、数据表与图表框采用 0px–2px 利落直角，交互筛选按钮采用 4px 微倒角，仅章节跳转圆点与分帘把手使用 9999px 极简圆角。（规范档位：`none`）

## 动效语言
- 跨越 6 个粘性纪实章节的滚动驱动 SVG viewBox 镜头平滑推拉缩放与洋流虚线流动动画
- 随当前章节编号（01–06）同步切换的多层遥测曲线与柱状图过渡动画
- 支持指针拖拽与键盘操控的垂直分帘滑块，实时对照基准期与偏移期地球系统图版
- 区域清洁电网探索仪内平滑的堆叠柱宽度过渡与表头点击重排动效
- 来源方法论抽屉利落的右侧边缘滑入过渡（240ms cubic-bezier(0.22, 1, 0.36, 1)）

## 品牌语气
权威、沉静、博物馆级印刷调查新闻气质——严谨克制、极佳可读、结构严密，完全杜绝煽情夸张。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/scrollytelling-climate-dossier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
