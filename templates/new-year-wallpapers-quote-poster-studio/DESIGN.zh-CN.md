---
name: "新年烫金壁纸与格言海报工坊"
name_en: "New Year Wallpapers Quote Poster Studio"
rounded: "none"
colors:
  atelier_stone_ivory: "#F4EFE6"
  pressed_parchment_panel: "#ECE4D6"
  pressroom_obsidian: "#100F0D"
  letterpress_ink: "#1B1815"
  muted_graphite: "#5E564D"
  champagne_gold_foil: "#C49545"
  pale_burnished_gold: "#E8C97E"
  vermilion_lacquer: "#9E2A20"
  celestial_prussian_ink: "#0D1524"
  botanical_emerald_silk: "#0E2922"
typography:
  poster_annual_word_display_studio_wordmark_editorial_serif_headlines: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  poster_motto_quotes_curated_specimen_notes: { family: "Newsreader", weights: [400, 500, 600] }
  studio_controls_preset_names_swiss_poster_variant: { family: "DM Sans", weights: [400, 500, 600] }
  aspect_ratios_pixel_dimensions_poster_edition_stamps: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "利落的分栏印坊工作台：桌面端采用 max-w-[1440px] 居中容器与 60px 顶栏，左侧 62% 为画框实时 Canvas 预览舞台，右侧 38% 为可滚动属性检视栏（外边距 24px、卡片内边距 16px）；在平板与 390px 移动端优雅收拢为顶部全宽实时预览舞台、下方分组控件栏。"
radius: "精装建筑几何感：画布衬框、预设色卡瓦片、输入框与导出栏采用 2px-4px 利落微圆角；9999px 全圆角胶囊仅用于紧凑的画幅切换标签与年度词快捷胶囊。"
---

# 新年烫金壁纸与格言海报工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **印坊暖石象牙** `#F4EFE6` — 默认日光工作台背景与温润画廊展墙底色
- **压纹羊皮纸面板** `#ECE4D6` — 控制栏面板、预设色卡托盘与预览画框衬底
- **印坊曜石深黑** `#100F0D` — 招牌预设「香槟曜石」海报底色与可选暗房工作台底色
- **凸版炭黑墨色** `#1B1815` — 主工坊标题、激活标签与高对比日光文字墨色
- **沉静石墨灰** `#5E564D` — 次级标签、像素参数读数、滑块标注与版权页文字
- **香槟金箔** `#C49545` — 热压金属质感点缀、选中预设边框与画布金箔基色
- **抛光浅金** `#E8C97E` — 深色海报预设金属渐变高光与精细雕花饰线
- **朱砂大漆红** `#9E2A20` — 主导出 2x PNG 按钮、火漆印章点缀以及「朱砂漆韵」预设底色
- **星图普鲁士蓝** `#0D1524` — 「星图墨蓝」预设的夜空星盘壁纸深蓝底色
- **翡翠真丝深绿** `#0E2922` — 「翡翠真丝」预设的装饰艺术植物拱门底色

## 字体排版
- **海报年度大字、工坊刊名与编辑衬线标题** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **海报格言正文与精选样张说明** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **工坊控件、预设名称与瑞士海报变体** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **画幅比例、像素尺寸与海报版记印章** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：利落的分栏印坊工作台：桌面端采用 max-w-[1440px] 居中容器与 60px 顶栏，左侧 62% 为画框实时 Canvas 预览舞台，右侧 38% 为可滚动属性检视栏（外边距 24px、卡片内边距 16px）；在平板与 390px 移动端优雅收拢为顶部全宽实时预览舞台、下方分组控件栏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高分 HTML Canvas 艺术绘制与原创内联 SVG 工坊标记。零图库照片、零外部链接、零商业手机外壳模型。12 套预设各自融合多层烫金渐变、确定性细颗粒棉纸/金箔噪点瓦片、精致几何饰纹（天球星盘环、双层切角细线框、装饰艺术拱门、瑞士网格刻度、灯笼角结、旭日光芒线）及可选朱砂火漆印章，全部直接绘于 Canvas，所见即所得，与导出 2x PNG 像素级一致。

## 形状与圆角
- 圆角规范：精装建筑几何感：画布衬框、预设色卡瓦片、输入框与导出栏采用 2px-4px 利落微圆角；9999px 全圆角胶囊仅用于紧凑的画幅切换标签与年度词快捷胶囊。（规范档位：`none`）

## 动效语言
- 切换画幅比例（9:19.5 / 16:9 / 3:4）时，预览画框容器比例以 260ms cubic-bezier(0.22, 1, 0.36, 1) 平滑变形，同时按精准比例即时重绘高分 Canvas。
- 点选任意一张 12 套预设色卡时，实时画布于单帧内刷新，同时香槟金选中框优雅落位当前色卡。
- 点击「导出 2x PNG」后按钮展现短暂金属压印确认态，并弹出持续 3 秒的清晰提示气泡汇报导出像素尺寸与文件 KB 体积。
- 所有过渡均严格遵循 prefers-reduced-motion，绝不延迟首屏画布呈现。

## 品牌语气
富有纸墨触感、典藏印坊质感、温润耀目且沉着克制——令人联想到热压金箔版画、全棉艺术纸与精装文具，绝无浮夸营销陈词或硬编码公历年份日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-wallpapers-quote-poster-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
