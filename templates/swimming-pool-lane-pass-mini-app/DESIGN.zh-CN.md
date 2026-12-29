---
name: "泳池泳道预约与次卡小程序"
name_en: "Swimming Pool Lane & Pass Mini-App"
rounded: "full"
colors:
  glacial_pool_mist: "#EEF6FA"
  frosted_mineral_glass: "#FFFFFF"
  tonal_lagoon_wash: "#D9F0FA"
  deep_abyss_navy: "#0D2538"
  harbor_slate: "#4D6B7E"
  cerulean_lane_blue: "#0284C7"
  sunlit_reef_teal: "#0D9488"
  buoy_coral: "#E85D4A"
typography:
  screen_titles_lane_pace_headers_weekly_distance_hero_figure_and_pass_header: { family: "Outfit", weights: [500, 600, 700] }
  lane_etiquette_notes_booking_descriptions_locker_details_and_navigation_tabs: { family: "Inter", weights: [400, 500, 600] }
  water_temperature_27_5_c_ph_7_4_100m_swim_pace_lap_counts_slot_times_and_locker_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动外壳内采用利落清晰的 4px 运动网格：左右边距 16px，卡片垂直间距 12px，磨砂卡片内边距 14px，所有泳道点击条、配速筛选芯片、时段卡片、打孔按钮与底栏热区均 >=44px。桌面端（>640px）保留 40px 舞台留白，将 410px 同步总览侧栏与 390px 极简移动展台以 52px 间距居中并排。"
radius: "8 泳道实时图解卡、10 次卡与二维码凭证卡 22px，场次预约卡与游泳日志卡 16px，水质遥测胶囊、配速筛选芯片与次卡打孔圆章 9999px，桌面建筑风移动外壳圆角 36px。"
---

# 泳池泳道预约与次卡小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冰川池雾** `#EEF6FA` — 移动外壳与桌面展台的磨砂日光水景主底色
- **磨砂矿晶玻璃** `#FFFFFF` — 半透明悬浮泳池信息卡、水质遥测条、次卡面板与底部导航（86-96% 不透明度）
- **泻湖轻蓝晕染** `#D9F0FA` — 富有表现力的色调底面，用于泳池池体背景、选中泳道高亮与核心数据徽章
- **深渊藏蓝** `#0D2538` — 主视图标题、泳道编号、水温遥测数值与 WCAG AA 高对比度正文墨色
- **港湾青灰** `#4D6B7E` — 次级泳道礼仪说明、更衣柜区位标签、场次时长与未选中导航图标
- **蔚蓝泳道** `#0284C7` — 核心主操作按钮、中/快速道激活胶囊、已打卡水波印章与周目标圆环
- **晴礁碧青** `#0D9488` — 慢速空闲泳道标识、99% 水质清澈徽章、UV 净化提示与已预约确认态
- **浮标珊瑚红** `#E85D4A` — 高峰高占用泳道预警徽章与满员标识

## 字体排版
- **页面标题、泳道配速分档抬头、周游程主数字与凭证卡标题** — Outfit（OFL），字重 500/600/700。请自托管字体文件。
- **泳道礼仪提示、预约说明、更衣柜指引与导航标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **27.5°C 水温、pH 7.4、/100m 游泳配速、往返趟数、预约时段与柜号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动外壳内采用利落清晰的 4px 运动网格：左右边距 16px，卡片垂直间距 12px，磨砂卡片内边距 14px，所有泳道点击条、配速筛选芯片、时段卡片、打孔按钮与底栏热区均 >=44px。桌面端（>640px）保留 40px 舞台留白，将 410px 同步总览侧栏与 390px 极简移动展台以 52px 间距居中并排。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创纯代码绘制的清透水系 SVG 矢量艺术与 Lucide 图标，零外部图片请求。包含 [BRAND] 水波泳道几何 SVG 徽标、精细交互式 8 泳道 50m 标准池 SVG 占用图解（含蓝色渐变水道、浮标分道线、逆时针绕行箭头与实时泳者点位）、SVG 周游程进度环、7 场次 SVG 距离柱状图、10 枚圆形水波打卡印章，以及锐利几何 SVG 闸机与更衣柜二维码。

## 形状与圆角
- 圆角规范：8 泳道实时图解卡、10 次卡与二维码凭证卡 22px，场次预约卡与游泳日志卡 16px，水质遥测胶囊、配速筛选芯片与次卡打孔圆章 9999px，桌面建筑风移动外壳圆角 36px。（规范档位：`full`）

## 动效语言
- 点击 SVG 泳池中任意 1–8 号泳道时，蔚蓝水道边缘泛起高亮光晕，并在 220ms ease-out 内平滑更新下方选中泳道详情卡。
- SVG 泳道内柔和的水波高光线缓慢水平漂移，开启 prefers-reduced-motion: reduce 时自动静止。
- 在 10 次卡上核销打卡时，新盖下的蔚蓝水波印章触发 240ms 清脆弹簧落印动效。
- 保存新游泳记录时，SVG 周游程进度环与 7 场柱状图在 260ms 内平滑动画更新。
- 底部标签激活胶囊在 220ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑滑动，视图切换 160ms 淡入。

## 品牌语气
通透、日光感、充满运动节奏、沉静清晰——宛如清晨踏入波光粼粼的恒温室内泳池。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swimming-pool-lane-pass-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
