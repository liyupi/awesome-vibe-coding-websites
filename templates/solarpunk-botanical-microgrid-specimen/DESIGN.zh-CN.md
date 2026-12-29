---
name: "太阳朋克植物微电网风格标本"
name_en: "Solarpunk Botanical Microgrid Specimen"
rounded: "full"
colors:
  sunlit_parchment_ivory: "#F7F4EA"
  botanical_canopy_emerald: "#15614C"
  warm_solar_brass: "#D99B26"
  terracotta_hearth: "#C86442"
  sage_glasshouse_surface: "#EAF0E6"
  sunbaked_limestone: "#EDE7D6"
  deep_forest_ink: "#122B23"
  moss_slate_muted: "#4A635A"
  meadow_mint_glow: "#73C29B"
typography:
  organic_art_nouveau_serif_display: { family: "Fraunces", weights: [500, 600, 700] }
  humane_civic_ui_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  kilowatt_telemetry_harvest_indices: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1320px] 居中布局中保持通透的植物建筑节奏，区块间以通栏内联 SVG 新艺术有机拱门藤蔓纹饰分隔，卡片内边距 24px–32px，桌面端区块纵向留白 72px–96px（390px 移动端 48px）。"
radius: "融合拱顶曲线的有机几何：标志性植物展板采用拱门圆顶（rounded-t-[140px]），常规面板采用 20px–24px 柔滑圆角（rounded-3xl），天气切换与采收筛选采用全胶囊圆角。"
---

# 太阳朋克植物微电网风格标本 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳光羊皮象牙** `#F7F4EA` — 主日光建筑羊皮纸画布背景
- **植物穹顶祖母绿** `#15614C` — 标志性太阳朋克深翠绿，用于标题、新艺术拱门线条、穹顶建筑轮廓与主交互表面
- **温润太阳黄铜** `#D99B26` — 明亮光伏金铜强调色，用于太阳能发电仪表、新艺术日光纹饰、激活态天气胶囊与阳光路径
- **赤陶暖砖色** `#C86442` — 温润陶土强调色，用于采收产量徽章、蒸发降温陶砖高光与次级有机按钮
- **鼠尾草温室面** `#EAF0E6` — 柔和植绿微调容器表面，用于微电网控制舱、遥测卡片与预约抽屉
- **暖晒石灰岩** `#EDE7D6` — 温润档案石材卡片表面，用于建筑材质展板与采收日历条目
- **深林墨绿** `#122B23` — 高对比度主正文排版与植物工程线稿（在 #F7F4EA 上达 WCAG AAA）
- **苔岩灰绿** `#4A635A` — 次要遥测注释、植物拉丁学名与共治备注（在 #F7F4EA 上达 WCAG AA）
- **草甸薄荷光** `#73C29B` — 实时清洁能量导管脉冲、热储电池盈余填充与运行中的水培雾化流

## 字体排版
- **新艺术有机衬线展示体** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **温润人文界面正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **千瓦遥测与采收索引** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 居中布局中保持通透的植物建筑节奏，区块间以通栏内联 SVG 新艺术有机拱门藤蔓纹饰分隔，卡片内边距 24px–32px，桌面端区块纵向留白 72px–96px（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的太阳朋克视觉艺术：繁复的新艺术风格内联 SVG 有机拱门分隔线（藤蔓卷草与黄铜日光纹章）、多层建筑 SVG 全景插画（玻璃温室拱顶 + 弧形光伏叶穹 + 螺旋风塔 + 梯田花架）、六幅原创内联 SVG 植物作物蚀刻插画，以及动态 SVG 街区能量流向图——零外部图片或图库照片。

## 形状与圆角
- 圆角规范：融合拱顶曲线的有机几何：标志性植物展板采用拱门圆顶（rounded-t-[140px]），常规面板采用 20px–24px 柔滑圆角（rounded-3xl），天气切换与采收筛选采用全胶囊圆角。（规范档位：`full`）

## 动效语言
- 优雅有机的过渡曲线（320ms–480ms cubic-bezier(0.22, 1, 0.36, 1)），唤起阳光微风拂动树叶的轻盈感。
- 交互式微电网 SVG 能量导管以平滑定向脉冲动画流动，流速与色彩随访客切换晴朗日光、多云微风、季风雨幕动态调整（光伏呈现琥珀黄铜、风电呈现草甸薄荷、雨水与水培呈现青翠水光）。
- 首屏植物建筑立体微缩全景轻缓驱动螺旋风电塔旋转、飘浮的金色日光微尘或随天气同步切换的细密雨丝。
- 所有区块在首屏绘制即完整可见（严禁使用 opacity: 0 或 clip-path 隐藏陷阱），当开启 prefers-reduced-motion 时所有环境 SVG/Canvas 动画平稳暂停。

## 品牌语气
明朗、脚踏实地、富有植物生机与公共精神——具体的千瓦能量平衡、雨水储量升数、作物收成公斤数与阳光建筑乐观主义，杜绝空洞环保口号或任何公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/solarpunk-botanical-microgrid-specimen · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
