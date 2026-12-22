---
name: "奢华高山铁路探险提案演示"
name_en: "Luxury Alpine Rail Expedition Deck"
colors:
  alpine_parchment: "#F6F3EC"
  carriage_emerald: "#112820"
  brushed_brass: "#B8904B"
  walnut_ink: "#1C1915"
  glacier_slate: "#59635E"
  frost_hairline: "#DCD6C9"
typography:
  monumental_editorial_slide_titles_cover_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  slide_body_narrative_itinerary_calculator_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  slide_numbers_01_10_altitudes_2_253m_times_fares: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "居中呈现利落的 16:9 演示画布，完美适配 1440x900 桌面端且幻灯片内部零裁切、零纵向滚动；390x844 移动端切换为响应式纵向幻灯片视图；支持 @media print 横向一页一帧打印分页。"
radius: "画面版块与指标面板采用 2px-4px 欧洲经典铁路时刻表精密微圆角，悬浮演示控制栏采用 8px 圆角。"
---

# 奢华高山铁路探险提案演示 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **高山羊皮纸** `#F6F3EC` — 暖奶油色时刻表纸张质感浅色幻灯片底色
- **车厢祖母绿** `#112820` — 标志性深森林绿深色幻灯片与封面主色
- **拉丝黄铜** `#B8904B` — 经典黄铜点缀色、海拔曲线与当前激活指示器
- **胡桃木墨黑** `#1C1915` — 奶油色幻灯片上的主要深色排版文字
- **冰川岩灰** `#59635E` — 次级图注与路线元数据文字
- **霜色细线** `#DCD6C9` — 时刻表细分割线与分栏边框

## 字体排版
- **宏大编辑风幻灯片标题与封面主标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **幻灯片正文叙述、行程说明与计价器标签** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **页码（01 / 10）、海拔高度（2,253m）、时刻与票价** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：居中呈现利落的 16:9 演示画布，完美适配 1440x900 桌面端且幻灯片内部零裁切、零纵向滚动；390x844 移动端切换为响应式纵向幻灯片视图；支持 @media print 横向一页一帧打印分页。
- 圆角：画面版块与指标面板采用 2px-4px 欧洲经典铁路时刻表精密微圆角，悬浮演示控制栏采用 8px 圆角。

## 动效语言
- 切页时呈现柔和的 300ms 交叉淡入与细微平移过渡（遵循 prefers-reduced-motion）
- 在路线探索页选择停靠站时，交互式 SVG 峰顶标记与海拔高度条平滑过渡

## 视觉与图像风格
四张由 VibeFather 使用 Nano Banana 生成的满幅高山铁路摄影作品，下载至本地 public/images/ 目录并通过相对路径 ./images/ 引用。

## 品牌语气
隽永的欧洲百年待客之道——从容优雅、利落克制、氛围醇厚且具备扎实的财务逻辑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/luxury-alpine-rail-expedition-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
