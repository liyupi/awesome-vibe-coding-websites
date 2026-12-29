---
name: "冰箱食材保鲜倒计时管理小程序"
name_en: "Mobile Fridge Pantry Expiry Mini-App"
rounded: "full"
colors:
  warm_oat_parchment: "#F5F3EC"
  crisp_ceramic_surface: "#FCFBF7"
  sunlit_sage_meadow: "#E7ECE3"
  deep_pine_canopy: "#1E2B22"
  soft_lichen_gray: "#5A6B5E"
  fresh_basil_green: "#2E7D4F"
  ripening_honey_amber: "#D48A1F"
  persimmon_rescue_rust: "#C84E31"
typography:
  brand_wordmark_calm_screen_headings_recipe_titles_and_big_streak_numerals: { family: "Fraunces", weights: [500, 600, 700] }
  zone_tabs_inventory_cards_storage_tips_quick_add_form_controls_and_recipe_steps: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_tags_use_today_2d_left_streak_counters_savings_totals_and_match_percentages: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 视口内遵循宁静的 4px 栅格：16px 左右外边距、12px 卡片纵向韵律、14px 卡片内边距、保鲜进度条周边充裕留白，且每个分区标签、已消耗按钮、添加食材入口、食谱操作与底部导航栏均满足 >=44px 触控热区。桌面端（>640px）保留 40px 平衡边距，居中并排呈现 410px 厨房总览侧栏与 390px 极简移动视口壳层，间距 52px。"
radius: "食材货架卡与拯救食谱面板 18px，植物蔬果图标方块与分区切换胶囊 12px，保鲜倒计时条、紧迫标签与分类预设全胶囊 9999px，快速分类录入底部抽屉顶部圆角 24px，桌面建筑感移动视口展示壳层外圆角 34px。"
---

# 冰箱食材保鲜倒计时管理小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖燕麦羊皮纸** `#F5F3EC` — 移动端应用主画布的温润纸质底色，提供舒缓护眼对比度
- **素瓷白卡片** `#FCFBF7` — 悬浮食材货架卡、拯救食谱卡、连胜组件与快速录入抽屉表面色
- **晴光鼠尾草** `#E7ECE3` — 桌面建筑感展示背景、柔和植物风胶囊底衬与储鲜分区切换底槽
- **深松冠墨** `#1E2B22` — Fraunces 主标题、食材名称、等宽倒计时数字与高对比正文墨色
- **苔藓柔灰** `#5A6B5E` — 次级存放位置提示、份量标注、烹饪时长与未激活标签文字
- **鲜罗勒绿** `#2E7D4F` — 充裕鲜度进度条（5 天以上）、已消耗勾选、连胜生长环与主添加按钮
- **熟蜜琥珀** `#D48A1F` — 尽快食用进度条（剩 2–4 天）、中度提醒胶囊与食谱匹配点缀色
- **柿红抢鲜锈** `#C84E31` — 今日必用紧急进度条（<=1 天）、临期提醒角标与优先消耗食材芯片

## 字体排版
- **品牌字标、舒缓视图标题、食谱名称与大号连胜数字** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **储鲜区标签、食材卡片、存放贴士、快速录入控件与食谱步骤** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **倒计时标签（今日食用、剩 2 天）、连胜天数、节省金额与匹配度百分比** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循宁静的 4px 栅格：16px 左右外边距、12px 卡片纵向韵律、14px 卡片内边距、保鲜进度条周边充裕留白，且每个分区标签、已消耗按钮、添加食材入口、食谱操作与底部导航栏均满足 >=44px 触控热区。桌面端（>640px）保留 40px 平衡边距，居中并排呈现 410px 厨房总览侧栏与 390px 极简移动视口壳层，间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的植物学与厨房 SVG 矢量图形与 Lucide 图标，零外部图片抓取。包含为 [BRAND] 定制的极简嫩芽货架 SVG 徽标、12 款温润暖纸风植物蔬果与食材 SVG 图标（嫩菠菜叶、燕麦奶盒、半切牛油果、割包酸种面包、酸奶碗、蜜脆苹果、野生蓝莓、高汤冰块、毛豆荚、枝蔓小番茄、芝麻酱罐、燕麦谷物碗）、5 幅俯视摆盘拯救食谱 SVG 插画，以及圆形植物 SVG 零浪费连胜生长环。

## 形状与圆角
- 圆角规范：食材货架卡与拯救食谱面板 18px，植物蔬果图标方块与分区切换胶囊 12px，保鲜倒计时条、紧迫标签与分类预设全胶囊 9999px，快速分类录入底部抽屉顶部圆角 24px，桌面建筑感移动视口展示壳层外圆角 34px。（规范档位：`full`）

## 动效语言
- 切换冷藏、冷冻与储物间分区标签时，暖瓷指示胶囊在 200ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑滑移，货架食材平稳过渡。
- 点击临期食材的「已用完」按钮时，触发悦人的 220ms 鲜罗勒绿勾选回弹，卡片柔和收起并短暂轻抬顶栏连胜徽章。
- 打开「快速分类录入」底部抽屉时，暖纸面板在 240ms cubic-bezier(0.16, 1, 0.3, 1) 内向上滑出；拖动保鲜倒计时滑块时，实时预览进度条在柿红抢鲜锈、熟蜜琥珀与鲜罗勒绿间顺滑过渡。
- 执行「照此烹饪并消库」时展示温和确认横幅，并在 180ms 内更新全部已匹配食材芯片状态。
- 全部过渡动效与植物生长圆环动画严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
温暖纸质、亲自然静谧工作台、日光植物学清透感，温和鼓舞且井然有序。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-fridge-pantry-expiry-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
