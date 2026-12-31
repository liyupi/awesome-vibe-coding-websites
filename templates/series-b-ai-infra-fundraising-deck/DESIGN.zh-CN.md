---
name: "AI 基础设施 B 轮融资演示文稿"
name_en: "Series B AI Infra Fundraising Deck"
rounded: "sm"
colors:
  vacuum_obsidian: "#06080D"
  carbon_slate: "#0C1018"
  telemetry_panel: "#131A26"
  hairline_grid: "#1D2736"
  titanium_white: "#F3F6FA"
  telemetry_silver: "#8C9BB0"
  phosphor_cyan: "#22E5C6"
  institutional_amber: "#F5A524"
  signal_coral: "#F05252"
typography:
  display_headings_and_hero_kpi_figures: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_bullet_points_and_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  telemetry_counters_tabular_metrics_and_chart_axes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端 16:9 幻灯片画布完整嵌于 100vh 内，保留 24px 外围舞台留白、36px–44px 画布内边距与 20px–24px 网格间距，确保每页清晰易扫读。移动端（< 768px）切换为全宽纵向可滚动幻灯片卡片，内边距 20px、纵向堆叠间距 16px。"
radius: "精密建筑风圆角：外层 16:9 幻灯片画框 12px、内部遥测卡片与沙盒面板 8px、交互按钮与分段开关 6px、热力图单元格与微徽章 4px。"
---

# AI 基础设施 B 轮融资演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **真空黑曜石** `#06080D` — 外层演示视口底色与深色图表底槽
- **碳黑板岩** `#0C1018` — 主 16:9 幻灯片画布表面底色
- **遥测面板** `#131A26` — 抬升的 KPI 卡片、交互沙盒控制区与数据表格底色
- **精密细线** `#1D2736` — 1px 精密边框、图表网格线与演示顶栏分隔线
- **钛金属白** `#F3F6FA` — 主标题、核心大数字与激活态交互标签文字
- **遥测银灰** `#8C9BB0` — 次级说明标签、坐标轴刻度、副标题与脚注
- **磷光青** `#22E5C6` — 主信号强调色：实时遥测光弧、品牌柱状图、激活控件与高净留存热力区
- **机构琥珀** `#F5A524` — 次信号强调色：B 轮基准线、容灾重路由、高扩张阈值与资金亮点
- **警示珊瑚红** `#F05252` — 极克制的诊断强调色，仅用于传统瓶颈指标与模拟节点故障态

## 字体排版
- **展示标题与核心 KPI 大数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文、要点与演讲者备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **遥测计数器、表格等宽数值与图表刻度** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端 16:9 幻灯片画布完整嵌于 100vh 内，保留 24px 外围舞台留白、36px–44px 画布内边距与 20px–24px 网格间距，确保每页清晰易扫读。移动端（< 768px）切换为全宽纵向可滚动幻灯片卡片，内边距 20px、纵向堆叠间距 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密矢量遥测图形、自定义 SVG 架构剖面图、点阵全球集群拓扑图、动态光包路径、交互式 SVG 数据图表与双色调几何矢量高管肖像——零位图图库写真、零第三方外链图片、零 Emoji 图标。

## 形状与圆角
- 圆角规范：精密建筑风圆角：外层 16:9 幻灯片画框 12px、内部遥测卡片与沙盒面板 8px、交互按钮与分段开关 6px、热力图单元格与微徽章 4px。（规范档位：`sm`）

## 动效语言
- 切页采用干脆的方向性淡入叠加 16px 水平位移（220ms cubic-bezier(0.22, 1, 0.36, 1)），严格遵循 prefers-reduced-motion
- 第 1 页与第 4 页边缘集群光弧上持续运行低频 SVG 光纤数据包脉冲动画，在 prefers-reduced-motion 启用时干净暂停
- 滑块或场景切换触发时，基准柱状图、敏感性预测柱状图与资金分配环以 260ms 平滑插值过渡宽度、高度与弧线路径
- 交互矩阵单元格、集群节点、总览缩略图与底部控制坞具备 150ms 触感悬停与聚焦边框高亮（#22E5C6）

## 品牌语气
机构级、严谨、量化、克制且具备技术权威感——零空话、零浮夸修饰，每一页均以扎实数据与交互式实证为锚点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/series-b-ai-infra-fundraising-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
