---
name: "花掉十亿美元游戏"
name_en: "Spend a Billion Dollars Game"
colors:
  money_green: "#2EC27E"
  warm_cream: "#FFF8E7"
  print_ink: "#1A1A1A"
  vault_gold: "#F5B700"
  coral_sell: "#FF6B57"
typography:
  game_title_big_balance_figures: { family: "Bricolage Grotesque", weights: [600, 700, 800] }
  item_titles_descriptions_milestones: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  prices_receipt_lines_salary_math: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "首屏遗赠人欢迎条搭配醒目吸顶钞票绿 `$100,000,000,000` 金库余额横幅、分类筛选胶囊、3 至 4 列响应式 60 件贴纸商品网格，以及吸顶/可折叠的实时小票与年薪换算侧栏。"
radius: "16px 圆角贴纸卡片配 2px 实线 #1A1A1A 墨黑边框与利落 3px 硬边偏移阴影；小票底部带锯齿撕裂边。"
---

# 花掉十亿美元游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **钞票绿** `#2EC27E` — 吸顶金库余额横幅、买入按钮与美钞纸堆
- **暖奶油纸** `#FFF8E7` — 主画布背景与热敏纸小票底色
- **印刷墨黑** `#1A1A1A` — 粗实贴纸描边、利落排版字体与硬边偏移阴影
- **金库鎏金** `#F5B700` — 里程碑丝带、超级大件高亮与当前激活标签胶囊
- **珊瑚退货红** `#FF6B57` — 卖出 (-) 按钮与预算预警强调

## 字体排版
- **游戏标题与巨额余额数字** — Bricolage Grotesque（OFL），字重 600/700/800。请自托管字体文件。
- **商品名称、趣味短评与里程碑** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **商品标价、小票明细与年薪换算** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：首屏遗赠人欢迎条搭配醒目吸顶钞票绿 `$100,000,000,000` 金库余额横幅、分类筛选胶囊、3 至 4 列响应式 60 件贴纸商品网格，以及吸顶/可折叠的实时小票与年薪换算侧栏。
- 圆角：16px 圆角贴纸卡片配 2px 实线 #1A1A1A 墨黑边框与利落 3px 硬边偏移阴影；小票底部带锯齿撕裂边。

## 动效语言
- 每当余额减少或退款时，通过 requestAnimationFrame 实现顺滑的数字滚动跳动动画。
- 商品卡片悬停呈现俏皮贴纸微倾弹起效果；跨越重大里程碑或将余额花至 $0 时绽放清脆彩纸礼花。
- 在「感受数量级」标签页中呈现动态生长的百元钞票堆与等比 3D 轴测立方体。
- 遵循 prefers-reduced-motion，将余额数字改为即时跳变并暂停尺度模型的轻微浮动。

## 视觉与图像风格
100% 原创纯代码绘制的 60 件扁平贴纸 SVG 插画、风格化遗赠人金色勋章肖像、动态 SVG/Canvas 美钞堆与比例立方体，以及 Canvas 渲染的热敏小票 PNG。

## 品牌语气
俏皮、干脆、杂志玩具盒质感——幽默精巧的商品短评、利落的钞票绿与鎏金印刷墨色，绝不说教。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spend-a-billion-dollars-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
