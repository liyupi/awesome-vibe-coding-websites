---
name: "智慧停车与反向寻车小程序"
name_en: "Smart Parking Garage Finder Mini-App"
rounded: "full"
colors:
  daylight_mist: "#F1F5F9"
  frosted_glass_white: "#FFFFFF"
  cool_cloud_track: "#E8EFF7"
  nordic_signal_blue: "#1D63ED"
  ev_charger_emerald: "#10B981"
  validation_amber: "#D97706"
  architectural_slate: "#0F172A"
  muted_wayfinding_steel: "#475569"
  ice_hairline: "#D8E2EE"
typography:
  wayfinding_headings_floor_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_labels_coupons_sheet_controls: { family: "Inter", weights: [400, 500, 600] }
  license_plates_bay_ids_timers_fees: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端采用舒展宁静的工作台间距，左右 16px 内边距、卡片纵间距 12px、全部楼层切换/车位点击/优惠券开关热区 >=44px、底部固定 68px 雾玻导航栏。>640px 桌面端采用居中双栏建筑感展示台（max-w-1160px，48px 栏间距），在 1440x900 首屏内清晰并置 396px x 812px 无品牌移动视口与 420px 场景控制台。"
radius: "利落清透几何体系：矢量车库地图卡与底部抽屉 18px、停车券行与电梯起点胶囊 12px、楼层切换与状态徽标 9999px、桌面端无品牌视口外壳 36px。"
---

# 智慧停车与反向寻车小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光雾灰** `#F1F5F9` — 移动端主画布与宁静雾感日光背景色
- **霜玻纯白** `#FFFFFF` — 抬升态车库地图卡、计费面板与上滑离场抽屉表面
- **冷云行道** `#E8EFF7` — 车库行车通道、分段切换槽底色与凹陷立柱标签
- **北欧导视蓝** `#1D63ED` — 核心寻车强调色，用于步行导航路径、当前楼层胶囊与一键缴费按钮
- **充能翡翠绿** `#10B981` — 空闲车位、新能源快充车位与道闸无感放行就绪状态
- **核销琥珀橙** `#D97706` — 已停车辆高亮环、商户停车券抵扣芯片与离场倒计时提示
- **建筑深岩** `#0F172A` — 高对比度标题、车牌号排印与应付金额数字
- **柔钢导视灰** `#475569` — 次级步行距离指标、车位坐标与小票说明
- **冰感细边** `#D8E2EE` — 1px 雾玻描边、车位分隔线与桌面视口无品牌边框

## 字体排版
- **导视标题与楼层标识** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **正文标签、优惠券与抽屉控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **车牌号、车位编号、计时器与费用** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端采用舒展宁静的工作台间距，左右 16px 内边距、卡片纵间距 12px、全部楼层切换/车位点击/优惠券开关热区 >=44px、底部固定 68px 雾玻导航栏。>640px 桌面端采用居中双栏建筑感展示台（max-w-1160px，48px 栏间距），在 1440x900 首屏内清晰并置 396px x 812px 无品牌移动视口与 420px 场景控制台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制，零外部图片请求：B1 与 B2 地下车库建筑矢量平面图 SVG（含行车道、分区色标 A/B/C/D 立柱、电梯与扶梯核心筒、可点选空闲/已占/新能源车位、动态虚线步行路线）、原创圆角 P 声呐几何品牌徽标 SVG、确定性道闸备用核销码 SVG 以及 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：利落清透几何体系：矢量车库地图卡与底部抽屉 18px、停车券行与电梯起点胶囊 12px、楼层切换与状态徽标 9999px、桌面端无品牌视口外壳 36px。（规范档位：`full`）

## 动效语言
- SVG stroke-dashoffset 步行路线虚线从所选电梯节点持续流畅流向停放立柱（在 prefers-reduced-motion 下优雅静止）
- B1 / B2 楼层标签、电梯起点选择与底部导航栏使用 180ms cubic-bezier(0.22, 1, 0.36, 1) 平滑滑动指示条
- 触发一键离场缴费或添加车牌时，呈现 240ms 雾玻底部抽屉上滑与半透岩灰遮罩
- 点击「闪亮车位信标」时，已停车辆标记向外泛起柔和同心雷达波纹

## 品牌语气
宁静工作台质感、雾感日光通透度、建筑级清晰导视且零压迫感——把易焦虑的地下车库寻车与缴费化作轻松直观的视觉动线。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/smart-parking-garage-finder-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
