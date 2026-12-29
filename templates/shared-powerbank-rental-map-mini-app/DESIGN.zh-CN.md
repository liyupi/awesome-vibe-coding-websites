---
name: "共享充电宝租借地图小程序"
name_en: "Shared Powerbank Rental Map Mini-App"
rounded: "full"
colors:
  porcelain_daylight_mist: "#F4F7F6"
  frosted_alabaster_glass: "#FFFFFF"
  tonal_sage_well: "#E7EFEA"
  volt_charge_emerald: "#00B87C"
  deep_forest_ink: "#0E1B16"
  slate_mineral_ink: "#556760"
  kinetic_citrus_amber: "#F59E0B"
  transit_beacon_blue: "#2563EB"
  daylight_hairline: "#D6E1DC"
typography:
  display_headers_kiosk_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_copy_touch_controls: { family: "Inter", weights: [400, 500, 600] }
  timers_slot_counters_fare_meters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端采用轻盈原生间距，悬浮卡片边距 14px、卡片垂直间距 12px、触控目标 >=44px、底部磨砂标签栏高 68px。>640px 桌面端居中呈现双栏日光展台（max-w-1160px，栏间距 48px），在 1440x900 视口内完整平衡 396px x 812px 移动端框体与 420px 场景控制台。"
radius: "柔和色阶几何语言：磨砂网点抽屉与解锁弹窗 22px、网点详情卡与钱包卡 16px、地图筛选胶囊与槽位徽章 9999px、无品牌桌面展示框 36px。"
---

# 共享充电宝租借地图小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白日光雾** `#F4F7F6` — 移动端主画布与通透矢量街区地图底色
- **磨砂雪花玻璃** `#FFFFFF` — 半透明悬浮顶栏、底部抽屉与网点详情卡片
- **浅青色阶槽** `#E7EFEA` — 地图公园绿地、机柜电池槽凹腔与未选中筛选胶囊
- **疾电翡翠绿** `#00B87C` — 主操作按钮、满电指示灯与解锁弹出高亮状态
- **深林墨黑** `#0E1B16` — 高对比度标题、等宽计数数字与深色阳极机柜机身
- **岩灰矿物墨** `#556760` — 次级说明文字、街区路名、步行距离与计费备注
- **活力柑橘琥珀** `#F59E0B` — 65W 快充徽章、低余量槽位提示与优先归还高亮
- **通勤信标蓝** `#2563EB` — 用户实时定位点、虚线步行导航路径与选中聚焦环
- **日光细描边** `#D6E1DC` — 清晰 1px 色阶边框、分割线与建筑视口框接缝

## 字体排版
- **展示标题与网点名称** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **正文与触控交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **计时器、槽位计数与费用表** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端采用轻盈原生间距，悬浮卡片边距 14px、卡片垂直间距 12px、触控目标 >=44px、底部磨砂标签栏高 68px。>640px 桌面端居中呈现双栏日光展台（max-w-1160px，栏间距 48px），在 1440x900 视口内完整平衡 396px x 812px 移动端框体与 420px 场景控制台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制视觉且零外部请求：多层矢量 SVG 城市街区与滨江地图（含可点击机柜定位钉与动态步行路线）、带发光电量条与弹舱动画的 8 槽位充电柜正视图 SVG、确定性几何 SVG 二维码矩阵、环形电量遥测仪与 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：柔和色阶几何语言：磨砂网点抽屉与解锁弹窗 22px、网点详情卡与钱包卡 16px、地图筛选胶囊与槽位徽章 9999px、无品牌桌面展示框 36px。（规范档位：`full`）

## 动效语言
- 网点详情抽屉、扫码解锁弹窗与归还确认面板采用 220ms cubic-bezier(0.22, 1, 0.36, 1) 弹性上滑
- SVG 充电宝机柜弹舱序列动效（650ms 锁扣 LED 扫光，随后 520ms 电池块自 04 号槽位平滑向上弹出）
- 用户定位蓝点持续 2.2s 径向扩散脉冲，通往所选网点的步行路径呈现柔和 dash-offset 流动
- 网点坐标钉、筛选胶囊与底部导航标签具备干脆的 150ms 轻按缩放反馈（active:scale-[0.97]）

## 品牌语气
清爽、通透、富于触感、可信且即时响应——如同专为单手拇指操作打造的高精度日光城市通勤工具。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/shared-powerbank-rental-map-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
