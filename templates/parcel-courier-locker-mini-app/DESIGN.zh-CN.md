---
name: "快递物流与智能取件柜小程序"
name_en: "Parcel Courier Locker Mini-App"
rounded: "full"
colors:
  daylight_cloud_canvas: "#F7FAFD"
  frosted_studio_backdrop: "#E6EEF7"
  pure_daylight_card: "#FFFFFF"
  cobalt_courier_primary: "#1D5BFF"
  sky_frost_tint: "#EAF1FF"
  emerald_delivered: "#0F9D6E"
  amber_transit_signal: "#D97706"
  deep_slate_ink: "#0F172A"
  cool_slate_muted: "#52627A"
  frost_hairline: "#DCE5F1"
typography:
  display_headings_station_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_body_text: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  pickup_codes_waybills_pricing: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "利落的 4px/8px 移动端栅格：屏幕左右内边距 16px，卡片纵向间距 12px，所有开锁按钮、筛选胶囊、滑块与底部导航项触控热区 >=44px，吸顶三标签底部导航栏上方预留 76px 滚动安全留白。桌面端（>640px）呈现居中平衡双栏日光展示台（max-w-5xl、gap-10、外边距 24px），左侧为 402px x min(820px, calc(100vh - 48px)) 交互式手机视口，右侧为 340px 场景与物流控制面板。"
radius: "包裹与取件柜卡片 20px，紧凑徽章与状态胶囊 9999px，输入框与包裹尺寸卡片 14px，弹窗抽屉 24px，桌面端交互式手机视口容器 28px 并搭配 1px #CFDCEB 细描边与澄澈日光投影（0 24px 60px -22px rgba(15,23,42,0.14)）。"
---

# 快递物流与智能取件柜小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光云白画布** `#F7FAFD` — 小程序主滚动表面与通透日间内部背景
- **磨砂展示台底** `#E6EEF7` — 桌面端（>640px）居中交互式手机视口与右侧控制栏背后的外层日光磨砂展示台背景
- **纯白日光卡片** `#FFFFFF` — 智能取件码卡片、包裹列表行、运费计算器面板与门廊送达凭证弹窗
- **钴蓝速运主色** `#1D5BFF` — 主操作按钮、智能柜一键开锁按钮、实时地图高亮路线、底部激活标签与首屏主强调色
- **天空霜蓝浅底** `#EAF1FF` — 选中尺寸卡片、二维码凭证徽章与站点胶囊的柔和钴蓝底色
- **翡翠签收绿** `#0F9D6E` — 已开锁格口高亮、已送达标签、门廊核验印章与首屏辅助强调色
- **琥珀派送信号** `#D97706` — 派送中实时脉冲点、加急当日达徽标与取件存放提醒
- **深岩板墨黑** `#0F172A` — 主标题、大号 6 位等宽取件码及符合 WCAG AA 对比度的正文墨色
- **冷灰岩板次墨** `#52627A` — 寄件方信息、包裹尺寸重量、相对时间标签与辅助元信息
- **冰霜细线边框** `#DCE5F1` — 1px 建筑感卡片描边、智能柜矩阵分隔线与输入框边框

## 字体排版
- **展示标题与站点名称** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与正文文本** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **取件码、单号与运费数字** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：利落的 4px/8px 移动端栅格：屏幕左右内边距 16px，卡片纵向间距 12px，所有开锁按钮、筛选胶囊、滑块与底部导航项触控热区 >=44px，吸顶三标签底部导航栏上方预留 76px 滚动安全留白。桌面端（>640px）呈现居中平衡双栏日光展示台（max-w-5xl、gap-10、外边距 24px），左侧为 402px x min(820px, calc(100vh - 48px)) 交互式手机视口，右侧为 340px 场景与物流控制面板。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外部图片、地图瓦片或 CDN 请求。所有视觉元素均在 src/components/CourierArt.tsx 中由纯代码精密绘制的内联 SVG 组成：高亮当前格口门的建筑感智能取件柜阵列图、确定性 SVG 取件二维码与电子面单条形码、含河道/路网/枢纽节点/动态派送车的都市矢量物流地图、等轴测包裹箱体规格插图以及阳光洒落的门廊签收实景插画。

## 形状与圆角
- 圆角规范：包裹与取件柜卡片 20px，紧凑徽章与状态胶囊 9999px，输入框与包裹尺寸卡片 14px，弹窗抽屉 24px，桌面端交互式手机视口容器 28px 并搭配 1px #CFDCEB 细描边与澄澈日光投影（0 24px 60px -22px rgba(15,23,42,0.14)）。（规范档位：`full`）

## 动效语言
- 点击一键开柜触发 320ms 按钮弹性进度扫过效果，随后内联 SVG 智能柜矩阵中对应格口门以 420ms 动画弹开并亮起翡翠绿确认光晕。
- 当用户推进配送站点或切换追踪包裹时，实时矢量地图上的派送车标记沿 SVG 路径以 450ms ease-out 平滑滑行。
- 拖动重量滑块或微调长宽高尺寸时，运费估算器即时刷新总价与体积重拆解且零布局抖动。
- 门廊送达照片凭证弹窗在磨砂岩板遮罩上方以 240ms cubic-bezier(0.22, 1, 0.36, 1) 缩放淡入。
- 全局遵循 prefers-reduced-motion: reduce，自动降级为瞬时清晰切换与静态状态指示。

## 品牌语气
冷静、澄澈、准时且精密工程化——如同现代北欧交通导视系统与通透磨砂效率工具的融合。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/parcel-courier-locker-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
