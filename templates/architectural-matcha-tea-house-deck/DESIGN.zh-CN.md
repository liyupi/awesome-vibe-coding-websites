---
name: "建筑风抹茶茶室演示文稿"
name_en: "Architectural Matcha Tea House Deck"
colors:
  raw_hinoki_cream: "#F6F3EC"
  ceremonial_matcha_emerald: "#2A6B3E"
  honed_basalt_charcoal: "#1A1D1A"
  bamboo_ochre: "#B88B4A"
  plaster_mist: "#EAE4D8"
  shoji_hairline: "#D8D1C2"
typography:
  architectural_serif_slide_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  brand_narrative_retail_unit_tables: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  auv_grams_cup_l_theanine_mg_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中的 16:9 建筑级演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整不裁切；在 390x844 移动端呈现清爽自适应舞台并支持触控左右滑动。"
radius: "克制建筑感 4px 摄影图板与 6px 财务数据面板。"
---

# 建筑风抹茶茶室演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **原木桧白** `#F6F3EC` — 静谧建筑日光感的 16:9 主幻灯片画布底色
- **茶道抹茶绿** `#2A6B3E` — 标志性植物主强调色、激活茶种高亮与进度条
- **哑光玄武炭** `#1A1D1A` — 庄重衬线文字墨色、封面渐变蒙版与收官深色背景
- **茶筅竹赭** `#B88B4A` — 温润手削茶筅高亮与辅助毛利柱条
- **灰泥微雾** `#EAE4D8` — 柔和内凹财务数据面板与风味笔记卡片
- **障子细线** `#D8D1C2` — 利落 1px 建筑榫卯分隔边框

## 字体排版
- **建筑感衬线幻灯片主标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **品牌叙事与零售单店数据表** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **单店营收 $、克/杯、茶氨酸 mg 与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中的 16:9 建筑级演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整不裁切；在 390x844 移动端呈现清爽自适应舞台并支持触控左右滑动。
- 圆角：克制建筑感 4px 摄影图板与 6px 财务数据面板。

## 动效语言
- 沉稳柔和的 250ms ease-out 切页过渡（在 prefers-reduced-motion 模式下即时切换）
- 在第 4 页切换不同茶树品种时，SVG 风味雷达图平滑重绘

## 视觉与图像风格
4 张静谧京都建筑与茶道仪式实拍摄影，托管于 https://media.vibefather.ai/assets/0b98d6ca-751d-4e97-be1f-fb78b3143e76/，搭配极简日本茶区产地地图与单店经济模型图表。

## 品牌语气
京都建筑专论美学——温润桧木暖意、澄澈祖母绿克制格调、严谨犀利的零售单店经济逻辑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/architectural-matcha-tea-house-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
