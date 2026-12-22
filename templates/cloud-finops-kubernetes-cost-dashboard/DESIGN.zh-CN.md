---
name: "Cloud FinOps Kubernetes 成本仪表盘"
name_en: "Cloud FinOps Kubernetes Cost Dashboard"
colors:
  finops_canvas: "#F5F7FB"
  pure_ledger_card: "#FFFFFF"
  deep_finops_indigo: "#1E1B4B"
  savings_emerald: "#059669"
  idle_waste_coral: "#E11D48"
  compute_cobalt: "#2563EB"
  spot_amber: "#D97706"
  ledger_rule: "#E2E8F0"
typography:
  section_titles_headline_kpis: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  recommendation_copy_filters: { family: "Inter", weights: [400, 500, 600] }
  dollar_spend_cpu_cores_gib_ram_efficiency: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用舒展的 FinOps 分析布局：224px 深靛蓝左侧导航栏 + 吸顶集群顶栏 + 4 卡片实时支出/节支 KPI 条 + 7/5 交互式矩形树图与优化模拟器分栏 + 下方 30 天消耗曲线与可执行浪费治理队列；390x844 移动端自适应清爽堆叠。"
radius: "利落 10px 分析卡片、6px 矩形树图区块与 999px 状态/严重级别胶囊。"
---

# Cloud FinOps Kubernetes 成本仪表盘 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **FinOps 浅灰画布** `#F5F7FB` — 清爽浅色分析型 SaaS 背景
- **纯白账本卡片** `#FFFFFF` — KPI 卡片、矩形树图容器、模拟器机架与表格行
- **深邃 FinOps 靛蓝** `#1E1B4B` — 常驻深色左侧导航栏与权威感强调色
- **节支翡翠绿** `#059669` — 预期年化节支、已应用优化勾选标识与优化后消耗曲线
- **闲置浪费珊瑚红** `#E11D48` — 过度分配的 CPU/内存冗余指示器与未挂载磁盘告警
- **算力钴蓝** `#2563EB` — 当前选中矩形树图区块高亮、滑块手柄与主操作按钮
- **竞价琥珀黄** `#D97706` — 竞价实例承诺节支指标与警告标签
- **账本细线灰** `#E2E8F0` — 1px 精密边框与表格分隔线

## 字体排版
- **区块标题与核心 KPI 大字** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **优化建议说明与筛选控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **美元支出、CPU 核数、GiB 内存与能效百分比** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用舒展的 FinOps 分析布局：224px 深靛蓝左侧导航栏 + 吸顶集群顶栏 + 4 卡片实时支出/节支 KPI 条 + 7/5 交互式矩形树图与优化模拟器分栏 + 下方 30 天消耗曲线与可执行浪费治理队列；390x844 移动端自适应清爽堆叠。
- 圆角：利落 10px 分析卡片、6px 矩形树图区块与 999px 状态/严重级别胶囊。

## 动效语言
- 调节规格调优、竞价实例比例或节省承诺滑块，或点击“应用优化”时，数字与 SVG 曲线平滑实时重算
- 命名空间矩形树图内清晰区块聚焦高亮，即时联动筛选工作负载指标

## 视觉与图像风格
100% 锐利数据可视化 SVG：交互式按比例分配的命名空间成本与浪费对比矩形树图、双折线 30 天实际与优化消耗速率 SVG 面积图，以及 CPU/内存申请量与实际利用率对比仪表条。

## 品牌语气
瑞士云财务级清晰度——锐利的等宽数字、高对比度的节支与浪费视觉语义，零多余干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cloud-finops-kubernetes-cost-dashboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
