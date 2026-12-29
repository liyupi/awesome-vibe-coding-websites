---
name: "新年典藏数字案头杂志"
name_en: "New Year Editorial Digital Desk Magazine"
rounded: "none"
colors:
  warm_archival_ivory: "#F6F1E7"
  pressed_linen_cream: "#EFE7D8"
  letterpress_charcoal: "#1C1917"
  graphite_serif_ink: "#575049"
  champagne_gold_foil: "#B88A3B"
  burnished_foil_highlight: "#DFB86B"
  seal_vermilion: "#A63429"
  archival_rule_taupe: "#D8CEBC"
  candlelit_sepia_paper: "#ECE0C8"
  obsidian_night_ground: "#11100E"
typography:
  masthead_display_chapter_titles_drop_caps_pull_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  long_form_essay_prose_standfirst_decks: { family: "Newsreader", weights: [400, 500, 600] }
  editorial_ui_navigation_theme_pills_captions: { family: "DM Sans", weights: [400, 500, 600] }
  folio_numbers_plate_indices_margin_note_numerals: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "舒展的精装书籍比例：桌面端采用 max-w-[1320px] 编辑跨页容器与 12 列网格（左侧 2 列书眉索引、居中 6 列 62-66ch 黄金阅读行宽、右侧 4 列交互式旁注栏），章节之间保持 96px-128px 纵向呼吸空间，390px 移动端保持 20px 外侧水平留白。"
radius: "建筑感印刷锐利度：封面双框、章节版画、拉引语标线与手账单页采用 0px-2px 锐利细角；9999px 全圆角胶囊仅用于紧凑的阅读模式与字号分段切换控件。"
---

# 新年典藏数字案头杂志 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调典藏象牙纸** `#F6F1E7` — 默认象牙模式页面画布与细腻棉纸基底
- **压纹亚麻奶白** `#EFE7D8` — 默认象牙模式浮层书卡、封面衬底与旁注面板
- **凸版炭黑墨色** `#1C1917` — 默认主展示标题与高对比长文正文油墨
- **石墨衬线次墨** `#575049` — 默认次级图注、作者署名、书眉与旁注正文
- **香槟金箔** `#B88A3B` — 烫压刊头金箔渐变主色、建筑框线、章节分隔线与阅读进度条
- **抛光金箔高光** `#DFB86B` — 金箔光泽高光、夜间模式金色强调与版画细部线条
- **朱砂火漆红** `#A63429` — 新年喜庆火漆徽章、首字下沉装饰、脚注编号与目录当前项标记
- **典藏细线灰褐** `#D8CEBC` — 利落 1px 编辑分栏细线、表格边框与封面双层线框
- **烛光复古羊皮纸** `#ECE0C8` — 复古棕阅读模式暖色羊皮纸背景（配 #281F16 深褐墨色与 #E2D3B5 浅卡面）
- **曜石夜沙龙底色** `#11100E` — 曜石夜阅读模式深色画布（配 #1A1815 抬升表面、#EDE6D8 暖白玉文字与 #D4AA5A 烫金色）

## 字体排版
- **刊头展示标题、章节题名、首字下沉与拉引语** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **长文正文与导语副题** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **编辑界面导航、主题胶囊与图注** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **书眉页码、版画编号与旁注序码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：舒展的精装书籍比例：桌面端采用 max-w-[1320px] 编辑跨页容器与 12 列网格（左侧 2 列书眉索引、居中 6 列 62-66ch 黄金阅读行宽、右侧 4 列交互式旁注栏），章节之间保持 96px-128px 纵向呼吸空间，390px 移动端保持 20px 外侧水平留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零第三方图库照片与外部图片链接。全部视觉锚点均以博物馆级多层内联 SVG 铜版烫金插画实现：一幅宏阔的天文植物主题封面版画、四幅各具意境的章节题头版画、雕花几何章节分隔符与朱砂新年火漆徽章——全部绑定 CSS 自定义变量，在象牙纸、复古羊皮纸与曜石夜下皆澄澈精致。

## 形状与圆角
- 圆角规范：建筑感印刷锐利度：封面双框、章节版画、拉引语标线与手账单页采用 0px-2px 锐利细角；9999px 全圆角胶囊仅用于紧凑的阅读模式与字号分段切换控件。（规范档位：`none`）

## 动效语言
- 顶部 2.5px 纤细阅读进度条随读者滚动通过 requestAnimationFrame 连续驱动 scaleX(0..1)，叠加柔和的香槟金至朱砂红渐变光泽。
- 侧滑目录抽屉以 280ms cubic-bezier(0.22, 1, 0.36, 1) 从左侧伴随半透明暗幕滑入，支持焦点管理与 Escape 键关闭。
- 点击正文行内脚注序号时，右侧对应旁注卡片触发 360ms 金箔边框微光脉冲并在视口外时平滑对齐滚动；在小于 1024px 的移动端，行内注释卡片直接在段落下方平滑展开。
- 切换阅读模式（象牙/复古/曜石夜）时，纸面、文字与 SVG 版画描边变量在 240ms ease-out 内柔和平滑过渡；所有动效均在 prefers-reduced-motion 下优雅降级。

## 品牌语气
克制、雅致、精准且饱含温润的辞旧迎新仪式感——接近国际典藏季刊与凸版印刷专著，绝无浮夸营销口号或硬编码公历年份日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-editorial-digital-desk-magazine · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
