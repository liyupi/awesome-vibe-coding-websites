---
name: "陶艺拉坯与手作工坊预约小程序"
name_en: "Art Workshop Pottery Class Mini-App"
rounded: "full"
colors:
  raw_stoneware_washi: "#F4EFE7"
  unbleached_linen_card: "#FAF7F1"
  clay_dust_atelier_wash: "#E8E0D3"
  kiln_iron_charcoal: "#231F1B"
  ash_glaze_stone: "#6F655B"
  terracotta_bisque_clay: "#A94E32"
  celadon_glaze_sage: "#5A7665"
  shino_ochre_glaze: "#B88642"
typography:
  atelier_wordmark_editorial_screen_titles_workshop_names_and_glaze_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  class_descriptions_slot_buttons_solo_duo_bundle_controls_and_pickup_steps: { family: "DM Sans", weights: [400, 500, 600, 700] }
  firing_temperatures_1220_c_kiln_batch_ids_k_108_bench_seats_left_and_bundle_savings: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 视口内遵循从容的 4px 编辑工艺栅格：16px 左右边距、14px 卡片纵向韵律、14px 卡片内边距、1px 陶土细描边（#231F1B 10% 不透明度），且每个门类胶囊、周末场次按钮、釉色试片、单/双人切换卡与底部导航栏均满足 >=44px 触控热区。桌面端（>640px）保留 40px 充裕视口留白，居中并排呈现 410px 工作室总览侧栏与 390px 极简移动视口壳层，间距 52px。"
radius: "课程卡、釉色试片展示台与出窑待取卡 18px，手作插画框与时段按钮 12px，陶瓷釉色试片圆点、门类胶囊与出窑待取徽章全胶囊 9999px，桌面建筑感移动视口展示壳层外圆角 34px。"
---

# 陶艺拉坯与手作工坊预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **粗陶和纸白** `#F4EFE7` — 移动视口内的温暖侘寂暖纸主底色
- **原浆亚麻卡片** `#FAF7F1` — 悬浮课程卡片、釉色试片展示台、预约回执与出窑状态卡表面色
- **陶土尘雾洗** `#E8E0D3` — 桌面建筑感展示背景、内嵌 SVG 手作插画框与柔和触感胶囊底槽
- **窑铁炭墨** `#231F1B` — Cormorant Garamond 主标题、激活导航、窑温参数与高对比正文墨色
- **灰釉石岩** `#6F655B` — 次级导师说明、烧成锥号参数、余席标注与未激活标签文字
- **素烧陶土红** `#A94E32` — 预约工位主按钮、窑火烧制状态点、双人立省徽章与釉色点缀
- **青瓷松雾绿** `#5A7665` — 出窑待取确认徽章、已确认席位通行证与青瓷釉面主强调色
- **志野赭金** `#B88642` — 大豆蜡烛暖感标签、毛线簇绒点缀、口沿釉色高亮与少量余席胶囊

## 字体排版
- **工坊字标、编辑风视图标题、课程名称与釉色题名** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **课程简介、场次按钮、单/双人套票控件与取件指引** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **烧成温度（1220°C）、窑烧批次号（#K-108）、剩余机位与套票立省金额** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循从容的 4px 编辑工艺栅格：16px 左右边距、14px 卡片纵向韵律、14px 卡片内边距、1px 陶土细描边（#231F1B 10% 不透明度），且每个门类胶囊、周末场次按钮、釉色试片、单/双人切换卡与底部导航栏均满足 >=44px 触控热区。桌面端（>640px）保留 40px 充裕视口留白，居中并排呈现 410px 工作室总览侧栏与 390px 极简移动视口壳层，间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的侘寂风触感 SVG 矢量插画与 Lucide 图标，零外部图片抓取。包含为 [BRAND] 定制的极简拉坯盘与窑拱 SVG 徽标、3 幅手工门类专属 SVG 插画（同心旋纹陶艺拉坯盘、波浪羊毛簇绒木框、缀干雪松枝的粗陶大豆蜡烛杯）、支持 4 种器型 × 5 款真实感陶瓷釉色与浸釉口沿的交互式多层 SVG 炻器试釉工作室、4 阶段可视化窑烧时间轴图示，以及确定性 SVG 货架取件二维码通行证。

## 形状与圆角
- 圆角规范：课程卡、釉色试片展示台与出窑待取卡 18px，手作插画框与时段按钮 12px，陶瓷釉色试片圆点、门类胶囊与出窑待取徽章全胶囊 9999px，桌面建筑感移动视口展示壳层外圆角 34px。（规范档位：`full`）

## 动效语言
- 选择陶瓷釉色试片时，炻陶器皿 SVG 的釉层渐变、铁斑纹理与窑变光泽在 260ms cubic-bezier(0.22, 1, 0.36, 1) 内柔滑交叉淡变。
- 切换器型剪影（茶碗 / 枝插花瓶 / 手冲马克杯 / 执壶）时，器皿轮廓平滑过渡且无布局抖动。
- 切换单人席位与双人套票时，青瓷立省徽章在 180ms 内轻快弹显，回执总额即时刷新。
- 推进窑烧进度或确认取件时段时，4 阶段窑烧进度条在 240ms 内平滑充盈为青瓷松雾绿。
- 全部过渡动画与窑火微光脉动严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
侘寂静谧、温暖触感纸质、编辑风工艺画册格调，舒缓从容且充满手作温度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/art-workshop-pottery-class-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
