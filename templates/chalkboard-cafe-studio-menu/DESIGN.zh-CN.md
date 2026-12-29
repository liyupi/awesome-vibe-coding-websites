---
name: "手绘黑板咖啡烘焙与工作室菜单"
name_en: "Chalkboard Cafe & Studio Menu"
rounded: "full"
colors:
  chalkboard_slate: "#1B211E"
  deep_slate_well: "#141917"
  dusty_chalk_white: "#F4F2EA"
  soft_slate_dust: "#B8C0BA"
  butter_pastel_chalk: "#FDE68A"
  coral_pastel_chalk: "#FCA5A5"
  sky_pastel_chalk: "#93C5FD"
  warm_oak_ledge: "#6B4C35"
typography:
  sketched_chalkboard_display: { family: "Fredericka the Great", weights: [400] }
  hand_lettered_menu_accents_callouts: { family: "Kalam", weights: [400, 700] }
  clean_cafe_descriptions_notes: { family: "Nunito", weights: [400, 600, 700] }
  prices_ratios_grind_weights: { family: "Space Mono", weights: [400, 700] }
spacing: "在 max-w-[1320px] 内构筑手工平衡的咖啡馆菜单版式，由定制内联 SVG 粉笔植物花环与虚线粉笔分隔线柔和切分，板面内边距 22px–28px，桌面端区块节奏 64px–84px（390px 移动端 44px）。"
radius: "温和的手作咖啡馆轮廓：14px–18px 柔化倒角的橡木黑板立牌、手绘感筛选胶囊与圆润实体粉笔棒按钮。"
---

# 手绘黑板咖啡烘焙与工作室菜单 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光黑板石板** `#1B211E` — 带程序化细腻粉笔灰肌理的深绿炭灰黑板主画布
- **深邃石板凹槽** `#141917` — 凹陷式菜单分区面板、交互粉笔涂鸦画板底面与收尾页脚
- **粉灰白粉笔** `#F4F2EA` — 手写展示标题、菜单主品名、粉笔框线与白色绘图粉笔（在 #1B211E 上达 WCAG AAA）
- **柔和石板粉尘** `#B8C0BA` — 清晰易读的配料风味说明、冲煮时长与柔和粉笔分隔线（在 #1B211E 上达 WCAG AA）
- **奶油黄粉笔** `#FDE68A` — 晨间起酥烘焙徽章、黑板价格高亮、每日特供与黄色绘图粉笔
- **珊瑚粉粉笔** `#FCA5A5` — 时令水果塔、招牌意式标记、手绘植物浆果与粉色绘图粉笔
- **天蓝粉笔** `#93C5FD` — 单品手冲与冷萃咖啡徽章、产区标识与天蓝色绘图粉笔
- **温润橡木边框** `#6B4C35` — 咖啡馆木质黑板压条、A 字立牌木框与画布底部的实体粉笔槽托架

## 字体排版
- **素描粉笔黑板展示体** — Fredericka the Great（OFL），字重 400。请自托管字体文件。
- **手写粉笔菜单与标注体** — Kalam（OFL），字重 400/700。请自托管字体文件。
- **清晰咖啡馆风味正文体** — Nunito（OFL），字重 400/600/700。请自托管字体文件。
- **价格、水粉比与研磨克重等宽体** — Space Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 内构筑手工平衡的咖啡馆菜单版式，由定制内联 SVG 粉笔植物花环与虚线粉笔分隔线柔和切分，板面内边距 22px–28px，桌面端区块节奏 64px–84px（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的黑板艺术视觉：程序化哑光石板粉笔灰表面肌理、手绘内联 SVG 粉笔植物分隔花环（迷迭香枝、咖啡果、麦穗）、手冲壶与可颂粉笔线画、冲煮法手绘示意图以及支持本地 PNG 导出的实时交互 HTML5 Canvas 干粉笔涂鸦墙——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：温和的手作咖啡馆轮廓：14px–18px 柔化倒角的橡木黑板立牌、手绘感筛选胶囊与圆润实体粉笔棒按钮。（规范档位：`full`）

## 动效语言
- 咖啡特供徽章与粉笔棒选择器悬停时呈现柔和粉笔光晕与轻微手绘倾角（-1deg 至 +1deg）。
- 交互涂鸦画板以 60fps 实时渲染干粉笔微粒笔触，顺畅兼容鼠标与移动端触控绘制。
- 每日黑板菜单分类筛选切换利落，点选饮品或点心加入「咖啡托盘小票」时呈现轻巧回弹提示。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path 隐藏陷阱），在 prefers-reduced-motion 下停止蒸汽卷曲循环与悬停倾角，同时保持所有菜单筛选与粉笔绘制完整可用。

## 品牌语气
温暖、亲切、手作感且细致——具体呈现起酥馅料、单品产区风味、水粉冲煮比例与街角烘焙温度，零企业套话，严禁出现任何公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/chalkboard-cafe-studio-menu · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
