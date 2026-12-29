---
name: "地铁城轨通勤乘车码小程序"
name_en: "Metro Rail Commuter Pass Mini-App"
rounded: "full"
colors:
  alpine_rail_porcelain: "#F3F5F7"
  frosted_ceramic_white: "#FFFFFF"
  swiss_signal_ink: "#11161D"
  platform_slate: "#586575"
  signal_vermilion: "#E5322D"
  harbor_cobalt: "#175CD3"
  ring_emerald: "#0E9F6E"
  peak_amber: "#D97706"
typography:
  swiss_station_signage_screen_titles_line_badges_and_pass_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  route_instructions_transfer_steps_pass_settings_and_trip_summaries: { family: "Inter", weights: [400, 500, 600] }
  live_next_train_countdowns_platform_numbers_car_load_percentages_pass_balance_and_fare_cap_savings: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 移动视口严格遵循 4px 瑞士排版栅格：16px 左右页边距、10px–12px 卡片间距、14px 卡片内边距、利落 1px 结构分隔线，每个车站胶囊、班次卡片、地图节点、屏幕增亮开关与底部导航标签均保证不小于 44px 触控热区。桌面端（>640px）保留 36px 舒展边距，居中并排呈现 410px 同步轨交总览侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。"
radius: "磨砂到站卡片与换乘方案卡 16px，6 节车厢拥挤度模块与快捷充值芯片 12px，线路徽标、倒计时胶囊与方向切换开关全胶囊圆角 9999px，数字 NFC/QR 乘车卡 20px，桌面建筑感移动视口壳层外圆角 36px。"
---

# 地铁城轨通勤乘车码小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阿尔卑斯轨瓷** `#F3F5F7` — 移动端磨砂日光主画布与瑞士建筑感桌面展示底色
- **磨砂瓷白** `#FFFFFF` — 半透明日光磨砂时刻表卡片、拓扑图画框与高亮闸机乘车码底板
- **瑞士信号墨** `#11161D` — 主标题、站点名称、等宽倒计时数字与高对比度正文墨色
- **站台板岩灰** `#586575` — 次级站台编号、发车间隔、换乘步行提示与未激活底栏标签
- **信号朱红** `#E5322D` — M1 港湾红线识别色、高拥挤车厢警示、实时发车脉冲与瑞士平面点缀色
- **港湾钴蓝** `#175CD3` — M2 市域快轨蓝线识别色、主交互按钮与选中站点高亮色
- **环线翠绿** `#0E9F6E` — M3 环城绿线识别色、空座宽敞车厢、准点运行指示灯与封顶省钱进度条
- **高峰琥珀** `#D97706` — 中度拥挤车厢条、换乘步行提示胶囊与高峰间隔标识

## 字体排版
- **瑞士站台导向标识、页面标题、线路徽章与乘车卡品牌字标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **乘车指引、换乘步骤、卡片设置与行程摘要** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **下班车实时倒计时、站台号、车厢载客率、卡内余额与封顶省钱额** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动视口严格遵循 4px 瑞士排版栅格：16px 左右页边距、10px–12px 卡片间距、14px 卡片内边距、利落 1px 结构分隔线，每个车站胶囊、班次卡片、地图节点、屏幕增亮开关与底部导航标签均保证不小于 44px 触控热区。桌面端（>640px）保留 36px 舒展边距，居中并排呈现 410px 同步轨交总览侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的瑞士几何矢量 SVG 图形与 Lucide 图标，零外部图片加载。包含极简圆形脉动轨道 [BRAND] 徽标、带分色载客条与扶梯标记的 6 节车厢编组拥挤度 SVG 示意图、含 10 个可点击站点与双环换乘枢纽的 3 线八角几何 SVG 地铁拓扑图、带动态 NFC 信号弧的确定性高对比 SVG 闸机二维码矩阵，以及简洁瑞士风格 SVG 工作日通勤柱状图。

## 形状与圆角
- 圆角规范：磨砂到站卡片与换乘方案卡 16px，6 节车厢拥挤度模块与快捷充值芯片 12px，线路徽标、倒计时胶囊与方向切换开关全胶囊圆角 9999px，数字 NFC/QR 乘车卡 20px，桌面建筑感移动视口壳层外圆角 36px。（规范档位：`full`）

## 动效语言
- 下班车倒计时胶囊以等宽 tabular-nums JetBrains Mono 每秒平滑递减，列车距到站不足 60 秒时触发细腻信号朱红脉冲提示。
- 选中任意班次卡片时，6 节车厢拥挤度示意图以 200ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑展开并动态刷新各节载客条。
- 在交互式 SVG 地铁线路图上依次点选起点站与终点站时，几何轨交区段在 260ms 内沿路径高亮描边。
- 开启「闸机屏幕增亮」时，乘车码卡片在 220ms 内平滑切入纯白高亮度防眩光扫码态；点击模拟刷闸则弹出翠绿通行涟漪。
- 全部秒级跳动、NFC 波纹脉冲与路径过渡均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
瑞士轨交精密感、清透磨砂日光质感、冷静建筑秩序、锋利清晰的排版层级，移动中依然一目了然。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/metro-rail-commuter-pass-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
