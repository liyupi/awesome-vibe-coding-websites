---
name: "手工意式冰淇淋与甜点屋官网"
name_en: "Artisan Gelato Pastry Maison Website"
rounded: "none"
colors:
  sunlit_alabaster: "#F7F3EC"
  warm_travertine: "#EFE8DC"
  espresso_umber: "#231A16"
  bronte_pistachio: "#4D6B45"
  amarena_crimson: "#9E2A3B"
  burnished_honey_gold: "#C28D42"
  limestone_hairline: "#DDD3C4"
typography:
  display_headings: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_and_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  nutrition_and_price_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "充裕的画廊呼吸节奏，容器最大宽度 max-w-[1320px]，移动端 24px / 桌面端 48px 水平留白，区块垂直间距 88px–120px，并以利落的 1px #DDD3C4 细线分隔。"
radius: "雕塑感几何圆角：大图摄影画框与目录分割采用 2px 锐利编辑边角，交互风味卡片与抽屉采用 12px 温润洞石圆角，过敏原标签与按钮采用 9999px 胶囊圆角。"
---

# 手工意式冰淇淋与甜点屋官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳雪花石** `#F7F3EC` — 全站主画廊背景色
- **暖洞石米** `#EFE8DC` — 抬升品鉴卡片、礼盒格槽与沙龙面板底色
- **浓缩深棕** `#231A16` — 主展示标题、正文文字与高对比深色按钮
- **勃朗特开心果绿** `#4D6B45` — 首屏植萃缎带、风味选中边框及纯素/产区标签的核心美食强调色
- **阿玛雷纳樱桃红** `#9E2A3B` — 首屏季节丰收印章、礼盒汇总高亮与预约按钮悬停的第二鲜明强调色
- **焦糖蜜金** `#C28D42` — 克制的品鉴温度徽标、细线点缀与数值标注
- **石灰岩细线** `#DDD3C4` — 1px 建筑感分割线与卡片描边

## 字体排版
- **展示标题** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **正文与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **营养热量与价格参数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：充裕的画廊呼吸节奏，容器最大宽度 max-w-[1320px]，移动端 24px / 桌面端 48px 水平留白，区块垂直间距 88px–120px，并以利落的 1px #DDD3C4 细线分隔。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张风格统一、本地下载至 public/images/ 的定制日光编辑摄影作品：hero.webp（16:9 洞石台面上的冰淇淋与布里欧修微距静物）、craft.webp（4:3 烘烤开心果、榛子、黑巧屑与丝滑冰淇淋带微距特写）与 salon.webp（4:3 日光倾泻的米兰洞石品鉴沙龙室内）。三幅画面统一呈现地中海清晨斜射自然光与雪花石灰泥墙面质感。

## 形状与圆角
- 圆角规范：雕塑感几何圆角：大图摄影画框与目录分割采用 2px 锐利编辑边角，交互风味卡片与抽屉采用 12px 温润洞石圆角，过敏原标签与按钮采用 9999px 胶囊圆角。（规范档位：`none`）

## 动效语言
- 区块滚动进入时呈现轻柔淡入上浮（280ms–480ms cubic-bezier(0.22, 1, 0.36, 1)），借助 IntersectionObserver 增强体验，同时保持内容默认可见。
- 在季节礼盒格槽中添加或移除风味球时触发富有触感的弹出微缩放动效（220ms 弹性回落）。
- 品鉴购物袋抽屉与沙龙预约抽屉均采用 300ms ease-out 顺滑侧滑过渡并配半透明背景模糊。
- 完整遵循 prefers-reduced-motion，在减弱动态模式下关闭位移变换并即时落位。

## 品牌语气
温暖、富有感官层次、从容克制且具触感——宛如米兰策展画廊与晨间手工甜点吧台的交汇。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/artisan-gelato-pastry-maison-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
