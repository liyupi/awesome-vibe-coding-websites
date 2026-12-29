---
name: "上诉与公司法务律师简历网站"
name_en: "Legal Counsel Attorney Resume"
rounded: "none"
colors:
  archival_bone: "#F5F1E8"
  chambers_vellum: "#FCFBF7"
  judicial_obsidian: "#16181D"
  appellate_oxblood: "#7A1F2B"
  burnished_brass: "#9B7432"
  warm_ledger_stone: "#D9D1C3"
  slate_chancery: "#4E535E"
  chambers_charcoal: "#1E222B"
typography:
  high_contrast_editorial_display_serif: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  executive_legal_body_ui: { family: "Inter", weights: [400, 500, 600] }
  docket_codes_bar_rolls_valuations: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1180px] 居中容器内保持克制编辑比例，移动端 24px / 桌面端 44px 外边距，76px–100px 区块纵距配古典双细线（#D9D1C3 与 #9B7432）分隔，账本行保留充裕留白。"
radius: "严守古典锐利编辑几何：账本行、建筑图版与按钮采用 0px–2px 锐角，案号标签配 2px 细描边呈现专著质感。"
---

# 上诉与公司法务律师简历网站 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案骨白** `#F5F1E8` — 静奢羊皮纸质感主背景色
- **律所羊皮白** `#FCFBF7` — 抬升的案卷账本卡片、案情抽屉与编辑面板表面色
- **司法墨黑** `#16181D` — 高对比展示衬线标题、正文文案与权威排版主墨色
- **上诉绛红** `#7A1F2B` — 首屏律所徽印、激活案卷筛选、裁决标签与主按钮的标志性主强调色
- **古铜金** `#9B7432` — 双细线分割线、首屏图版边角镶边与执业荣誉标识的建筑感次级强调色
- **暖账本石** `#D9D1C3` — 1px 细描边、账本表格分割线与结构网格线
- **石板书记墨** `#4E535E` — 次级案号标签、法庭副标、任职时长与法学文献引注色
- **律所炭黑** `#1E222B` — 首屏几何律所图版与高管摘要带的深沉建筑底色

## 字体排版
- **高对比编辑展示衬线体** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **商务法务正文与界面文字** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **案号、执业登记号与标的估值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1180px] 居中容器内保持克制编辑比例，移动端 24px / 桌面端 44px 外边距，76px–100px 区块纵距配古典双细线（#D9D1C3 与 #9B7432）分隔，账本行保留充裕留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码建筑与法学专著矢量工艺：首屏深邃律所炭黑画框内的经典廊柱立面与圆形律所徽印 SVG、案卷账本上方实时交互式标的构成条、自定义双线字标及 Lucide 极简图标，零照片与外部图片 URL。

## 形状与圆角
- 圆角规范：严守古典锐利编辑几何：账本行、建筑图版与按钮采用 0px–2px 锐角，案号标签配 2px 细描边呈现专著质感。（规范档位：`none`）

## 动效语言
- 所有区块默认完整可见，无 opacity:0 或 clip-path 显隐陷阱；采用 180ms–240ms cubic-bezier(0.22, 1, 0.36, 1) 过渡驱动案卷筛选、脱敏案情抽屉与首屏图版视角切换。
- 悬停首屏 SVG 建筑徽印时外圈刻度环缓缓微转（在 prefers-reduced-motion 下禁用），内部几何保持锐利静止。
- 可选 Web Audio API 机械轻击与柔和铜钟确认提示音仅在访客点击顶栏音效开关后触发。

## 品牌语气
权威、克制、静奢、学术严谨且具法律纪律性——杜绝浮夸炫技与口语化陈词滥调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/legal-counsel-attorney-resume · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
