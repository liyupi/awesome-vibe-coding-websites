---
name: "移动端实时体育比分悬浮胶囊"
name_en: "Mobile Live Sports Score Ticker Pill"
rounded: "full"
colors:
  obsidian_studio_void: "#090B10"
  precision_carbon_surface: "#11151E"
  machined_slate_well: "#171C28"
  anodized_precision_hairline: "#242B3B"
  electric_volt_pulse: "#C8FF2E"
  signal_cyan_counter: "#38BDF8"
  broadcast_live_crimson: "#FF4D6D"
  chalk_telemetry_ink: "#F5F7FB"
  brushed_graphite_meta: "#8B95A9"
typography:
  team_names_competition_badge_goal_banner_action_buttons_and_drawer_controls: { family: "Space Grotesk", weights: [500, 600, 700] }
  tabular_score_numerals_ticking_mm_ss_match_clock_possession_percentages_play_timestamps_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "光学居中的零干扰暗色展台构图（`min-h-screen w-full bg-[#090B10] flex items-center justify-center p-4 py-8 overflow-x-hidden`）。独立悬浮岛在紧凑胶囊（`w-[min(324px,calc(100vw-32px))]`，`px-4 py-3`）与展开态详卡（`w-[min(404px,calc(100vw-32px))]`，`p-5`）之间顺滑形变，四周保有舒展暗色留白，在 1440x900 桌面端与 390x844 移动端均无任何裁切，所有交互触控目标 >=44px。"
radius: "紧凑实时比分胶囊态采用 9999px 全胶囊圆角，形变为展开态赛事详卡时平滑过渡为 28px 精密圆角机身；内凹遥测面板 14px，状态胶囊与控球条 9999px，右下角浮动 Controls/Code 弹层 18px。"
---

# 移动端实时体育比分悬浮胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜展台深空** `#090B10` — 纯净统一、零多余元素的全视口暗色展台背景
- **精密碳素壳体** `#11151E` — 紧凑胶囊与展开态详卡共用的主悬浮岛机身表面
- **精加工石板槽** `#171C28` — 内凹比分格、赛况播报容器与克制操作胶囊底面
- **阳极精密细边** `#242B3B` — 利落 1px 结构岛边线、遥测分隔线与弹层描边
- **电光青柠脉动** `#C8FF2E` — 标志性电光金融科技主色，用于主队控球进度条、实时时钟高亮、进球庆祝冲击波环与主脉动交互
- **信号冰青对撞** `#38BDF8` — 客队控球对比段、客队徽章饰边与势头对比高亮
- **转播实时绯红** `#FF4D6D` — 呼吸闪烁的 LIVE 状态信标圆点与紧急赛况提示角标
- **粉笔遥测白** `#F5F7FB` — 高对比度等宽比分数字、球队代码与实时播报主文
- **拉丝石墨辅灰** `#8B95A9` — 次级球队全称、控球标注、射门计数与时间戳标记

## 字体排版
- **球队全称、赛事徽章、进球横幅、操作按钮与抽屉控件** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **等宽比分数字、走动 MM:SS 比赛时钟、控球百分比、赛况时间戳与 TSX 代码检视器** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的零干扰暗色展台构图（`min-h-screen w-full bg-[#090B10] flex items-center justify-center p-4 py-8 overflow-x-hidden`）。独立悬浮岛在紧凑胶囊（`w-[min(324px,calc(100vw-32px))]`，`px-4 py-3`）与展开态详卡（`w-[min(404px,calc(100vw-32px))]`，`p-5`）之间顺滑形变，四周保有舒展暗色留白，在 1440x900 桌面端与 390x844 移动端均无任何裁切，所有交互触控目标 >=44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密几何 SVG 队徽（[HOME_TEAM] 的锐角青柠盾形徽章与 [AWAY_TEAM] 的轨道青菱形徽章）、发光矢量控球进度条、lucide-react 细线图标及微遥测闪光指示，零外部图片与真实球队商标。

## 形状与圆角
- 圆角规范：紧凑实时比分胶囊态采用 9999px 全胶囊圆角，形变为展开态赛事详卡时平滑过渡为 28px 精密圆角机身；内凹遥测面板 14px，状态胶囊与控球条 9999px，右下角浮动 Controls/Code 弹层 18px。（规范档位：`full`）

## 动效语言
- 点击悬浮岛切换按钮或顶栏，容器宽度、高度与圆角（9999px <-> 28px）在 360ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑形变，展开态控球数据与赛况播报流以 60ms 错落微延迟淡入滑现。
- 实时比赛时钟以等宽 JetBrains Mono 每秒稳定递增（如 74:18 -> 74:19），转播实时绯红圆点以 1.8s 周期轻柔呼吸；用户可在 Controls 抽屉中暂停或恢复计时。
- 触发模拟进球/得分庆祝时，悬浮岛外缘在 900ms 内向外释放一圈电光青柠（#C8FF2E）冲击波轮廓，得分方等宽数字在 320ms 内带弹簧过冲向上翻滚，顶部亮起持续 2.4s 的内联庆祝横幅（「进球！· NVL 3–1」），控球率分条动态偏移，同时在赛况播报顶部滑入一条全新解说记录。
- 点击播报条目或伴随实时推进，最新赛况事件将以利落的电光青柠左饰条与轻柔脉动高亮聚焦。
- 所有冲击波、呼吸圆点、数字翻滚与形变过渡均遵循 prefers-reduced-motion: reduce，降级为利落即时的状态刷新。

## 品牌语气
精密暗色 SaaS 融合电光青柠金融科技遥测美学：利落的 1px 碳素倒角、高能酸青柠亮色点缀、等宽转播级清晰度与富有弹性的物理形变触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-live-sports-score-ticker-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
