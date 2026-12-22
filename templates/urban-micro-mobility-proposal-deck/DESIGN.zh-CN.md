---
name: "城市微出行提案演示文稿"
name_en: "Urban Micro Mobility Proposal Deck"
colors:
  crisp_cloud: "#F4F6F8"
  pure_transit_card: "#FFFFFF"
  signal_cobalt: "#2563EB"
  bike_lane_lime: "#65A30D"
  amber_rush: "#D97706"
  asphalt_slate: "#1E293B"
  muted_curb: "#64748B"
  lane_hairline: "#DCE3EC"
typography:
  civic_wayfinding_slide_titles_big_numbers: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  body_copy_proposal_bullets: { family: "Inter", weights: [400, 500, 600] }
  dock_counts_co2_tonnage_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用视口居中 16:9 演示舞台（aspect-video max-w-[1360px]）；390x844 移动端提供清爽响应式舞台与滑动切页控制。"
radius: "利落交通标识几何感：圆角面板 10px、线路徽章 6px、状态胶囊 999px。"
---

# 城市微出行提案演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晴云白** `#F4F6F8` — 主体北欧日光感幻灯片底面
- **纯白公交卡面** `#FFFFFF` — 抬升的片区遥测卡片与硬件规格面板
- **信号钴蓝** `#2563EB` — 市政交通主强调色、激活线路、主操作按钮与进度条
- **骑行道青柠** `#65A30D` — 可持续辅助强调色、骑行走廊、碳减排徽章与健康车桩标记
- **高峰琥珀橙** `#D97706` — 高峰期满桩/缺车预警与调度派车指示
- **沥青石板灰** `#1E293B` — 主展示文字与高对比度导视标题
- **路缘静音灰** `#64748B` — 次级元信息、距离标签与坐标刻度
- **车道极细线** `#DCE3EC` — 利落 1px 市政网格边框

## 字体排版
- **市政导视感幻灯片标题与核心大数字** — Plus Jakarta Sans（OFL），字重 500/600/700/800。请自托管字体文件。
- **正文内容与提案要点** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **锁桩数量、CO2 减排吨数与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用视口居中 16:9 演示舞台（aspect-video max-w-[1360px]）；390x844 移动端提供清爽响应式舞台与滑动切页控制。
- 圆角：利落交通标识几何感：圆角面板 10px、线路徽章 6px、状态胶囊 999px。

## 动效语言
- 顺滑 220ms 水平切页过渡（在 prefers-reduced-motion 下瞬时切换）
- 在第 4 页切换高峰预设或点击自动调度时，SVG 车桩饱和度进度条与电动调度车矢量箭头动态演进

## 视觉与图像风格
100% 定制哥本哈根风格市政公交矢量地图、[BIKE_MODEL] 侧面正交 SVG 结构透视图、光伏锁桩站示意图与定制 CO2 柱状可视化。

## 品牌语气
哥本哈根市政乐观主义——明朗、务实、基础设施级可靠度与全民可读性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/urban-micro-mobility-proposal-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
