---
name: "水彩植物插画纸品工坊官网"
name_en: "Watercolor Botanical Atelier Site"
rounded: "full"
colors:
  cold_pressed_cotton_paper: "#FBF8F2"
  sepia_umber_ink: "#2B241E"
  cerulean_wash: "#60A5FA"
  peony_rose_pigment: "#F472B6"
  botanical_sage: "#4D7C6F"
  raw_ochre_earth: "#D97706"
  warm_deckle_cream: "#F3EDE2"
  walnut_slate_ink: "#574E45"
  cotton_deckle_rule: "#E5DCCB"
typography:
  atelier_display_botanical_italics: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  editorial_prose_folio_notes: { family: "Newsreader", weights: [400, 500, 600] }
  pigment_controls_swatch_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 居中布局内营造舒朗呼吸感的版画室节律，配充裕纸白边距、24px–36px 图录卡片内距、细棉纸分隔线与 72px–96px 桌面端纵向节律（390px 移动端 48px）。"
radius: "柔和手工纸品几何语言：利落 4px 棉纸图版折角辅以羽化 SVG 毛边点缀、温润 16px 水彩工作台托盘、9999px 圆形陶瓷颜料碟与胶囊形晕色预设。"
---

# 水彩植物插画纸品工坊官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷压纯棉纸** `#FBF8F2` — 主 300 gsm 冷压棉纸画布，赋予温润透亮的纸面静谧感与清澈颜料显色
- **深棕褐墨水** `#2B241E` — 高对比衬线展示标题、植物钢笔线稿与编排注记（在 #FBF8F2 上达 WCAG AAA）
- **天青蓝晕染** `#60A5FA` — 透亮矿物天青水晕、空气感湿画晕色与水分稀释度提示色
- **芍药粉颜料** `#F472B6` — 柔嫩花瓣透明罩染、玫瑰色湿画光晕与植物标本晕彩点缀
- **植物鼠尾草绿** `#4D7C6F` — 沉静枝叶水彩晕染、主工坊按钮填充、茎叶阴影与音频激活态标识（配 #FBF8F2 高对比文字）
- **生赭石矿物** `#D97706` — 温暖矿土晕染、日光花粉微光、毛边边框高亮与色卡激活点缀
- **暖毛边米白** `#F3EDE2` — 下沉棉纸图录托盘、调色陶瓷颜料碟凹槽与收尾工坊尾注带
- **胡桃岩灰墨** `#574E45` — 沉稳易读的植物学正文、拉丁学名标注与水彩配方注释（在 #FBF8F2 上达 WCAG AA+）
- **棉纸毛边细线** `#E5DCCB` — 轻若无物的纸边细线、调色托盘分隔线与精致图版装裱线

## 字体排版
- **工坊展示与植物斜体衬线体** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **编排正文与图录手记体** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **颜料控件与色票标签体** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中布局内营造舒朗呼吸感的版画室节律，配充裕纸白边距、24px–36px 图录卡片内距、细棉纸分隔线与 72px–96px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的水彩艺术视觉：带冷压棉纸纹理与本地 2x PNG 导出的实时交互 HTML5 Canvas 湿画法颜料晕染引擎、SVG feTurbulence/feDisplacementMap 羽化水彩边缘遮罩、4 幅精细定制内联 SVG 植物钢笔淡彩图版（芍药、银叶桉、洋甘菊、天青鸢尾）以及 3 幅水彩设计语法图解——零外部照片或付费位图生成。

## 形状与圆角
- 圆角规范：柔和手工纸品几何语言：利落 4px 棉纸图版折角辅以羽化 SVG 毛边点缀、温润 16px 水彩工作台托盘、9999px 圆形陶瓷颜料碟与胶囊形晕色预设。（规范档位：`full`）

## 动效语言
- 流体毛细颜料晕散（450ms cubic-bezier(0.22, 1, 0.36, 1)），驱动水彩晕圈在 HTML5 Canvas 上轻柔漫开并以正片叠底自然交融。
- 有机 feTurbulence SVG 水晕边缘置换，令水彩圆晕呈现真实羽化沉淀肌理而非生硬数字圆斑，在 prefers-reduced-motion 下静谧停驻。
- 开启工坊音频后，访客调和颜料、轻触湿纸落墨或导出纸品图版时，通过 Web Audio API 响起轻柔尼龙竖琴拨弦与湿笔轻扫回响。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并优雅尊重 prefers-reduced-motion。

## 品牌语气
诗意、富有纸面触感、日光温润且具匠人精度——立足 300 gsm 冷压棉纸肌理、水粉毛细稀释配比、压花植物拉丁学名与温和工坊气息，严禁出现任何公历年份或历史日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/watercolor-botanical-atelier-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
