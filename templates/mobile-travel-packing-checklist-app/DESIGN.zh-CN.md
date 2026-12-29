---
name: "移动端智能旅行行李清单与称重规划应用"
name_en: "Mobile Travel Packing Checklist App"
rounded: "full"
colors:
  morning_alabaster_mist: "#F3F6FA"
  frosted_daylight_glass: "#FFFFFF"
  soft_cloud_hairline: "#DEE6F0"
  deep_slate_ink: "#111827"
  calm_horizon_gray: "#5A677A"
  nordic_sky_blue: "#2563EB"
  eucalyptus_packed_green: "#10B981"
  indigo_tech_slate: "#6366F1"
  carry_on_caution_amber: "#D97706"
  overweight_coral: "#E11D48"
typography:
  app_wordmark_trip_title_category_headers_and_primary_action_buttons: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  packing_item_labels_preset_descriptions_quick_add_form_fields_and_cabin_checklist_tips: { family: "Inter", weights: [400, 500, 600] }
  carry_on_weight_telemetry_6_42_10_0_kg_item_gram_weights_240_g_packed_ratios_9_16_and_climate_temps: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 视口内遵循疏朗宁静的 4px 模块栅格：16px 左右边距、12px 卡片间距、14px 磨砂卡内边距，且每条清单项、件数步进器、气候/天数胶囊、分类筛选与底部导航栏均保证不小于 44px 触控热区。桌面端（>640px）保留 40px 均衡外边距，居中排布 410px 同步打包总览侧栏与 390px 极简磨砂建筑感移动视口壳层，两者间距 52px。"
radius: "磨砂分类卡与称重仪表面板 20px，预设瓷片、快捷输入框与分装袋格区 14px，气候/天数胶囊与勾选徽章全胶囊圆角 9999px，桌面建筑感移动视口壳层外圆角 36px。"
---

# 移动端智能旅行行李清单与称重规划应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晨雾雪花石白** `#F3F6FA` — 移动端画布与桌面展示舞台的宁静日光磨砂主底色
- **日光磨砂玻璃** `#FFFFFF` — 半透明纯白分类卡片、实时登机称重卡、预设瓷片与快捷添加面板底色
- **柔云细线灰** `#DEE6F0` — 精致 1px 模块卡片边框、称重条轨道与细腻分类分隔线
- **深板岩墨色** `#111827` — 主标题、物品名称、重量数字与高对比易读正文
- **宁静地平灰** `#5A677A` — 次级克重标签、气候标签、副标题与未激活标签图标
- **北欧晴空蓝** `#2563EB` — 激活态预设胶囊、衣物重量分段、激活导航高亮与快捷添加主按钮
- **桉叶已打包绿** `#10B981` — 已勾选物品填充态、洗漱分段与限重内登机就绪徽章
- **靛蓝数码灰** `#6366F1` — 数码分类徽章与登机箱称重条数码分段强调色
- **临近限重琥珀** `#D97706` — 接近限重上限（>85%）警示胶囊与证件分类标识色
- **超重警示珊瑚** `#E11D48` — 超出限重（>100%）警示进度条与精简减重建议高亮

## 字体排版
- **应用字标、行程标题、分类区标题与主操作按钮** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **打包物品名称、预设说明、快捷表单字段与登机贴士** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **随身箱重量遥测（6.42 / 10.0 kg）、物品克重（240 g）、已打包比例（9/16）与气温数值** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循疏朗宁静的 4px 模块栅格：16px 左右边距、12px 卡片间距、14px 磨砂卡内边距，且每条清单项、件数步进器、气候/天数胶囊、分类筛选与底部导航栏均保证不小于 44px 触控热区。桌面端（>640px）保留 40px 均衡外边距，居中排布 410px 同步打包总览侧栏与 390px 极简磨砂建筑感移动视口壳层，两者间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的宁静磨砂日光 SVG 图形与 Lucide 图标，零外部图片加载。包含为 [BRAND] 定制的折角行李牌几何徽标、按比例交互式俯视 SVG 登机箱分装袋平面图（分列衣物、数码、证件、洗漱舱重）、细线极简气候图标（晴、多云、雪花、雨滴）及环形 SVG 打包进度环。

## 形状与圆角
- 圆角规范：磨砂分类卡与称重仪表面板 20px，预设瓷片、快捷输入框与分装袋格区 14px，气候/天数胶囊与勾选徽章全胶囊圆角 9999px，桌面建筑感移动视口壳层外圆角 36px。（规范档位：`full`）

## 动效语言
- 轻点任意打包物品行时，在 180ms 内触发清脆桉叶绿勾选填充、细微水平落位并实时重算已打包件数与总重进度。
- 调整件数或增删物品时，实时登机箱公斤称重条内各分类色段在 240ms 内平滑插值伸缩。
- 切换行程气候或天数预设时，在 200ms 内高亮刷新衣物配额建议并弹出温和确认胶囊。
- 轻点 SVG 登机箱分装袋平面图内各舱位时，在 180ms 内高亮联动对应分类行与重量占比。
- 全部弹簧勾选与进度条过渡动效严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
宁静模块化日光工作台、通透磨砂玻璃层次、平和北欧编辑式清晰度、利落等宽克重精度与零视觉干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-travel-packing-checklist-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
