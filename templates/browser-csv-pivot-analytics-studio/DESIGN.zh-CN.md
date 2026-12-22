---
name: "浏览器 CSV 透视分析工作台"
name_en: "Browser CSV Pivot Analytics Studio"
colors:
  crisp_ledger_alabaster: "#F8FAFC"
  pure_sheet_white: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  heatmap_cobalt: "#2563EB"
  margin_emerald: "#059669"
  grid_hairline: "#E2E8F0"
typography:
  swiss_workbench_labels_dimension_chips_chart_titles: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_pivot_figures_p95_metrics_row_counts_csv_raw_view: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 列瑞士分析工作区，在 1440x900 桌面端完整容纳透视配置栏 + 热力图透视表 + 细分图表；在 390x844 移动端提供可横向滚动的响应式表格。"
radius: "精密的 6px 卡片圆角与 4px 维度胶囊圆角。"
---

# 浏览器 CSV 透视分析工作台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清透账簿雪花白** `#F8FAFC` — 瑞士日间分析工作区主背景
- **纯白表格面** `#FFFFFF` — 透视网格表面、控制栏与图表卡片
- **深板岩墨黑** `#0F172A` — 表头、右对齐等宽数字与清晰单元格边框
- **热力图钴蓝** `#2563EB` — 按数值比例渐变的半透明热力单元格与选中维度胶囊
- **利润祖母绿** `#059669` — 表现最佳行高亮标注与导出确认徽章
- **网格细线灰** `#E2E8F0` — 清晰的 1px 表格细边框

## 字体排版
- **瑞士工作台标签、维度胶囊与图表标题** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽表格式透视数值、P95 指标、行数统计与原始 CSV 视图** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 列瑞士分析工作区，在 1440x900 桌面端完整容纳透视配置栏 + 热力图透视表 + 细分图表；在 390x844 移动端提供可横向滚动的响应式表格。
- 圆角：精密的 6px 卡片圆角与 4px 维度胶囊圆角。

## 动效语言
- 每次切换行 / 列维度、聚合函数或筛选条件时，零延迟实时重算透视矩阵并同步更新 SVG 细分图表
- 鼠标悬停在热力图透视表任意单元格上时，平滑浮现行列高亮十字准星

## 视觉与图像风格
纯粹的瑞士表格式精度与同步联动的矢量条形图 / 堆叠占比 SVG 图表。

## 品牌语气
瑞士会计报表式清晰明快——锋利利落的细线边框、右对齐等宽表格式数字、柔和钴蓝热力着色，彻底摒弃臃肿的传统 BI 外壳。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-csv-pivot-analytics-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
