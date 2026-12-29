---
name: "Q1 公司启动会全员大会演示文稿"
name_en: "Q1 Company Kickoff All-Hands Deck"
rounded: "full"
colors:
  warm_obsidian: "#0B0D11"
  architectural_graphite: "#131720"
  slate_hairline: "#242B38"
  alabaster_ink: "#F4F1EA"
  muted_titanium: "#97A0B0"
  champagne_gold: "#D9B36C"
  luminous_amber: "#F3D9A0"
  signal_emerald: "#32D59B"
  glacial_cobalt: "#5A96FF"
  terracotta_alert: "#E06D53"
typography:
  display_headings_monumental_kpi_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_slide_descriptions_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_tabular_metrics_coordinates_shortcut_keys: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在居中 16:9 演示舞台（桌面端 >= 1024px 最大宽度 1360px、aspect-ratio 16/9）内严格执行 12 列瑞士模块化网格，舞台内边距 40px–56px、模块间距 20px–24px，保留克制留白，确保每页清晰易扫读且零纵向裁切；低于 1024px 时平滑切换为可滚动的纵向堆叠瑞士卡片，外边距 16px–20px 且触控热区 >= 44px。"
radius: "建筑感瑞士精度：结构卡片、表格与图表容器采用 2px–4px 利落微圆角；9999px 胶囊圆角仅用于状态标签、筛选筹码与自定义滑块手柄。"
---

# Q1 公司启动会全员大会演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖曜石黑** `#0B0D11` — 主 16:9 幻灯片舞台背景与深色高管画布。
- **建筑石墨** `#131720` — 瑞士 Bento 模块面板、数据卡片、缩略图瓦片与演讲者备注抽屉。
- **岩灰细线** `#242B38` — 1px 瑞士结构网格分隔线、图表参考线与精炼卡片边框。
- **雪花石膏白** `#F4F1EA` — 主标题、大号 KPI 数字与高对比度正文文案。
- **柔雾钛灰** `#97A0B0` — 次级说明文字、坐标轴刻度、页码元数据与快捷键提示。
- **香槟金** `#D9B36C` — 标志性高管强调色，用于核心数据高亮、当前激活标签、底部进度条与主图表轨迹。
- **柔辉琥珀** `#F3D9A0` — 滑块焦点手柄、激活数据节点与悬停态的柔和香槟高光。
- **信号翠绿** `#32D59B` — 正向增长涨幅、健康 40 法则评分徽章、可用性基准与目标达成标识。
- **冰川钴蓝** `#5A96FF` — 图表对比序列、组织拓扑连线与平台层级强调色。
- **陶土警示** `#E06D53` — 经营风险等级标签、利润率底线阈值与风控预警态。

## 字体排版
- **展示标题与大号 KPI 数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文内容、幻灯片说明与演讲备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引、等宽表格数据、坐标刻度与快捷键徽章** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在居中 16:9 演示舞台（桌面端 >= 1024px 最大宽度 1360px、aspect-ratio 16/9）内严格执行 12 列瑞士模块化网格，舞台内边距 40px–56px、模块间距 20px–24px，保留克制留白，确保每页清晰易扫读且零纵向裁切；低于 1024px 时平滑切换为可滚动的纵向堆叠瑞士卡片，外边距 16px–20px 且触控热区 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的瑞士精密 SVG 视觉图解、几何坐标分划盘、交互式数据图表、可点击组织拓扑图与深曜石数据表格。零外部图库照片、零第三方图表库、零剪贴画。

## 形状与圆角
- 圆角规范：建筑感瑞士精度：结构卡片、表格与图表容器采用 2px–4px 利落微圆角；9999px 胶囊圆角仅用于状态标签、筛选筹码与自定义滑块手柄。（规范档位：`full`）

## 动效语言
- 切页过渡：利落的 260ms cubic-bezier(0.22, 1, 0.36, 1) 方向性透明度淡入加 14px 横向位移（在 prefers-reduced-motion 下瞬时切换）。
- 数据图表呈现：切换图表视图、筛选路线图赛道、点选组织小队或拖动 KPI 情景滑块时，SVG 柱高与路径描边以 420ms 平滑过渡。
- 触感演讲控件：工具栏按钮、情景预设胶囊与组织拓扑节点在悬停时呈现 140ms #D9B36C 边框点亮及轻微 0.98 按压缩放反馈。
- 封面环境轨道分划盘：封面外圈 SVG 坐标环以 24s 缓慢低幅持续旋转（在 prefers-reduced-motion 下自动静止）。

## 品牌语气
高管级、建筑感、克制、坦诚且数据驱动——杜绝空洞口号，控制每页文字密度，凸显视觉权威感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/q1-company-kickoff-all-hands-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
