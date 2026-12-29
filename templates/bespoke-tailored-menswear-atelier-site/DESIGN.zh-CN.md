---
name: "高级定制男装裁缝工坊官网"
name_en: "Bespoke Tailored Menswear Atelier Site"
rounded: "none"
colors:
  gallery_chalk: "#F8F7F4"
  atelier_obsidian: "#111111"
  worsted_charcoal: "#2B2B2E"
  sartorial_oxblood: "#7A1F2B"
  champagne_chalk: "#C5A87A"
  slate_silver: "#6B6B70"
  pattern_hairline: "#DCD9D2"
typography:
  runway_display_serif: { family: "Bodoni Moda", weights: [400, 500, 600, 700] }
  architectural_ui_sans: { family: "Inter", weights: [400, 500, 600] }
  look_numbers_gsm_weights_and_measurements: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "利落严谨的秀场画册网格，容器最大宽度 max-w-[1360px]，移动端 24px / 桌面端 48px 水平边距，以 1px 纸版细线（#DCD9D2）勾勒结构框架，搭配 96px–128px 充裕编辑章节留白。"
radius: "纯粹建筑级几何：画册摄影画框、样布台与结构分割线一律采用 0px 锐利直角；表单输入框与规格徽标采用 2px 微倒角；杜绝蓬松圆润的胶囊卡片。"
---

# 高级定制男装裁缝工坊官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊粉笔白** `#F8F7F4` — 全站凌厉秀场画册纸张主底色
- **工坊黑曜石** `#111111` — 主高对比标题、锐利分割线、深色编辑区块与主按钮底色
- **精纺炭黑** `#2B2B2E` — 次级深色面料检视台与西装规格面板底色
- **高定酒红** `#7A1F2B` — 首屏造型编号、激活驳领描边与手工缝线标记的标志性真丝内衬深红强调色
- **香槟粉笔金** `#C5A87A` — 首屏细线、内袋刺绣金线预览与黄铜索引的第二暖调裁缝粉笔强调色
- **板岩冷银** `#6B6B70` — 画册图号、克重（GSM）参数与辅助说明文字
- **纸版细线** `#DCD9D2` — 利落 1px 编辑网格描边

## 字体排版
- **秀场高对比衬线** — Bodoni Moda（OFL），字重 400/500/600/700。请自托管字体文件。
- **建筑感界面无衬线** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **造型编号、克重与量体尺寸** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：利落严谨的秀场画册网格，容器最大宽度 max-w-[1360px]，移动端 24px / 桌面端 48px 水平边距，以 1px 纸版细线（#DCD9D2）勾勒结构框架，搭配 96px–128px 充裕编辑章节留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张高度统一、本地下载至 public/images/ 的高定男装影棚摄影作品：hero.webp（16:9 日光极简画廊内哑光黑人台展示的炭黑双排扣戗驳领羊毛西装）、cloth.webp（4:3 深胡桃木剪裁台上错落铺展的精纺人字纹、海军蓝斜纹、驼毛法兰绒与酒红真丝内衬及黄铜裁缝剪）、atelier.webp（4:3 粉笔白灰泥高挑空间、黑钢三折试衣镜与白线假缝坯衣的私享试衣室）。

## 形状与圆角
- 圆角规范：纯粹建筑级几何：画册摄影画框、样布台与结构分割线一律采用 0px 锐利直角；表单输入框与规格徽标采用 2px 微倒角；杜绝蓬松圆润的胶囊卡片。（规范档位：`none`）

## 动效语言
- 面料样布检视台内配备实时追踪指针的圆形光学放大镜（2.6× 放大环配十字准星），并在移动端提供无障碍点击/触控聚焦切换。
- 在定制西装 SVG 预览中切换驳领廓形、扣型结构与真丝内衬色号时呈现利落的 240ms 过渡。
- 右侧停靠的私享试衣档案抽屉采用 300ms 顺滑滑入与清晰确认回执状态。
- 严格遵循 prefers-reduced-motion，确保所有区块默认即时可见。

## 品牌语气
锋利、权威、从容且具建筑秩序——在冷峻黑白单色与真丝内衬暖意间重现欧洲与米兰制版剪裁室氛围。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bespoke-tailored-menswear-atelier-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
