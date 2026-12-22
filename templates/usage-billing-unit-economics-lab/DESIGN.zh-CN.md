---
name: "用量计费单位经济实验室"
name_en: "Usage Billing Unit Economics Lab"
colors:
  institutional_paper: "#F7F8FA"
  card_white: "#FFFFFF"
  boardroom_ink: "#0F172A"
  rate_indigo: "#3730A3"
  margin_emerald: "#047857"
  cliff_crimson: "#DC2626"
typography:
  executive_report_headings_brand_mark: { family: "IBM Plex Serif", weights: [500, 600] }
  rate_card_controls_tabs_cohort_explanations: { family: "Inter", weights: [400, 500, 600] }
  all_arr_margin_cogs_decile_quantiles_tier_prices_json_schema: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全幅 1440x900 CFO 工作台：顶部 52px 指令栏、左侧 310px 混合费率卡与 COGS 架构栏、自适应中央高管舞台（5 项 KPI + 1,000 客户毛利散点图 + NRR 瀑布图，或切换至敏感性/分位表、实时买家报价估算器、JSON Schema）。390x844 移动端采用整洁纵向堆叠布局，零横向溢出。"
radius: "瑞士金融级克制规范：输入框与数据单元格 4px、图表卡片 8px、状态与模式胶囊 999px。"
---

# 用量计费单位经济实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机构档案纸** `#F7F8FA` — 主工作区背景
- **卡片纯白** `#FFFFFF` — KPI 卡片组、图表、报价估算器与敏感性矩阵表
- **董事墨黑** `#0F172A` — 主标题、标签与等宽数值指标
- **费率靛蓝** `#3730A3` — 当前阶梯曲线、主操作按钮与选中聚焦强调色
- **毛利翡翠** `#047857` — >70% 健康毛利群组与 NRR 扩张指标
- **悬崖绯红** `#DC2626` — 重尾亏损客户与毛利悬崖预警

## 字体排版
- **高管报告标题与品牌标识** — IBM Plex Serif（OFL），字重 500/600。请自托管字体文件。
- **费率卡控件、标签页与群组说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **所有 ARR、毛利率 %、COGS、分位数、阶梯单价与 JSON Schema** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全幅 1440x900 CFO 工作台：顶部 52px 指令栏、左侧 310px 混合费率卡与 COGS 架构栏、自适应中央高管舞台（5 项 KPI + 1,000 客户毛利散点图 + NRR 瀑布图，或切换至敏感性/分位表、实时买家报价估算器、JSON Schema）。390x844 移动端采用整洁纵向堆叠布局，零横向溢出。
- 圆角：瑞士金融级克制规范：输入框与数据单元格 4px、图表卡片 8px、状态与模式胶囊 999px。

## 动效语言
- 调节超额阶梯或 COGS 时，散点图圆点以 60fps 实时纵向位移并呈现绯红 → 翡翠绿平滑变色。
- 在一口价无限量与混合阶梯定价间切换时，瀑布图柱体高度平滑过渡。
- 买家报价估算器中的分档明细账单即时重算更新。

## 视觉与图像风格
100% 精密 SVG 量化图表、1,000 点重尾毛利散点图、瀑布图与色阶敏感性矩阵。

## 品牌语气
瑞士董事会议室般的量化严谨：明净日光清晰度、易扫读等宽数字、犀利的红绿诊断纪律。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/usage-billing-unit-economics-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
