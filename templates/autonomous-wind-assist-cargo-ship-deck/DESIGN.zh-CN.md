---
name: "自主风力辅助货船路演演示"
name_en: "Autonomous Wind-Assist Cargo Ship Deck"
colors:
  nautical_chart_ivory: "#F6F3EC"
  admiralty_deep_navy: "#0F223A"
  signal_buoy_vermilion: "#D94826"
  north_atlantic_seafoam: "#1F7A72"
  chart_compass_sand: "#EAE4D5"
  bathymetric_hairline: "#D2CBB9"
typography:
  editorial_monograph_display_headlines: { family: "Instrument Serif", weights: [400] }
  maritime_investment_thesis_charter_tables: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  knots_apparent_wind_tonnes_co2_t_fuel_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中的 16:9 水文演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整无裁切；在 390x844 移动端提供清晰的响应式舞台与触控滑动。"
radius: "利落的 4px 技术海图方框与 2px 海事坐标标签。"
---

# 自主风力辅助货船路演演示 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **海图象牙白** `#F6F3EC` — 主日光水文 16:9 幻灯片版面底色
- **海军部深蓝** `#0F223A` — 主衬线墨色、正交船体剪影及收尾页底色
- **信号浮标朱红** `#D94826` — 激活远洋贸易航线弧、风矢量高亮与进度轨
- **北大西洋海沫绿** `#1F7A72` — 减碳曲线、混动电推柱状图与正 IRR 徽章
- **罗盘浅沙色** `#EAE4D5` — 内嵌船舶规格表与海事遥测卡片底色
- **水深细线灰** `#D2CBB9` — 1px 经纬网格与边框分割线

## 字体排版
- **专著级大号衬线展示标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **航运投资论点与租船数据表** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **节（Knots）、视风角°、二氧化碳吨数、$/t 燃油价与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中的 16:9 水文演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整无裁切；在 390x844 移动端提供清晰的响应式舞台与触控滑动。
- 圆角：利落的 4px 技术海图方框与 2px 海事坐标标签。

## 动效语言
- 干净利落的 220ms ease-out 翻页过渡（在 prefers-reduced-motion 下瞬时切换）
- 在第 4 页切换航道时，平滑高亮 SVG 风力航线路径并旋转翼帆攻角指示器

## 视觉与图像风格
定制内联 SVG 水文远洋贸易航线图、三翼货船正交立面图、空气动力学升力极曲线与 EU ETS 碳成本瀑布图。

## 品牌语气
海事水文专著美学——澄澈象牙白海道测量图质感、深海海军蓝权威感、朱红浮标警示点缀与具备可融资性的航运租船经济学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/autonomous-wind-assist-cargo-ship-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
