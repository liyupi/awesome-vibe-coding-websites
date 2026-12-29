---
name: "便当格实时服务器热力网格"
name_en: "Bento Live Server Heatmap Grid"
rounded: "full"
colors:
  deep_obsidian_stage: "#070A10"
  bento_telemetry_surface: "#0D121B"
  recessed_matrix_well: "#090D14"
  technical_hairline_border: "#1C2535"
  idle_cell_slate: "#131A26"
  emerald_peak_ramp: "#10B981"
  cyan_peak_ramp: "#06B6D4"
  amber_peak_ramp: "#F59E0B"
  crisp_telemetry_white: "#F1F5F9"
  muted_axis_slate: "#8896AC"
typography:
  card_header_title_palette_labels_kpi_captions_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  cluster_id_floating_cell_metric_tooltip_axis_coordinates_kpi_figures_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，居中呈现紧凑暗色 Bento 热力卡片（桌面宽 clamp(540px, 48vw, 660px)，内边距 22px–24px）于充裕 #070A10 留白中。16×7 网格桌面格宽 26px–30px、间距 5px；390x844 手机端宽 calc(100vw - 24px)、14px–16px 紧凑微格、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "暗色 Bento 外壳 22px 圆角配 1px 技术细线；矩阵凹槽与底部 KPI 微砖 14px 圆角；桌面 6px（手机 3px）校准热力微格；悬浮检视提示框 10px 圆角；分段周期标签、色板切换胶囊、状态角标与右下角控制胶囊均为 9999px 全圆角。"
---

# 便当格实时服务器热力网格 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑曜石舞台** `#070A10` — 默认 100dvh 均匀纯色画廊舞台画布
- **便当遥测卡面** `#0D121B` — 居中可观测性 Bento 卡片外壳与角落控制胶囊
- **凹嵌矩阵展槽** `#090D14` — 16×7 热力网格容器槽、分段标签轨与 KPI 微砖
- **技术极细边线** `#1C2535` — 1px 卡片外框、内部 Bento 分隔线与网格微描边
- **闲置格石墨灰** `#131A26` — 全部色板通用的 0 级闲置热力格底色
- **翡翠峰值色阶** `#10B981` — 默认 Emerald 色板核心高亮强调（#0D3B2E -> #34D399）
- **青蓝峰值色阶** `#06B6D4` — Cyan 色板核心高亮强调（#0C3347 -> #38BDF8）
- **琥珀峰值色阶** `#F59E0B` — Amber 色板核心高亮强调（#3D280A -> #FBBF24）
- **清冽遥测白墨** `#F1F5F9` — 集群主标题、悬浮提示读数与 KPI 数值（对比度 >15:1）
- **沉静坐标灰蓝** `#8896AC` — 分片行标（N01–N07）、槽位序号、图例说明与未选中标签（对比度 >5.7:1）

## 字体排版
- **卡片标题、色板名称、KPI 说明与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **集群编号、悬浮格遥测提示、坐标轴、KPI 数值与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，居中呈现紧凑暗色 Bento 热力卡片（桌面宽 clamp(540px, 48vw, 660px)，内边距 22px–24px）于充裕 #070A10 留白中。16×7 网格桌面格宽 26px–30px、间距 5px；390x844 手机端宽 calc(100vw - 24px)、14px–16px 紧凑微格、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码 Bento 遥测热力网格，采用精密校准 CSS 亮度色阶令牌与利落 Lucide 矢量图标——零外部图片或图表 CDN。

## 形状与圆角
- 圆角规范：暗色 Bento 外壳 22px 圆角配 1px 技术细线；矩阵凹槽与底部 KPI 微砖 14px 圆角；桌面 6px（手机 3px）校准热力微格；悬浮检视提示框 10px 圆角；分段周期标签、色板切换胶囊、状态角标与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 悬浮提示框顺滑追踪：150ms cubic-bezier(0.22, 1, 0.36, 1) 丝滑滑移指标胶囊至任意悬停或聚焦微格上方。
- 周期切换波浪过渡：280ms 细腻按列微错峰亮度过渡，在 7D、30D 与 90D 数据集间流畅演进 16×7 矩阵。
- 色板同步变色：220ms 全格同步色彩过渡，即时刷新 Emerald、Cyan、Amber 的 5 级强度色阶、图例色块与焦点环。
- 微格悬停聚焦与微滴答：120ms 锐利内高光框与轻微 scale(1.08) 浮起，联动节流手势解锁 Web Audio 悬停微滴答。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，暂停实时微脉冲且微格与提示框清爽无抖动落位。

## 品牌语气
技术感暗色 Bento 精密排版、清晰可观测性遥测、沉静视觉层级与轻快开发者实用美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-live-server-heatmap-grid · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
