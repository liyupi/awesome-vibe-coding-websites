---
name: "新中式当代茶室沙龙官网"
name_en: "Neo-Chinese Contemporary Tea House Salon"
rounded: "full"
colors:
  xuan_paper_ivory: "#F5F0E6"
  unbleached_silk: "#EAE2D3"
  sumi_ink_indigo: "#1A232E"
  cinnabar_seal_red: "#B33A2B"
  celadon_jade: "#4A6B5D"
  warm_kiln_ash: "#6E655A"
  paper_hairline: "#D5CCB9"
typography:
  editorial_serif_headings: { family: "Noto Serif", weights: [400, 500, 600, 700] }
  ui_navigation_and_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  steeping_temperature_weight_and_timer: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "富于留白的东方画廊节奏，容器最大宽度 max-w-[1320px]，移动端 24px / 桌面端 52px 水平边距，96px–124px 充裕垂直留白，并以严谨的 1px 墨蓝/宣纸细线构筑秩序。"
radius: "静谧建筑感几何：摄影画框、朱砂印章与器物底座采用 2px 利落边角；交互卡片与抽屉采用 6px 含蓄圆角；仅筛选标签与计时器按钮采用 9999px 胶囊形。"
---

# 新中式当代茶室沙龙官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **宣纸象牙** `#F5F0E6` — 全站温润宣纸质感主画布底色
- **素绢原丝** `#EAE2D3` — 抬升品茗台面板、器物展台与茶席请柬底色
- **松烟墨蓝** `#1A232E` — 主衬线排版、建筑细线与深色页脚底色
- **朱砂印红** `#B33A2B` — 首屏朱砂印章、当前冲泡圆点及预约核心强调色
- **龙泉青瓷** `#4A6B5D` — 首屏茶汤风味注记、器物筛选胶囊及计时圆环的第二矿物釉强调色
- **窑灰暖褐** `#6E655A` — 克制的窑温数据、茶香注记与辅助图注
- **宣纸细线** `#D5CCB9` — 1px 章节分割与编辑网格细线

## 字体排版
- **编辑展示衬线** — Noto Serif（OFL），字重 400/500/600/700。请自托管字体文件。
- **界面导航与正文** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **水温、克重与出汤计时** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：富于留白的东方画廊节奏，容器最大宽度 max-w-[1320px]，移动端 24px / 桌面端 52px 水平边距，96px–124px 充裕垂直留白，并以严谨的 1px 墨蓝/宣纸细线构筑秩序。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张风格高度一致、本地下载至 public/images/ 的新中式编辑摄影作品：hero.webp（16:9 哑光铁胎陶壶向青瓷茶杯倾注琥珀茶汤，配木格松影）、vessels.webp（4:3 素色粗麻与石灰岩展台上的四件柴烧陶艺茶器）、courtyard.webp（4:3 纤细木格移门通向薄雾竹石庭院的当代茶室雅间）。

## 形状与圆角
- 圆角规范：静谧建筑感几何：摄影画框、朱砂印章与器物底座采用 2px 利落边角；交互卡片与抽屉采用 6px 含蓄圆角；仅筛选标签与计时器按钮采用 9999px 胶囊形。（规范档位：`full`）

## 动效语言
- 区块随滚动呈现轻柔的 400ms 墨韵落位淡入，且全部内容默认保持可见。
- 工夫泡茶倒计时运行期间驱动顺滑的 SVG 圆形进度环（60fps requestAnimationFrame/interval）。
- 柴烧器物档案与庭院请柬采用利落的 240ms 右侧滑出抽屉。
- 全部过渡与计时指示器均完整尊重 prefers-reduced-motion。

## 品牌语气
清雅、克制、富有书卷气与温润待客之道——以现代设计的精准清晰致敬古典纸墨气韵。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/neo-chinese-contemporary-tea-house-salon · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
