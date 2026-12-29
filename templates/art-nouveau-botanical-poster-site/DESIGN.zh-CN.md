---
name: "新艺术植物海报官网"
name_en: "Art Nouveau Botanical Poster Site"
rounded: "full"
colors:
  warm_ivory_parchment: "#F7F1E3"
  antique_sage: "#4D6B59"
  burnished_ochre_gold: "#C5963E"
  deep_plum_umber: "#2C1E24"
  pressed_linen_surface: "#EDE3CE"
  smoked_sage_ink: "#3B4F43"
  iris_amethyst: "#6E4B6B"
  amber_verbena: "#B86F35"
typography:
  art_nouveau_display_monogram: { family: "Cinzel Decorative", weights: [400, 700] }
  editorial_headings_italic_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  botanical_narrative_ledger_copy: { family: "Lora", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 居中容器内构建均衡的石版画图版节奏，外缘勾勒纤细古铜金双框，配 24px–36px 铭牌卡片内边距、对称内联 SVG 花藤区块分隔带，以及 72px–96px 桌面端纵向节律（390px 移动端 48px）。"
radius: "有机拱形几何语言：海报框与卡片采用圆顶钥匙孔/尖拱顶弧（rounded-t-[160px]），搭配细腻 12px 倒角面板与圆形镀金火漆印章徽章（9999px）。"
---

# 新艺术植物海报官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖象牙羊皮纸** `#F7F1E3` — 主石版画棉纸基底，赋予画面温暖博物馆质感与清晰可读性
- **复古鼠尾草绿** `#4D6B59` — 标志性植物藤蔓叶色、主药房按钮、前调标识与拱框阴翳
- **古铜赭金** `#C5963E` — 镀金花丝线条、鞭梢藤蔓边框、铭牌徽章与激活态焦点镶边
- **深梅褐墨色** `#2C1E24` — 高对比主展示标题、彩绘玻璃铅条勾线与正文油墨（在 #F7F1E3 上达 WCAG AAA）
- **压纹亚麻纸面** `#EDE3CE` — 抬升植物标本卡片、嗅觉手账插栏与页脚羊皮纸底带
- **烟熏鼠尾草墨** `#3B4F43` — 清晰易读的次级植物说明、蒸馏手记与元数据注脚（在 #F7F1E3 上达 WCAG AA）
- **鸢尾紫晶** `#6E4B6B` — 彩绘玻璃鸢尾花瓣高光、花香中调指示与海报光环晕染
- **琥珀马鞭草** `#B86F35` — 温润树脂后调色条、柑橘果皮点缀与背光彩绘玻璃琥珀暖辉

## 字体排版
- **新艺术展示标题与徽标体** — Cinzel Decorative（OFL），字重 400/700。请自托管字体文件。
- **编排标题与斜体引文体** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **植物叙事与手账正文体** — Lora（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器内构建均衡的石版画图版节奏，外缘勾勒纤细古铜金双框，配 24px–36px 铭牌卡片内边距、对称内联 SVG 花藤区块分隔带，以及 72px–96px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的美好年代植物海报艺术：多层定制内联 SVG 鞭梢藤蔓拱门、配 #2C1E24 铅条勾线的对称彩绘玻璃鸢尾光环、镀金药房香水瓶插画、植物香调图腾，以及离线 2x PNG Canvas 海报导出——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：有机拱形几何语言：海报框与卡片采用圆顶钥匙孔/尖拱顶弧（rounded-t-[160px]），搭配细腻 12px 倒角面板与圆形镀金火漆印章徽章（9999px）。（规范档位：`full`）

## 动效语言
- 从容有机缓动（360ms cubic-bezier(0.22, 1, 0.36, 1)），驱动拱框色温切换、香调金字塔层级舒展与嗅觉手账面板过渡。
- 访客调节调香台中的前调、中调与后调植物香精时，实时彩绘玻璃鸢尾光环平滑插值色相与明度。
- 细腻轻盈的藤蔓微光与镀金铭牌悬停辉光，在 prefers-reduced-motion 下平稳静止。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
诗意、典雅、富有纸感与从容节律——生动的植物学命名、浸渍配比、镀金药房工艺与阳光温室暖意，严禁出现任何公历年份或日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/art-nouveau-botanical-poster-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
