---
name: "京都单品抹茶茶道电商官网"
name_en: "Artisan Kyoto Matcha Ceremony Storefront"
rounded: "full"
colors:
  washi_parchment: "#F6F2E9"
  bamboo_mist: "#EAE6DB"
  roasted_charcoal: "#1D211D"
  ceremonial_uji_jade: "#2D5E3F"
  persimmon_lacquer: "#B84A27"
  stone_mill_slate: "#5E645C"
  washi_hairline: "#D5D0C3"
typography:
  ceremonial_serif_display: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  storefront_prose_and_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  harvest_telemetry_and_whisk_timer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "平衡的新禅意节奏，容器最大宽度 max-w-[1320px]，移动端 24px / 桌面端 48px 水平留白，88px–120px 垂直章节韵律并以 1px 和纸细线（#D5D0C3）清晰界定。"
radius: "具触感的自然几何：微距摄影画框采用 2px 锐利编辑边角，品种卡片与订阅面板采用 10px 温润倒角，按钮与配送周期标签采用 9999px 胶囊形。"
---

# 京都单品抹茶茶道电商官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **和纸羊皮白** `#F6F2E9` — 全站温润手工和纸主画布底色
- **竹雾浅米** `#EAE6DB` — 抬升品种品鉴台、点茶面板与茶碗底座色
- **焙炭深墨** `#1D211D` — 主衬线标题、正文文字与深色页脚底色
- **宇治翡翠绿** `#2D5E3F` — 首屏产区徽标、风味雷达填充与核心 DTC 按钮的标志性抹茶深翠强调色
- **柿漆朱红** `#B84A27` — 首屏初摘印章、周期订阅省钱角标及计时激活提示的第二暖漆强调色
- **石磨板岩灰** `#5E645C` — 克制的风土坐标、克重参数与辅助标签
- **和纸细线** `#D5D0C3` — 1px 品鉴行与卡片分割细线

## 字体排版
- **茶道展示衬线** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **商城正文与交互控件** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **采摘参数与点茶计时** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：平衡的新禅意节奏，容器最大宽度 max-w-[1320px]，移动端 24px / 桌面端 48px 水平留白，88px–120px 垂直章节韵律并以 1px 和纸细线（#D5D0C3）清晰界定。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张风格统一、本地下载至 public/images/ 的日光京都编辑摄影作品：hero.webp（16:9 浅色桧木台上深色乐烧茶碗内泛起细腻翡翠茶沫与百本立茶筅微距）、harvest.webp（4:3 花岗岩石磨槽沿与竹茶杓旁鲜翠石磨抹茶粉堆特写）、chawan.webp（4:3 洞石展台上的三只手工粗陶抹茶碗与素麻茶巾）。

## 形状与圆角
- 圆角规范：具触感的自然几何：微距摄影画框采用 2px 锐利编辑边角，品种卡片与订阅面板采用 10px 温润倒角，按钮与配送周期标签采用 9999px 胶囊形。（规范档位：`full`）

## 动效语言
- 在 4 款单一品种风味档案间切换时，SVG 雷达多边形与横向评分条呈现 360ms 顺滑插值过渡。
- 支持薄茶（Usucha）与浓茶（Koicha）双模式的逐秒圆形点茶倒计时环，并联动高亮当前步骤。
- 280ms 右侧滑出购物袋抽屉，配清脆的商品数量增减反馈。
- 完整遵循 prefers-reduced-motion，且所有区块默认保持可见。

## 品牌语气
静谧、精准、富于植物本味且敬重手作工艺——融合画廊编辑沉静感与明快直觉的 DTC 购物体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/artisan-kyoto-matcha-ceremony-storefront · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
