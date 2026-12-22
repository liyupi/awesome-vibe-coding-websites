---
name: "园林绿化与草坪养护网站"
name_en: "Landscaping and Lawn Care Website"
colors:
  deep_fern: "#1E4D2B"
  fern_deeper: "#163822"
  fresh_lime: "#B7E36B"
  lime_tint: "#EDF6DA"
  warm_terracotta: "#C8643B"
  terracotta_tint: "#F8E7DE"
  soft_stone: "#F2F0EA"
  white: "#FFFFFF"
  ink: "#1E2B22"
  steel: "#5C6B5F"
  hairline: "#DEDCD2"
typography:
  display_headlines_section_titles_prices: { family: "Fraunces", weights: [600, 700] }
  body_paragraphs_controls_calendar_cells: { family: "Work Sans", weights: [400, 500, 600, 700] }
spacing: "区块纵向间距桌面端 96px / 移动端 64px；区块眉题使用 14px 加宽字距暖陶土色文字，其下为 clamp(30px, 3.4vw, 46px) 的 Fraunces 700 标题；卡片内边距 28px，网格间距 24px。"
radius: "温润自然质感：卡片与照片 12px、标签 8px、按钮采用全胶囊圆角——此处不宜用极端大圆角，也绝不能冰冷方正，保持连贯有机的温和圆润感。"
---

# 园林绿化与草坪养护网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深蕨绿** `#1E4D2B` — 首屏遮罩与底色、深色区块底色、浅色背景标题
- **极深蕨绿** `#163822` — 页脚底色
- **鲜柠绿** `#B7E36B` — 主行动按钮填充、激活标签、时间轴节点——严禁作为浅底小字
- **浅柠绿** `#EDF6DA` — 春季标签与高亮面板
- **暖陶土** `#C8643B` — 点缀色、秋季日历顶线、次级按钮与眉题文字
- **浅陶土** `#F8E7DE` — 秋季标签与提示面板
- **柔石白** `#F2F0EA` — 浅色区块背景
- **纯白** `#FFFFFF` — 卡片与表单面板
- **墨绿黑** `#1E2B22` — 浅色背景主标题与正文
- **苔钢灰** `#5C6B5F` — 浅色背景次级文字；深色背景上使用 #B9C9BB
- **细线灰** `#DEDCD2` — 分割细线与卡片边框

## 字体排版
- **展示字体：主标题、区块标题、价格数字** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **正文字体：段落、表单控件、日历单元格** — Work Sans（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块纵向间距桌面端 96px / 移动端 64px；区块眉题使用 14px 加宽字距暖陶土色文字，其下为 clamp(30px, 3.4vw, 46px) 的 Fraunces 700 标题；卡片内边距 28px，网格间距 24px。
- 圆角：温润自然质感：卡片与照片 12px、标签 8px、按钮采用全胶囊圆角——此处不宜用极端大圆角，也绝不能冰冷方正，保持连贯有机的温和圆润感。

## 动效语言
- 借助 useInView 触发单次渐显上浮入场（16px、500ms、60–90ms 错落延迟）。
- 营造流程轴的 SVG 藤蔓在 900ms 内从左向右绘制，各步骤间隔 80ms 显现；估算器月费变化时以 200ms 补间过渡。
- 作品画廊照片悬停时在框内放大至 1.03 倍（400ms）；分类筛选切换以 200ms 交叉淡入。
- 在 prefers-reduced-motion 下立即关闭全部动效；禁止视差滚动、禁止滚动劫持、禁止自动播放媒体。

## 视觉与图像风格
同一拍摄基调的午后暖光庭院摄影：精巧种植花境、青石小径、修剪出规整条纹的草坪与黄昏庭院灯光场景，自然暖光搭配葱郁绿意与陶土点缀——画面中不出现工人、不出现人脸、不出现器械品牌标识、不出现任何可读文字。

## 品牌语气
温暖、内行、不疾不徐——就像一位乐于把院子脾性讲清楚的园艺师。具体到植物与月份，拒绝空洞的企业套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/landscaping-and-lawn-care-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
