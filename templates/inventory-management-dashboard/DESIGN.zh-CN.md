---
name: "库存管理仪表盘"
name_en: "Inventory Management Dashboard"
colors:
  ops_canvas: "#F6F7F9"
  card_pure: "#FFFFFF"
  carbon_ink: "#111827"
  slate_label: "#6B7280"
  industrial_teal: "#0F766E"
  amber_reorder: "#D97706"
  crimson_stockout: "#DC2626"
typography:
  navigation_headings_forms_status_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  sku_codes_bin_locations_po_ids_tabular_stock_counts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的运营级信息密度，桌面端配备 236px 左侧导轨（移动端转为侧滑抽屉），清爽 1px 边框分隔线（#E5E7EB），全站使用 `tabular-nums` 等宽数字，表格单元格留白舒展易读。"
radius: "输入框与按钮 6px，卡片与弹窗 10px，库存状态采用胶囊徽章。"
---

# 库存管理仪表盘 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **运营画布灰** `#F6F7F9` — 主浅色运营工作区画布
- **卡片纯白** `#FFFFFF` — 悬浮 KPI 卡片、SKU 表格与操作弹窗
- **炭黑墨色** `#111827` — 主标题、SKU 商品名与等宽数字指标
- **岩灰标签** `#6B7280` — 次级标签、批次编号与供应商名称
- **工业青绿** `#0F766E` — 主操作按钮、当前激活仓网状态与健康库容进度条
- **补货琥珀** `#D97706` — 低库存阈值预警与在途采购单状态
- **缺货绯红** `#DC2626` — 缺货高危告警

## 字体排版
- **导航、标题、表单与状态标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **SKU 编码、货位库区、PO 编号与等宽库存数量** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的运营级信息密度，桌面端配备 236px 左侧导轨（移动端转为侧滑抽屉），清爽 1px 边框分隔线（#E5E7EB），全站使用 `tabular-nums` 等宽数字，表格单元格留白舒展易读。
- 圆角：输入框与按钮 6px，卡片与弹窗 10px，库存状态采用胶囊徽章。

## 动效语言
- 极速利落的筛选与仓网切换状态过渡
- 执行库存调整、跨仓调拨或采购单收货入库时，触发轻盈确认提示与表格行高亮反馈

## 视觉与图像风格
纯代码绘制的运营数据视觉：SVG 仓库库容横向进度仪表、14 天入库 vs 出库周转速率折线/柱图、SKU 详情抽屉内的利落矢量条码片段。零外部照片。

## 品牌语气
清晰、实用、利落、可靠——等宽表格化 SKU 编码、一目了然的状态指示，零冗余装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/inventory-management-dashboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
