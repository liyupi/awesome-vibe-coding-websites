---
name: "SQL 查询计划索引优化工作台"
name_en: "SQL Query Plan Index Optimizer Studio"
colors:
  swiss_alabaster_canvas: "#F7F8FA"
  pure_instrument_white: "#FFFFFF"
  jet_precision_ink: "#111827"
  cobalt_index_blue: "#1D4ED8"
  bottleneck_crimson: "#DC2626"
  optimizer_emerald: "#059669"
  hairline_technical_slate: "#E2E8F0"
typography:
  swiss_ui_chrome_inspector_labels_diagnosis_prose: { family: "Inter", weights: [400, 500, 600, 700] }
  sql_query_explain_json_text_ms_buffers_cost_ddl_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落高密度的日间工程工作台，在 1440x900 桌面端完整呈现无需冗余滚动，在 390x844 移动端自适应折叠为堆叠标签页。"
radius: "利落的 6px 建筑感面板与 4px 严重度徽章。"
---

# SQL 查询计划索引优化工作台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士雪花石底** `#F7F8FA` — 日间工程工作台主背景
- **精密仪器纯白** `#FFFFFF` — 执行计划节点卡片、SQL 检视面板与 DDL 抽屉底色
- **精密炭墨** `#111827` — 主标题、算子名称与精确毫秒数值
- **钴蓝索引色** `#1D4ED8` — 模拟索引扫描节点、激活态控件与 DDL 高亮色
- **瓶颈警示红** `#DC2626` — 耗时占比 >40% 的关键瓶颈节点、百万行以上 Seq Scan 与磁盘排序溢出警示
- **优化翡翠绿** `#059669` — 模拟延迟加速倍速徽章与 Index Only Scan 高亮色
- **工程细线灰** `#E2E8F0` — 1px 网格分割线、节点连线与指标表格边框

## 字体排版
- **瑞士风界面框架、检视器标签与诊断说明** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **SQL 语句、EXPLAIN JSON/文本、毫秒/缓冲区/代价指标与 DDL 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落高密度的日间工程工作台，在 1440x900 桌面端完整呈现无需冗余滚动，在 390x844 移动端自适应折叠为堆叠标签页。
- 圆角：利落的 6px 建筑感面板与 4px 严重度徽章。

## 动效语言
- 在右侧优化栏切换 What-If 模拟索引时，节点代价与耗时指标平滑过渡 200ms
- 利落的节点选中高亮状态，在执行树视图、火焰图视图与详情检视器之间实时联动

## 视觉与图像风格
交互式 SVG 执行计划有向无环图（DAG）树，配按数据行流量缩放粗细的贝塞尔连线、横向执行耗时火焰图，以及缓冲区命中/读取微型柱状图。

## 品牌语气
明亮瑞士精密工程风——利落锋锐的细线网格、零视觉冗余、严谨权威的等宽表格式指标，以及开箱即用的开发者人体工学体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/sql-query-plan-index-optimizer-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
