---
name: "智能每日维生素与服药打卡应用"
name_en: "Smart Vitamin & Pill Tracker App"
rounded: "full"
colors:
  warm_linen_paper: "#F6F2EA"
  ceramic_ivory: "#FFFDF9"
  stone_sand: "#ECE5D8"
  espresso_ink: "#1F1D1A"
  warm_umber: "#6B6359"
  botanical_sage: "#2D6A4F"
  mist_mint: "#E4F1EA"
  apothecary_terracotta: "#C85A32"
  saffron_amber: "#D9822B"
  dusk_indigo: "#4A5D7E"
typography:
  editorial_section_headings_greeting_title_clinician_report_header_and_brand_wordmark: { family: "Fraunces", weights: [500, 600, 700] }
  supplement_names_routine_instructions_navigation_tabs_guidance_copy_and_form_inputs: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dosage_quantities_mg_iu_mcg_remaining_pill_counts_refill_day_countdowns_and_30_day_adherence_percentages: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px 基准韵律；移动端 16px 水平内边距，并在固定 64px 底部标签栏上方留出 84px 滚空；平板端（768px–1023px）采用 80px 左侧导航轨；桌面端（>=1024px）采用 244px 暖纸左侧导航栏，右侧工作区内边距 28px–36px、栅格间距 20px，内部均衡适配 max-w-[1280px]。"
radius: "柔和陶瓷触感几何：时段卡片与首屏面板 20px、单条服药行与药瓶卡片 14px、按钮与提示横幅 12px、分段时段胶囊与圆形勾选钮 9999px、移动端上滑抽屉顶部圆角 24px。"
---

# 智能每日维生素与服药打卡应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖麻纸底** `#F6F2EA` — 全视口主背景色，呈现温润柔和的纸张氛围
- **釉白瓷卡** `#FFFDF9` — 抬升日程卡片、药柜瓶卡、热力图容器与抽屉面板表面色，搭配清晰 1px #E4DAC9 描边
- **温润石沙** `#ECE5D8` — 凹陷分段滑轨、药片图标托槽与柔和次级标签底色
- **浓缩墨褐** `#1F1D1A` — 主标题、补剂名称与高对比正文文字色
- **暖灰棕褐** `#6B6359` — 次级标签、剂量读数、随餐提示与坐标标注文字色
- **草本鼠尾草** `#2D6A4F` — 品牌主强调色，用于已服勾选按钮、每日进度环、100% 完成热力格与主行动按钮
- **雾感薄荷** `#E4F1EA` — 已完成服药行的轻柔底色、充足库存标签与温和确认胶囊色
- **药房赤陶** `#C85A32` — 标志性暖调辅助强调色，用于低余量补货倒计时徽章（<=7 天）、漏服提示强调与软胶囊高光
- **藏红花琥珀** `#D9822B` — 午间日光时段强调色、金黄油剂软胶囊细节与部分达标热力层级色
- **暮色靛蓝** `#4A5D7E` — 晚间与睡前舒缓时段强调色、新月徽章及助眠矿物质胶囊强调色

## 字体排版
- **编辑感区块标题、问候大标题、临床摘要页眉与品牌字标** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **补剂名称、服用说明、导航标签、漏服指引文案与表单输入** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **剂量数值（mg/IU/mcg）、剩余颗数、补货倒计时天数与 30 天依从率** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：4px 基准韵律；移动端 16px 水平内边距，并在固定 64px 底部标签栏上方留出 84px 滚空；平板端（768px–1023px）采用 80px 左侧导航轨；桌面端（>=1024px）采用 244px 暖纸左侧导航栏，右侧工作区内边距 28px–36px、栅格间距 20px，内部均衡适配 max-w-[1280px]。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码内联绘制的暖纸草本药房风格 SVG 矢量插画——无外部照片、无图床热链、无 Emoji 替代。包含定制药剂形态徽章（双色胶囊、金黄软胶囊、刻痕圆片、琥珀滴管、含片）、药瓶余量填充仪表、4 枚日夜天象徽标、草本胶囊品牌徽标，以及 [MEMBER_NAME] 的温润矢量插画头像。

## 形状与圆角
- 圆角规范：柔和陶瓷触感几何：时段卡片与首屏面板 20px、单条服药行与药瓶卡片 14px、按钮与提示横幅 12px、分段时段胶囊与圆形勾选钮 9999px、移动端上滑抽屉顶部圆角 24px。（规范档位：`full`）

## 动效语言
- 药瓶勾选物理触感：弹性压缩回弹（scale 0.88 -> 1.08 -> 1.0，280ms cubic-bezier(0.34, 1.56, 0.64, 1)），配合 SVG 对勾描边绘制与雾感薄荷（#E4F1EA）柔和晕染。
- 今日首屏 SVG 环形进度条在勾选或取消单颗补剂与整段时段时平滑扫动更新。
- 药柜视图执行补货（+30/+60/+90）或增减颗数时，SVG 药瓶填充液面顺滑过渡。
- 底部导航标签、时段胶囊与热力图日格具备按压阻尼（active:scale-[0.98]），新增补剂与漏服指引抽屉平滑上滑入场。
- 所有弹簧回弹与进度扫动严格尊重 prefers-reduced-motion: reduce，退化为干净即时的透明度与颜色状态。

## 品牌语气
温润草本药房般的宁静克制、安心、富有触感且表达清晰——简明实用的日常指引、诚实的非医疗诊断声明、利落的等宽数字计数、零视觉压迫感、零真实药企品牌名，且全站不出现公历年份或具体日历日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/smart-medication-vitamin-tracker-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
