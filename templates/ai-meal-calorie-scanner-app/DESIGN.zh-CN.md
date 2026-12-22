---
name: "AI 膳食卡路里扫描 App"
name_en: "AI Meal Calorie Scanner App"
colors:
  daylight_leaf_canvas: "#F8FAF7"
  pure_porcelain_card: "#FFFFFF"
  deep_forest_ink: "#14261C"
  avocado_green: "#22C55E"
  citrus_orange: "#F97316"
  sky_hydration: "#0EA5E9"
  sage_hairline: "#E3EBE2"
typography:
  brand_mark_calorie_remaining_display_and_section_titles: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  meal_descriptions_ingredient_breakdowns_and_diary_labels: { family: "Inter", weights: [400, 500, 600] }
  calories_620_kcal_macro_grams_42g_p_portion_multipliers_1_25_and_dates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "真正全屏响应式 PWA（严禁假手机外框！）。1440x900 桌面端：224px 左侧导航轨（品牌、4 个视图、快速扫描 CTA、示意健康提示、[USER_NAME] 个人卡片）+ 均衡双栏今日与实时扫描工作区（左侧：热量与营养素 SVG 圆环 + 带真实俯拍美食图的今日已记餐食 + 饮水追踪；右侧：交互式「拍餐识别」预览工作室，默认即呈现「[FEATURED_SCAN]」与发光食材标注标签，使桌面首屏一眼即辨为 AI 膳食扫描器！）。390x844 移动端：利落紧凑的不透明 56px 顶栏、纵向堆叠圆环 + 扫描主按钮 + 餐食列表 + 贴底对齐同一基线的原生 64px 4 标签底栏（今日、扫描、食记、趋势）。"
radius: "清新触感消费级圆角：营养汇总与扫描取景卡 20px、餐食照片卡 14px、营养素胶囊/扫描图钉/水滴按钮 999px。"
---

# AI 膳食卡路里扫描 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光嫩叶底** `#F8FAF7` — 主清透有机日光背景
- **纯白瓷面卡** `#FFFFFF` — 营养环仪表盘、扫描取景卡、食记行项与趋势图表
- **深林墨绿** `#14261C` — 主标题、卡路里数值与当前激活导航
- **牛油果绿** `#22C55E` — 热量达成环、拍餐识别主按钮、蛋白质/健康标签与饮水进度条
- **柑橘橙** `#F97316` — 碳水营养环、食材标注图钉与连续打卡火焰徽章
- **晴空补水蓝** `#0EA5E9` — 饮水记录水杯图标与脂肪/补水点缀
- **鼠尾草细线** `#E3EBE2` — 利落 1px 结构分隔线

## 字体排版
- **品牌标志、剩余热量大字显示与区块标题** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **餐食描述、食材成分拆解与食记标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **热量数值（620 kcal）、营养素克数（42g 蛋白）、份量倍率（1.25×）与日期** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：真正全屏响应式 PWA（严禁假手机外框！）。1440x900 桌面端：224px 左侧导航轨（品牌、4 个视图、快速扫描 CTA、示意健康提示、[USER_NAME] 个人卡片）+ 均衡双栏今日与实时扫描工作区（左侧：热量与营养素 SVG 圆环 + 带真实俯拍美食图的今日已记餐食 + 饮水追踪；右侧：交互式「拍餐识别」预览工作室，默认即呈现「[FEATURED_SCAN]」与发光食材标注标签，使桌面首屏一眼即辨为 AI 膳食扫描器！）。390x844 移动端：利落紧凑的不透明 56px 顶栏、纵向堆叠圆环 + 扫描主按钮 + 餐食列表 + 贴底对齐同一基线的原生 64px 4 标签底栏（今日、扫描、食记、趋势）。
- 圆角：清新触感消费级圆角：营养汇总与扫描取景卡 20px、餐食照片卡 14px、营养素胶囊/扫描图钉/水滴按钮 999px。

## 动效语言
- 在扫描工作室切换新菜品时，SVG `stroke-dashoffset` 营养环平滑过渡并触发利落的水平激光扫描线扫掠（在 `prefers-reduced-motion` 下直接瞬时呈现读数）。
- 顺滑的水杯水位注满动效与份量倍率滑块实时重算热量。

## 视觉与图像风格
6 张色调统一的日光俯拍健康餐实拍图（salmon-avocado-bowl、matcha-chia-parfait、chicken-quinoa-salad、avocado-egg-toast、tofu-soba-noodles、berry-protein-smoothie），各自清晰呈现于对应餐食卡片与交互式 AI 扫描样本上并叠加 SVG 食材标注标签，另为 [USER_NAME] 绘制温暖的定制 SVG 人像头像。

## 品牌语气
清透日光有机美学、温暖鼓励的健康匠心、零冰冷临床术语。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-meal-calorie-scanner-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
