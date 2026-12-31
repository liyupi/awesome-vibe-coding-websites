---
name: "室内高尔夫模拟器打位预订小程序"
name_en: "Indoor Golf Simulator Bay Mini-App"
rounded: "full"
colors:
  clubhouse_obsidian: "#090C0A"
  charcoal_lounge_surface: "#111613"
  smoked_slate_card: "#18201B"
  fairway_emerald: "#1F9D67"
  brushed_champagne_brass: "#CFA86A"
  chalk_ivory_ink: "#F2F0E8"
  muted_limestone_ink: "#97A098"
  crimson_hazard: "#D95B5B"
  architectural_hairline: "#232C26"
typography:
  architectural_clubhouse_headings_club_wordmark_course_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  navigation_labels_booking_controls_filters_hospitality_menu_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  carry_yardage_ball_speed_rpm_spin_time_slots_prices_bay_door_pins: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "三断点移动优先响应式外壳：移动端 16px 外边距、12px 卡片间距、底部 88px 避让固定底栏；平板端（>=768px）切换为 212px 左侧导航栏与 24px 内边距；桌面端（>=1200px）展开为三列指挥台（248px 左侧导航 + 最大 960px 中央主舞台 + 348px 固定右侧实时预订面板），垂直节奏 24px。"
radius: "克制建筑几何：平面图与遥测主容器 14px，打位卡与时段按钮 10px，KPI 遥测读数块 8px，状态徽章与筛选胶囊 999px 全圆角。"
---

# 室内高尔夫模拟器打位预订小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **会所黑曜石** `#090C0A` — 带深邃墨绿建筑底调的全视口主背景画布
- **炭黑酒廊面** `#111613` — 抬升功能面板、导航栏、底栏与 SVG 平面制图框架底面
- **烟熏石板卡** `#18201B` — 时段单元格、球场卡片、球杆选择胶囊与 KPI 遥测读数块
- **果岭翡翠绿** `#1F9D67` — 光学雷达标志强调色，用于空闲打位、90% 散布椭圆、飞行弹道与在线状态
- **拉丝香槟黄铜** `#CFA86A` — 奢雅会所金属色，用于 VIP 包厢打位、选中态、平均落点准星与主操作按钮
- **粉笔象牙白** `#F2F0E8` — 主标题、遥测核心数值、激活导航文字及高对比度通行证文案
- **哑光石灰灰** `#97A098` — 次级打位尺寸、球场码数与图表坐标标签，在深底满足 >= 6.8:1 对比度
- **绯红障碍警示** `#D95B5B` — 平面图已占用打位提醒、高峰需求徽章与偏航落点标记
- **建筑细框线** `#232C26` — 利落 1px 结构分隔线、蓝图打位隔墙、雷达距离环与卡片边框

## 字体排版
- **建筑感会所标题、俱乐部字标与球场名称** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **导航标签、预订控件、筛选器与酒廊餐饮文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **飞行码数、球速、倒旋转速、时段、价格与门禁密码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：三断点移动优先响应式外壳：移动端 16px 外边距、12px 卡片间距、底部 88px 避让固定底栏；平板端（>=768px）切换为 212px 左侧导航栏与 24px 内边距；桌面端（>=1200px）展开为三列指挥台（248px 左侧导航 + 最大 960px 中央主舞台 + 348px 固定右侧实时预订面板），垂直节奏 24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 暗黑奢雅程序化 SVG 视觉体系：建筑俯视会所打位平面图（6 座打位、酒廊吧台、推杆区、击球垫与状态灯光）、6 座虚拟冠军球场等高线球洞图、双联动挥杆遥测图表（俯视散布雷达 + 侧视抛物线弹道）、极简黄铜俱乐部徽章及确定性矢量 SVG 二维码矩阵，零第三方摄影图。

## 形状与圆角
- 圆角规范：克制建筑几何：平面图与遥测主容器 14px，打位卡与时段按钮 10px，KPI 遥测读数块 8px，状态徽章与筛选胶囊 999px 全圆角。（规范档位：`full`）

## 动效语言
- 打位图块、时段格与球杆胶囊提供精准按压阻尼（scale 0.98，160ms cubic-bezier(0.22, 1, 0.36, 1) 回位）。
- 切换球杆或模拟击球时落点散布椭圆平滑形变（260ms ease-out），同步重算平均飞行准星与侧视弹道弧线。
- 建筑平面图 SVG 上当前选中打位呈现柔和翡翠绿雷达脉冲光环（prefers-reduced-motion 下为静态清晰描边）。
- 四大核心路由切换采用 180ms 轻柔上浮淡入（10px translateY）；所有区块首帧立即可见，零 opacity-0 滚动陷阱。
- 完整遵循 @media (prefers-reduced-motion: reduce)，关闭脉冲与弹道拖尾并切换为即时精准绘图。

## 品牌语气
暗黑建筑奢感与克制精准——将私密俱乐部款待质感与利落的发射监测仪工程数据融为一体，零喧闹运动酒吧风，零任何真实高尔夫商业品牌。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/indoor-golf-simulator-bay-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
