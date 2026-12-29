---
name: "纪实播客与深度音频期刊官网"
name_en: "Editorial Documentary Podcast Network"
rounded: "none"
colors:
  warm_archival_cream: "#F4EFE6"
  pressed_ivory_folio: "#FBF8F2"
  sumi_charcoal_ink: "#181715"
  warm_slate_graphite: "#4A4640"
  terracotta_cinnabar: "#B8442A"
  mineral_pine_teal: "#1F5B53"
  burnished_ochre_brass: "#B6862C"
  archival_rule_linen: "#DDD4C5"
  deep_phonograph_slate: "#24221F"
  parchment_wash: "#EAE2D3"
typography:
  broadsheet_masthead_feature_headlines_editorial_pull_quotes: { family: "Newsreader", weights: [400, 500, 600, 700] }
  navigation_small_caps_category_stamps_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  reel_catalog_numbers_timestamps_audio_telemetry: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "典雅文学大报版式，居中容器 max-w-[1280px]，左右留白 px-5 sm:px-8 lg:px-10，区块间采用 #DDD4C5 细双线分割；纵向留白 py-14 lg:py-20，底部固定预留 pb-28 以避让常驻播放器。"
radius: "克制的纸本印刷几何：专题面板与出版物外框 12px（rounded-xl），封套与台账行 8px（rounded-lg），方形陶土印章徽标 4px（rounded），品类筛选胶囊采用全圆角（rounded-full）。"
---

# 纪实播客与深度音频期刊官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润典藏米纸** `#F4EFE6` — 页面主背景画布，叠加细腻程序化纸纹质感
- **压纹象牙纸页** `#FBF8F2` — 浮起大报卡片、同步逐字稿阅读器、单集台账与实体出版物展柜底色
- **松烟墨黑** `#181715` — 报头展示衬线、正文主标题及底部常驻深色播放器机身
- **暖石石墨灰** `#4A4640` — 次级编辑部正文、节目导语与逐字稿说明文字
- **陶土朱砂印** `#B8442A` — 核心编辑部印章强调色，用于报头方印、当前播放头、逐字稿激活竖线与主按钮
- **矿物松石青** `#1F5B53` — 第二高辨识度传统矿物色，用于首屏封面版画、建筑/科学分类印章与黑胶封套
- **古铜赭黄** `#B6862C` — 模拟磁带电平表暖调金属色，用于历史分类标签、音量指示与赞助人荣誉标记
- **典藏细线亚麻** `#DDD4C5` — 利落的 1px 报刊双栏细线、分割线与台账表格边框
- **深黑胶岩灰** `#24221F` — 底部播放器嵌套控件、倍速切换胶囊与深色黑胶展台内框
- **羊皮纸晕染** `#EAE2D3` — 当前朗读逐字稿段落底色、单集行悬停底色与筛选标签填充

## 字体排版
- **报头、专题主标题与编辑部引语** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **导航、小型大写分类印标与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **磁带编目号、时间戳与音频遥测** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：典雅文学大报版式，居中容器 max-w-[1280px]，左右留白 px-5 sm:px-8 lg:px-10，区块间采用 #DDD4C5 细双线分割；纵向留白 py-14 lg:py-20，底部固定预留 pb-28 以避让常驻播放器。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 本地代码绘制的原创编辑部版画视觉，零外部图片与音频文件：4 套层次丰富的定制 SVG 节目封套（建筑几何、水墨渐变、方形陶土编目印章与矿物松青/赭黄配色）、高 DPI HTML5 Canvas 可拖拽波形，以及精绘黑胶唱片、线装期刊跨页与帆布托特包 SVG 插图。

## 形状与圆角
- 圆角规范：克制的纸本印刷几何：专题面板与出版物外框 12px（rounded-xl），封套与台账行 8px（rounded-lg），方形陶土印章徽标 4px（rounded），品类筛选胶囊采用全圆角（rounded-full）。（规范档位：`none`）

## 动效语言
- 常驻迷你播放器的 Canvas 波形在 Web Audio 播放时以 60fps 流畅更新，呈现陶土朱砂进度填充、细腻律动呼吸感以及点击/拖拽精准定位。
- 同步逐字稿阅读器以 200ms 平滑铺开羊皮纸底色并点亮左侧陶土朱砂竖线，点击任意段落或拖动波形时瞬间同步跳转。
- 黑胶实体卡在悬停或切换查看时，于 280ms cubic-bezier(0.22, 1, 0.36, 1) 内将 180g 唱片 SVG 从凸版几何封套中平滑抽出 24px。
- 所有编辑部区块默认可见，零阻塞滚动的 clip-path 隐藏，并在 prefers-reduced-motion 下优雅降级。

## 品牌语气
文学感、温润、从容、富有纸张触感且恪守新闻纪实克制——如同收藏级纸质杂志与便携开盘磁带录音机的结合体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-documentary-podcast-network · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
