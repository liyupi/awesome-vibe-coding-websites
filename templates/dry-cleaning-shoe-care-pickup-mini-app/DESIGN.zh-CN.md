---
name: "干洗洗鞋上门取送小程序"
name_en: "Dry Cleaning Shoe Care Pickup Mini-App"
rounded: "full"
colors:
  linen_daylight_mist: "#F4F7FA"
  frosted_ceramic_white: "#FFFFFF"
  tailored_slate_ink: "#162330"
  weave_ash_grey: "#5A6A7A"
  steam_cerulean: "#2463EB"
  eucalyptus_fresh_mint: "#159A7E"
  suede_terracotta_pin: "#D96B43"
  vapor_sky_tint: "#EAF1FD"
typography:
  studio_wordmark_screen_headings_item_names_and_primary_ctas: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  care_descriptions_stain_pin_instructions_pickup_preferences_and_tracker_details: { family: "Inter", weights: [400, 500, 600] }
  itemized_prices_bag_counters_pickup_window_clocks_rfid_claim_tags_and_stain_pin_numbers: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 视口内遵循利落的 4px 冷静工作台栅格：16px 左右边距、12px 卡片间距、14px 卡片内边距，所有分类胶囊、数量加减步进器、污渍热区、取件时段块与底部导航项均保证不小于 44px 触控高度。桌面端（>640px）保留 36px 舒展边距，居中排布 410px 同步工坊总览侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。"
radius: "磨砂洗护卡片、SVG 污渍画布卡与追踪主卡 20px，取件时段块与质检项 14px，面料筛选胶囊、污渍图钉徽章与时效芯片 9999px，污渍备注抽屉顶部圆角 24px，桌面建筑感移动视口壳层外圆角 36px。"
---

# 干洗洗鞋上门取送小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **亚麻晨雾** `#F4F7FA` — 移动端磨砂日光主画布与宁静桌面展示工坊底色
- **磨砂瓷白** `#FFFFFF` — 半透明磨砂卡片、洗护目录行、污渍详情面板与吸顶栏（88–96% 不透明度）
- **精裁板岩墨** `#162330` — 主标题、衣物服务名、等宽价格数字与高对比度正文墨色
- **织纹灰褐** `#5A6A7A` — 次级面料工艺说明、污渍备注、取送注解与未激活底栏文字
- **蒸汽天青蓝** `#2463EB` — 主交互按钮、选中取件窗口、活跃阶段进度轴与进度填充色
- **桉叶净绿** `#159A7E` — 环保溶剂认证标签、免运费达标胶囊、质检通过勾选与实时追踪呼吸点
- **麂皮陶土钉** `#D96B43` — SVG 廓形图上的交互污渍定位钉、精细面料警示与麂皮球鞋点缀色
- **蒸汽浅蓝雾** `#EAF1FD` — 轻盈清透浅蓝衬底，用于激活分类胶囊、SVG 衣物蓝图区与选中洗护袋高亮

## 字体排版
- **工坊品牌字标、页面标题、洗护项目名与主按钮** — Plus Jakarta Sans（OFL），字重 500/600/700/800。请自托管字体文件。
- **洗护说明、污渍图钉备注、取送偏好与追踪详情** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **分项价格、洗护袋计数、取件时钟、RFID 认领码与污渍图钉编号** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循利落的 4px 冷静工作台栅格：16px 左右边距、12px 卡片间距、14px 卡片内边距，所有分类胶囊、数量加减步进器、污渍热区、取件时段块与底部导航项均保证不小于 44px 触控高度。桌面端（>640px）保留 36px 舒展边距，居中排布 410px 同步工坊总览侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的清透矢量 SVG 图形与 Lucide 图标，零外部图片请求。包含极简衣架与蒸汽回环组合的 [BRAND] 徽标、精裁大衣/西服/真丝衬衫/羊绒针织/麂皮球鞋/皮面运动鞋矢量蓝图图标、3 幅支持点击落钉的完整交互 SVG 洗护廓形图（羊毛大衣、真丝衬衫、麂皮低帮球鞋，带剪裁缝线与编号陶土图钉），以及确定性 SVG 织物 RFID 认领通行码。

## 形状与圆角
- 圆角规范：磨砂洗护卡片、SVG 污渍画布卡与追踪主卡 20px，取件时段块与质检项 14px，面料筛选胶囊、污渍图钉徽章与时效芯片 9999px，污渍备注抽屉顶部圆角 24px，桌面建筑感移动视口壳层外圆角 36px。（规范档位：`full`）

## 动效语言
- 切换洗护分类（全部 / 大衣西装 / 真丝针织 / 球鞋精洗）时，激活磨砂胶囊以 200ms cubic-bezier(0.22, 1, 0.36, 1) 平滑滑移，避免纵向跳动。
- 在 SVG 衣物或球鞋轮廓图上点击落下新污渍图钉时，触发轻柔的 200ms 陶土色涟漪扩散并顺滑展开污渍备注编辑卡。
- 调节数量步进器时，等宽洗护袋总额触发轻弹动效，免运费门槛进度条在 180ms 内平滑推进。
- 推进 5 阶段洗护交付追踪时，蒸汽天青蓝进度轴顺滑延展，并以 220ms 利落过渡点亮已完成的质检勾选。
- 全部动效、涟漪与进度呼吸点均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
宁静清透的磨砂日光质感、冷静有序的工作台清晰度、温润克制的织物工坊触感，极简且令人安心。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/dry-cleaning-shoe-care-pickup-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
