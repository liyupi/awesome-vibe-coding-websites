---
name: "AI Token 缓存 FinOps 工作台"
name_en: "AI Token Cache FinOps Studio"
colors:
  institutional_alabaster: "#F8FAFC"
  pure_ledger_white: "#FFFFFF"
  slate_ink: "#0F172A"
  cache_savings_emerald: "#059669"
  output_cost_cobalt: "#2563EB"
  burn_alert_amber: "#D97706"
typography:
  crisp_swiss_headings_workload_preset_pills_finops_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  1m_tokens_monthly_run_rate_gross_margin_tps_breakeven_req_day: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落 12 栏瑞士 FinOps 工作台，在 1440x900 桌面端完整容纳 KPI 摘要条 + 负载控制栏 + 成本矩阵与盈亏平衡曲线；在 390x844 移动端收敛为清晰纵向标签视图。"
radius: "精密 6px 卡片与 4px 毛利徽章。"
---

# AI Token 缓存 FinOps 工作台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机构雪白画布** `#F8FAFC` — 主日间瑞士工作区背景
- **纯净账本纯白** `#FFFFFF` — 模型对比表、图表与负载滑块卡片
- **板岩深墨** `#0F172A` — 各级标题、等宽 $/1M 数值与锐利瑞士风边框
- **缓存节流翡翠绿** `#059669` — 月度提示词缓存节省高亮与健康 >70% 毛利徽章
- **输出成本钴蓝** `#2563EB` — 输出 Token 成本柱条、当前选中模型档位与主按钮
- **消耗预警琥珀** `#D97706` — 未缓存输入成本分段与低毛利（<55%）警示标记

## 字体排版
- **利落瑞士风标题、负载预设胶囊与 FinOps 标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **$/1M tokens、月度支出 run-rate $、毛利率 %、TPS、盈亏平衡日请求量** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落 12 栏瑞士 FinOps 工作台，在 1440x900 桌面端完整容纳 KPI 摘要条 + 负载控制栏 + 成本矩阵与盈亏平衡曲线；在 390x844 移动端收敛为清晰纵向标签视图。
- 圆角：精密 6px 卡片与 4px 毛利徽章。

## 动效语言
- 当提示词缓存命中率从 `0%` 滑动至 `95%` 时，响应式 SVG 成本柱条平滑收缩且盈亏平衡交点同步移动
- 调整 SaaS 席位单价或输出长度时，毛利率红绿灯即时切换（`翡翠绿 >=70%` / `琥珀 50–69%` / `深红 <50%`）

## 视觉与图像风格
纯瑞士等宽 FinOps 分析图表——输入/缓存/输出月度成本堆叠 SVG，以及无服务器 API 对比专属 GPU 盈亏平衡交点 SVG。

## 品牌语气
日间瑞士机构级 FinOps——利落等宽对齐数字、清晰翡翠绿缓存节省标注、精准毛利预警，杜绝浮夸暗黑 AI 噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-token-cache-finops-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
