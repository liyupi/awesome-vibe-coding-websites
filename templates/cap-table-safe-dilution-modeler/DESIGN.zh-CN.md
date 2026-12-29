---
name: "创业股权表与 SAFE 稀释模拟工作台"
name_en: "Cap Table SAFE Dilution Modeler"
rounded: "none"
colors:
  archival_daylight_paper: "#F4F5F2"
  ledger_pure_white: "#FFFFFF"
  swiss_slate_ink: "#101720"
  steel_metadata_ink: "#4B5563"
  swiss_cobalt: "#1D4ED8"
  treasury_emerald: "#047857"
  signal_vermilion: "#D94826"
  ledger_violet: "#6D28D9"
  hairline_rule: "#D7DBD4"
typography:
  swiss_geometric_display_headings_kpi_values_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  navigation_labels_form_controls_tooltips_analytical_body_text: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  tabular_currency_figures_share_counts_valuation_caps_percentages_markdown_preview: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "全宽 max-w-[1440px] 瑞士模块化网格，桌面端采用 20px–24px 栏间距与 1px 细线分区；390x844 移动端折叠为单列布局，配 16px 水平内边距与可横向滚动数据账本。"
radius: "建筑感瑞士利落轮廓：面板圆角 4px、数据条段圆角 2px、主操作按钮圆角 6px，搭配锐利 1px #D7DBD4 边框与零厚重投影。"
---

# 创业股权表与 SAFE 稀释模拟工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案日光纸** `#F4F5F2` — 主画布哑光瑞士浅纸底色
- **账本纯白** `#FFFFFF` — 股权账本表页、参数控制抽屉与 SVG 图表卡片底色
- **瑞士墨岩** `#101720` — 主标题、核心等宽数字与高对比度瑞士风格标签
- **钢灰辅助墨** `#4B5563` — 列标题、SVG 坐标轴刻度、公式注释与次级说明文字
- **瑞士钴蓝** `#1D4ED8` — 创始人普通股色带、当前激活视图标签、滑块填充轨道与主导出按钮
- **财政祖母绿** `#047857` — SAFE 转换与 A 轮优先股色带、正向保股收益徽章与 MOIC 回报高亮
- **信号朱红** `#D94826` — 期权池扩容稀释差值、清算优先权水位线标记与高稀释预警提示
- **账本深紫** `#6D28D9` — 堆叠 SVG 股权瀑布与退出收益图中的 B 轮优先股类别色带
- **细线分隔灰** `#D7DBD4` — 贯穿瑞士模块化网格与表格单元格的锐利 1px 结构细线

## 字体排版
- **瑞士几何展示标题、核心 KPI 数值与品牌字标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **导航标签、表单控件、悬停提示与分析正文** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽金额、股数、估值上限、百分比与 Markdown 预览** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全宽 max-w-[1440px] 瑞士模块化网格，桌面端采用 20px–24px 栏间距与 1px 细线分区；390x844 移动端折叠为单列布局，配 16px 水平内边距与可横向滚动数据账本。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的交互式 SVG 金融图形：4 阶段堆叠股权结构瀑布图、带交互估值准星的连续退出收益曲线图、瑞士几何网格品牌徽标及股东类别色标。

## 形状与圆角
- 圆角规范：建筑感瑞士利落轮廓：面板圆角 4px、数据条段圆角 2px、主操作按钮圆角 6px，搭配锐利 1px #D7DBD4 边框与零厚重投影。（规范档位：`none`）

## 动效语言
- 当滑块或 SAFE 参数更新时，SVG 柱体高度、堆叠分段位置与退出曲线以 180ms ease-out 平滑过渡
- 激活标签下划线以 120ms 利落滑移，股权表重算时受影响行触发柔和底色高亮脉冲
- 严格遵循 prefers-reduced-motion，在减少动态效果模式下禁用柱体与抽屉过渡以实现瞬时数值反馈

## 品牌语气
瑞士日光金融精密感——档案纸浅底、1px 建筑级细描边、严格等宽数字，搭配钴蓝、财政绿与信号朱红数据语义，呈现冷静清晰的编辑级专业质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cap-table-safe-dilution-modeler · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
