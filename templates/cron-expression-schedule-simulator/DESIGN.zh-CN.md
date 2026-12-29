---
name: "Cron 表达式调度模拟器"
name_en: "Cron Expression Schedule Simulator"
rounded: "full"
colors:
  swiss_technical_paper: "#F5F6F8"
  instrument_panel_white: "#FFFFFF"
  midnight_instrument_ink: "#0F172A"
  precision_cobalt: "#1D4ED8"
  signal_vermilion: "#DC2626"
  telemetry_emerald: "#059669"
  hazard_amber: "#D97706"
  blueprint_hairline: "#D8DEE8"
  graphite_slate: "#475569"
typography:
  workbench_headings_metric_callouts: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_explanations_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  cron_tokens_matrix_cells_tabular_timestamps: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "8px 瑞士工程模数网格：最大宽度 1400px 自适应容器配 20px 外边距、16px 模块槽距与紧凑 56px 顶部仪表栏，以利落 1px 细边框替代厚重投影，全部数值列强制启用 tabular-nums 等宽对齐。"
radius: "精密技术微圆角：卡片、输入框与矩阵格采用 4px 圆角；微型标签与时间轴条带采用 2px 圆角；仅状态指示圆点与紧凑模式胶囊采用 9999px 全圆角。"
---

# Cron 表达式调度模拟器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士工程纸白** `#F5F6F8` — 明昼主页面底色，衬托清晰的结构层次
- **仪器面板纯白** `#FFFFFF` — 卡片面板、可视化字段矩阵与多时区对照表表面
- **子夜仪器墨黑** `#0F172A` — 高对比首屏 Cron 命令主带、主标题与激活胶囊底色
- **精密信号钴蓝** `#1D4ED8` — 当前字段高亮、24 小时径向主触发刻度、矩阵选中格与主操作按钮
- **警示信号朱红** `#DC2626` — 夏令时碰撞警报、任务重叠冲突弧段、语法错误提示与漏触发洪峰标记
- **遥测健康翠绿** `#059669` — 合法语法确认徽标、无冲突安全窗口与运行中任务指示点
- **风险预警琥珀** `#D97706` — 秋季回拨重复小时警告、高密度突发提示与合并补跑标记
- **蓝图发丝边框** `#D8DEE8` — 模块边界与表格行间的 1px 瑞士建筑级分割线
- **石墨说明灰** `#475569` — 次级标签、字段范围与辅助说明文字（白底符合 WCAG AA 对比度）

## 字体排版
- **工作台标题与关键指标读数** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签、语义说明与控件** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **Cron 词元、矩阵单元格与等宽时间戳** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：8px 瑞士工程模数网格：最大宽度 1400px 自适应容器配 20px 外边距、16px 模块槽距与紧凑 56px 顶部仪表栏，以利落 1px 细边框替代厚重投影，全部数值列强制启用 tabular-nums 等宽对齐。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的精密 SVG 数据可视化与工程图形：定制 24 小时 SVG 径向执行时钟表盘（含多任务同心环与昼夜地平弧）、线性 24 小时触发密度条、交互式宕机恢复时间轴图表，以及几何准星时钟品牌标志。

## 形状与圆角
- 圆角规范：精密技术微圆角：卡片、输入框与矩阵格采用 4px 圆角；微型标签与时间轴条带采用 2px 圆角；仅状态指示圆点与紧凑模式胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 悬停或选中任意 5 位 Cron 字段词元时，联动高亮执行 150ms cubic-bezier(0.2, 0.8, 0.2, 1) 利落过渡
- 修改表达式或切换星期预览时，24 小时径向表盘与线性时间轴的 SVG 刻度与弧段以 220ms 平滑过渡
- 拖动滑块或点选矩阵格时，未来 25 次多时区表、DST 风险徽章、重叠冲突列表与漏触发策略图表均在 10ms 内实时重算刷新
- 全面遵循 prefers-reduced-motion，开启减少动态效果时收起过渡时长并关闭装饰性脉冲动画

## 品牌语气
瑞士明昼精密仪器质感——利落的 1px 建筑发丝网格、高对比子夜墨黑命令主带、等宽数字对齐读数，以及清晰的钴蓝/朱红/翠绿信号编码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cron-expression-schedule-simulator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
