---
name: "植物温室提案演示文稿"
name_en: "Botanical Conservatory Proposal Deck"
colors:
  limestone_slide: "#F4F2EC"
  glasshouse_forest: "#12211A"
  canopy_emerald: "#2D6A4F"
  glulam_oak: "#A67B4B"
  mist_hairline: "#D9D4C9"
  pale_dew: "#E4EFE7"
typography:
  monumental_slide_headlines_cover_title: { family: "Fraunces", weights: [400, 500, 600] }
  slide_narrative_copy_interactive_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  slide_indices_01_10_lux_humidity_metrics_phasing: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 1440x900 桌面端严格居中呈现锐利 16:9 宽屏演示舞台（严禁出现生硬裁切或卡片溢出！），在 390x844 移动端转为流畅响应式纵向幻灯卡片，并提供整洁的 @media print 横向分页打印支持。"
radius: "图像图框保持 2px–4px 建筑制图精度，底部悬浮演讲者 HUD 栏采用 8px 圆角。"
---

# 植物温室提案演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石灰岩幻灯底** `#F4F2EC` — 温润哑光石灰岩日光演示画布
- **温室森林深青** `#12211A` — 深邃植物暗板岩页底与高对比主墨色
- **冠层翡翠绿** `#2D6A4F` — 活态植物强调色、激活生物群落分区与顶部进度条
- **胶合橡木棕** `#A67B4B` — 温润胶合层压木辅助强调色与桁架高亮
- **雾岚制图线** `#D9D4C9` — 精致建筑制图细线与幻灯页画框
- **浅露芽绿** `#E4EFE7` — 柔和植物数据底色与激活遥测徽章

## 字体排版
- **纪念碑感幻灯主标题与封面大字** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **幻灯叙事文案与交互控件** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引（01 / 10）、照度/湿度指标与分期节点** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：在 1440x900 桌面端严格居中呈现锐利 16:9 宽屏演示舞台（严禁出现生硬裁切或卡片溢出！），在 390x844 移动端转为流畅响应式纵向幻灯卡片，并提供整洁的 @media print 横向分页打印支持。
- 圆角：图像图框保持 2px–4px 建筑制图精度，底部悬浮演讲者 HUD 栏采用 8px 圆角。

## 动效语言
- 利落的淡入淡出与微幅横向翻页过渡（320ms cubic-bezier），全面遵循 prefers-reduced-motion。
- 在日照页切换夏至与冬至/分点时，SVG 太阳运行弧线与热压通风路径平滑更新。
- 云雾林、蕨类谷与高山旱生馆三大生物群落微气候仪表盘实现即时联动切换。

## 视觉与图像风格
4 幅由 VibeFather 借助 Nano Banana 生成的全幅建筑与植物摄影作品，下载至本地 public/images/ 并通过 ./images/ 相对路径引用。保持摄影图版完整不裁切、清晰可辨，在文字叠加处配置干净对比度柔暗衬层。

## 品牌语气
建筑感、克制沉稳、富于诗意而结构严谨——植根于木构工程、被动式自然采光与活态生态学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/botanical-conservatory-proposal-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
