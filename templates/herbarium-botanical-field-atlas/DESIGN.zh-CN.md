---
name: "植物标本馆压制植物图谱"
name_en: "Herbarium Botanical Field Atlas"
rounded: "none"
colors:
  aged_archival_mounting_board: "#F4EFE2"
  pressed_folio_cream: "#EDE5D1"
  botanical_sepia_ink: "#2B251D"
  herbarium_umber_ink: "#594D3E"
  pressed_fern_olive: "#4A6345"
  dried_ochre_linen_tape: "#C7A46B"
  alpine_gentian_slate: "#3E5A78"
  folio_rule_parchment: "#D4C7AD"
typography:
  classical_binomial_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  botanical_field_notes_body_serif: { family: "Lora", weights: [400, 500, 600] }
  accession_index_scale_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 容器内构建均衡的 12 列博物馆画册版式，留足档案留白、双发丝标本画框、24px–32px 页内边距，以及舒缓的 68px–92px 纵向区块节律（390px 移动端 48px）。"
radius: "利落裁纸档案几何：锐利 0px–2px 标本装裱卡纸、2px 缝线质感分类签卡片、纯圆 9999px 光学放大镜镜片与椭圆入藏印戳。"
---

# 植物标本馆压制植物图谱 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **做旧无酸装裱板** `#F4EFE2` — 主棉纸植物标本画布，再现博物馆百年无酸装裱卡纸的温润底色
- **压制档案米黄** `#EDE5D1` — 次级标本柜抽屉底面、分类卡片托盘与档案尾注页脚带
- **植物墨褐** `#2B251D` — 主高对比展示标题、拉丁双名标题、双发丝标本边框与标本线稿墨色（在 #F4EFE2 上达 WCAG AAA）
- **标本馆褐灰墨** `#594D3E` — 易读植物田野笔记、形态学正文与生境批注（在 #F4EFE2 上达 WCAG AA+）
- **压制蕨叶橄榄** `#4A6345` — 标志性植物强调色、主行动按钮填充（配 #F4EFE2 纸色文字）、压制叶色与椭圆入藏印戳
- **干赭亚麻胶带** `#C7A46B` — 固定压制茎秆的半透明背胶亚麻贴条、黄铜放大镜边框细节点缀与秋银杏叶脉色
- **高山龙胆岩蓝** `#3E5A78` — 高山龙胆与野鸢尾花瓣的压制植物色素强调色，以及激活态解剖热点标记
- **档案发丝羊皮纸** `#D4C7AD` — 1px 发丝页面分隔线、校准毫米比例尺刻度与卡片发丝边框

## 字体排版
- **古典双名法展示衬线体** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **植物田野笔记正文衬线体** — Lora（OFL），字重 400/500/600。请自托管字体文件。
- **馆藏编号与比例尺等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内构建均衡的 12 列博物馆画册版式，留足档案留白、双发丝标本画框、24px–32px 页内边距，以及舒缓的 68px–92px 纵向区块节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的植物科学插画：4 幅博物馆级多层内联 SVG 压制植物图版（绵马鳞毛蕨羽片、无茎高山龙胆、银杏扇形叶簇、西伯利亚野鸢尾），完整呈现半透明干赭亚麻胶带、校准毫米尺、椭圆油墨入藏戳、交互式 2x–4x 矢量放大镜视图、离线 PNG 图版导出以及 3 幅植物标本馆设计语法图解——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：利落裁纸档案几何：锐利 0px–2px 标本装裱卡纸、2px 缝线质感分类签卡片、纯圆 9999px 光学放大镜镜片与椭圆入藏印戳。（规范档位：`none`）

## 动效语言
- 切换压制植物标本与展开形态学田野抽屉时采用舒缓的 260ms cubic-bezier(0.22, 1, 0.36, 1) 过渡。
- 丝滑无抖动的 60fps 指针与触控驱动圆形放大镜追踪，呈现锐利纯矢量放大效果；在 prefers-reduced-motion 下提供点选式预设解剖热点检视。
- 开启顶栏「档案音效」后，通过 Web Audio API 触发轻柔羊皮纸摩挲声与黄铜镜框轻叩声。
- 所有区块在首屏绘制即完整可见，严禁使用 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱。

## 品牌语气
学术、从容、充满植物学严谨度与博物馆档案温润质感——立足野外采集形态观察、拉丁双名法分类、叶脉解剖细节与无酸棉纸质感，严禁出现任何公历年份或采集日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/herbarium-botanical-field-atlas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
