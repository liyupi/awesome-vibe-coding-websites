---
name: "多云 AI GPU FinOps 支出控制台"
name_en: "Multi-Cloud AI GPU FinOps Spend Console"
colors:
  swiss_alabaster_canvas: "#F7F8FA"
  pure_instrument_white: "#FFFFFF"
  jet_precision_ink: "#111827"
  cobalt_commitment_blue: "#1D4ED8"
  optimizer_emerald: "#059669"
  idle_waste_crimson: "#DC2626"
  hairline_technical_slate: "#E2E8F0"
typography:
  swiss_ui_chrome_workload_labels_executive_notes: { family: "Inter", weights: [400, 500, 600, 700] }
  dollar_spend_gpu_hr_sm_util_mfu_savings_deltas: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的高密度日光仪表盘，在 1440x900 桌面端完整入框；在 390x844 移动端切换为清晰的纵向响应式堆叠。"
radius: "利落的 6px 仪表盘面板与 4px 状态徽章。"
---

# 多云 AI GPU FinOps 支出控制台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士雪花石画布** `#F7F8FA` — 主日光 FinOps 工作区画布
- **纯净仪表白** `#FFFFFF` — KPI 卡片、集群热力图面板与优化建议台账
- **精密墨黑** `#111827` — 标题、等宽美元金额与集群编号
- **钴蓝承诺色** `#1D4ED8` — 预留容量柱条、激活态工作负载筛选与导出主 CTA
- **节流翡翠绿** `#059669` — 模拟月度/年度节省差额与 >75% 健康利用率单元格
- **闲置警示猩红** `#DC2626` — <25% 严重闲置 GPU 集群、僵尸 Jupyter Pod 与未挂载 NVMe 告警
- **技术细线灰** `#E2E8F0` — 1px 网格分割线与表格边框

## 字体排版
- **瑞士风界面框架、工作负载标签与高管摘要说明** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **美元支出 $、$/GPU-hr、SM 利用率 %、MFU 与节省差额** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的高密度日光仪表盘，在 1440x900 桌面端完整入框；在 390x844 移动端切换为清晰的纵向响应式堆叠。
- 圆角：利落的 6px 仪表盘面板与 4px 状态徽章。

## 动效语言
- 调节预留/Spot 滑块或对规格调整建议点击“应用”时，堆叠柱图与 KPI 数值实现 180ms 顺滑过渡
- 在集群热力图 SVG 上悬停时，弹出利落提示框展示精确节点池每小时成本与 SM 利用率

## 视觉与图像风格
交互式 SVG 12 周 GPU 支出与闲置浪费堆叠面积图、多集群逐小时利用率热力图矩阵 SVG，以及预留覆盖率环形/条形图。

## 品牌语气
日光瑞士财务精密感——利落的等宽表格数字、无视觉噪点的高信息密度，以及即刻建立的高管级可信度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/multi-cloud-ai-gpu-finops-spend-console · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
