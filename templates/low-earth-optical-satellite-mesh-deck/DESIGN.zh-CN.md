---
name: "低轨光学卫星网状网络演示文稿"
name_en: "Low-Earth Optical Satellite Mesh Deck"
colors:
  deep_space_obsidian: "#0B0E14"
  orbital_instrument_slate: "#131924"
  laser_inter_satellite_cyan: "#22D3EE"
  kapton_solar_gold: "#EAB308"
  starlight_telemetry_chalk: "#F1F5F9"
  orbital_grid_hairline: "#243044"
typography:
  geometric_aerospace_display_slide_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  aerospace_investment_thesis_enterprise_tables: { family: "Inter", weights: [400, 500, 600, 700] }
  altitude_km_ms_rtt_gbps_rad_pointing_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中的 16:9 轨道演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现且无裁切；在 390x844 移动端提供清爽的响应式舞台与触控滑动。"
radius: "利落的 4px 遥测容器与 2px 航天坐标胶囊标签。"
---

# 低轨光学卫星网状网络演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深空黑曜石** `#0B0E14` — 主要轨道 16:9 幻灯片画布背景
- **轨道仪表岩灰** `#131924` — 悬浮遥测面板、卫星平台示意图与模拟器舱体
- **星间激光青** `#22D3EE` — 光学激光链路、激活态轨道壳层弧线与进度导轨
- **聚酰亚胺太阳金** `#EAB308` — 卫星太阳翼点缀、延迟优势高亮与 ARR 柱状图
- **星光遥测白** `#F1F5F9` — 锐利高对比度主标题与等宽遥测数字
- **轨道网格细线** `#243044` — 1px 极坐标经纬网与结构面板边框

## 字体排版
- **几何航天展示型幻灯片标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **航天投资逻辑正文与企业表格** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **轨道高度 km、ms RTT、Gbps、µrad 指向精度与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中的 16:9 轨道演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现且无裁切；在 390x844 移动端提供清爽的响应式舞台与触控滑动。
- 圆角：利落的 4px 遥测容器与 2px 航天坐标胶囊标签。

## 动效语言
- 利落的 220ms ease-out 幻灯片切换过渡（在 prefers-reduced-motion 下瞬时切换）
- 第 4 页平滑的 SVG 轨道壳层圆环扩展与星间激光跳数重算动画

## 视觉与图像风格
定制内联 SVG 地球临边轨道网状星座、四象限激光卫星平台剖面图、延迟路线对比图与星座回收期曲线。

## 品牌语气
轨道航天工程专著风格——深空级的清晰度、利落的青色激光矢量、聚酰亚胺镀金焦点指标与经得起银行级审视的星座经济学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/low-earth-optical-satellite-mesh-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
