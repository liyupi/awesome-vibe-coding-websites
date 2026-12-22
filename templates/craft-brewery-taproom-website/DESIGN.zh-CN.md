---
name: "精酿啤酒厂品酒室网站"
name_en: "Craft Brewery Taproom Website"
colors:
  hop_green: "#5B8C2A"
  hop_deep: "#3F6520"
  amber_ale: "#E09A2D"
  amber_tint: "#F7E9CE"
  stout_brown: "#2A1A12"
  cream_paper: "#F6F1E4"
  white: "#FFFFFF"
  ink: "#241811"
  steel: "#6B5F52"
  hairline: "#E4DBC8"
typography:
  display_headlines_beer_names_prices: { family: "Bitter", weights: [600, 700] }
  body_paragraphs_controls_list_meta: { family: "Karla", weights: [400, 500, 700] }
spacing: "区块间距桌面端 88px / 移动端 60px；区块标题上方配双色套印酒花藤蔓线（酒花绿叠微错位琥珀黄），下接 13px 宽字距酒花绿眉标与 Bitter 700 clamp(28px, 3.2vw, 44px) 标题；卡片内边距 24px、间距 20px。"
radius: "酒标般亲和：卡片 8px、标签 6px、胶囊行动按钮；照片 8px 圆角加 2px 世涛棕边框，宛如印制画框。"
---

# 精酿啤酒厂品酒室网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **酒花绿** `#5B8C2A` — 品牌主色：眉标、激活标签、酒花插画与链接
- **深酒花绿** `#3F6520` — 深绿面板与页脚底色
- **琥珀艾尔** `#E09A2D` — 暖强调色：价格、重点高亮与品鉴盘摘要
- **浅琥珀** `#F7E9CE` — 标签芯片与高亮面板底色
- **世涛棕** `#2A1A12` — 深色横带、大标题与深底配字
- **奶油纸** `#F6F1E4` — 叠加细微纸纹 CSS 质感的页面主底色
- **纯白** `#FFFFFF` — 奶油纸上的卡片底色
- **墨褐** `#241811` — 正文主文字色
- **钢褐** `#6B5F52` — 辅助文字色
- **细线** `#E4DBC8` — 细分割线与卡片边框

## 字体排版
- **展示标题：大标题、酒名与价格** — Bitter（OFL），字重 600/700。请自托管字体文件。
- **正文：段落、控件与列表元信息** — Karla（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 88px / 移动端 60px；区块标题上方配双色套印酒花藤蔓线（酒花绿叠微错位琥珀黄），下接 13px 宽字距酒花绿眉标与 Bitter 700 clamp(28px, 3.2vw, 44px) 标题；卡片内边距 24px、间距 20px。
- 圆角：酒标般亲和：卡片 8px、标签 6px、胶囊行动按钮；照片 8px 圆角加 2px 世涛棕边框，宛如印制画框。

## 动效语言
- 通过 useInView 实现淡入上浮显现（12px、500ms、错峰 60ms），仅触发一次。
- 品鉴组合杯按选中顺序错峰 150ms 自下而上注满，每杯 500ms；超过四杯时木托盘左右晃动 8px 两次。
- 筛选切换时酒单行错峰 40ms 刷新；年龄核验通过时 250ms 淡出。
- prefers-reduced-motion 下所有动效即刻停用；无视差、无滚动劫持、无自动播放媒体。

## 视觉与图像风格
同一组暖琥珀光精酿摄影：挂满串灯与长木桌的品酒室、一排无字把手酒头、不锈钢发酵罐、吧台上的木托盘四杯品鉴组合、正在倾注的郁金香杯，以及暮色串灯露台——无人像、无清晰可读酒头标签或招牌文字。

## 品牌语气
地道酿酒师口吻：风趣克制、带着温热人情味，对工艺有几分自豪。风味笔记读起来就像酿酒师趁着糖化间隙随手写下的。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/craft-brewery-taproom-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
