---
name: "精品咖啡点单小程序"
name_en: "Specialty Coffee Order Mini-App"
rounded: "full"
colors:
  vellum_paper: "#F5EFE6"
  porcelain_ticket: "#FCF9F4"
  stone_linen: "#EAE0D2"
  kraft_hairline: "#D9CCB9"
  espresso_ink: "#1F1713"
  roasted_umber: "#614F43"
  kiln_terracotta: "#C24B27"
  botanical_sage: "#2E5E4E"
  crema_gold: "#C98A2C"
typography:
  display_headings_drink_titles_hero_headline_and_order_ticket_numbers: { family: "Fraunces", weights: [400, 500, 600, 700] }
  body_ui_labels_filter_pills_customizer_controls_and_store_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  prices_brew_ratios_temperatures_caffeine_mg_queue_codes_and_star_counters_tabular_nums: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "舒展克制的 4px/8px 空间网格：移动端页面边距 16px，卡片内边距 16px–20px，桌面工作区留白 28px–36px，所有触控热区不小于 44px×44px，点单小票水平分隔带半圆缺口撕口线。"
radius: "柔和活版纸卡片圆角：首屏主推卡与会员卡 20px，菜单卡片与定制抽屉 16px，按钮与分段轨道 12px，产区标签、等待时长胶囊与激活导航胶囊 9999px。"
---

# 精品咖啡点单小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **羊皮暖纸** `#F5EFE6` — 主体无涂布暖纸应用背景，叠加 2.5% 不透明度的内联 SVG 纸张纤维颗粒纹理
- **釉白小票** `#FCF9F4` — 抬升的触感菜单卡片、点单小票侧栏、底部抽屉及会员凭证表面
- **石灰麻布** `#EAE0D2` — 内凹分段控制器底槽、筛选胶囊填充、未激活进度条轨道与地图街区底色
- **牛皮细线** `#D9CCB9` — 锐利 1px 结构边框、虚线撕纸分割线与卡片描边
- **浓缩墨褐** `#1F1713` — 主展示标题、激活导航项、深色触感主按钮与正文墨色（满足 WCAG AAA 高对比度）
- **烘焙焦褐** `#614F43` — 次级说明文字、风味描述与弱化元信息（在羊皮暖纸与釉白小票上满足 WCAG AA 对比度）
- **窑烧赤陶** `#C24B27` — 标志性强强调色 #1：首屏当季徽章、进行中冲煮阶段指示、定制与结算按钮、激活态风味雷达多边形填充
- **植萃鼠尾草** `#2E5E4E` — 标志性强强调色 #2：首屏产地徽章、单一产地处理法标签、「吧台待取」状态胶囊、营业中门店地图标点
- **油脂暖金** `#C98A2C` — 星享积分进度条高光、典藏等级徽章与风味雷达关键节点标记

## 字体排版
- **展示标题、饮品名称、首屏主标题与取餐票号** — Fraunces（OFL），字重 400/500/600/700。请自托管字体文件。
- **正文界面标签、筛选胶囊、定制器控件与门店简介** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **价格、粉水比、水温、咖啡因毫克数、取餐号与星享计数（等宽数字）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：舒展克制的 4px/8px 空间网格：移动端页面边距 16px，卡片内边距 16px–20px，桌面工作区留白 28px–36px，所有触控热区不小于 44px×44px，点单小票水平分隔带半圆缺口撕口线。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：四张风格统一、自然晨光暖纸影调的 VibeFather 原创精品咖啡摄影图（本地存放于 public/images/），搭配锐利 Lucide 图标与手绘矢量图形（五轴风味雷达、撕口小票、纯 SVG 取餐二维码与交互式 SVG 街区地图）。图片零文字、零 Logo、零水印。

## 形状与圆角
- 圆角规范：柔和活版纸卡片圆角：首屏主推卡与会员卡 20px，菜单卡片与定制抽屉 16px，按钮与分段轨道 12px，产区标签、等待时长胶囊与激活导航胶囊 9999px。（规范档位：`full`）

## 动效语言
- 饮品卡片、筛选胶囊与结算按钮具备物理弹簧按压阻尼（按下时 scale(0.975)，180ms cubic-bezier(0.22, 1, 0.36, 1) 清脆回弹）。
- 切换豆种、烘焙度、浓缩份数、冰量、奶底或甜度时，五轴 SVG 风味雷达多边形以 260ms ease-out 平滑插值形变。
- 饮品定制器与移动端购物袋在移动端（< 768px）以弹簧底部抽屉滑出，在平板/桌面端（>= 768px）以右侧滑出面板平滑展开。
- 连接四阶段冲煮队列（称豆研磨、焖蒸、注水、待取）的进度线带柔和注水波纹脉冲环与平滑进度推进动画。
- 所有动效严格遵循 @media (prefers-reduced-motion: reduce)，关闭位移与脉冲同时保留即时状态反馈。

## 品牌语气
温暖、有触感、从容且专业——宛如在阳光洒落的雪松木咖啡吧台上递出的一张无涂布活版印刷风味卡片。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/specialty-coffee-order-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
