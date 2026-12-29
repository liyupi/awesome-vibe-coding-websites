---
name: "乐队排练房预约小程序"
name_en: "Music Rehearsal Room Book Mini-App"
rounded: "full"
colors:
  soundproof_tolex_black: "#0E0F12"
  rack_faceplate_charcoal: "#181A20"
  recessed_switch_well: "#23262F"
  knurled_steel_rim: "#343946"
  studio_silkscreen_white: "#F3F1EC"
  console_graphite: "#9A9EA8"
  vacuum_tube_orange: "#FF7A1A"
  vu_phosphor_green: "#38D39F"
  patch_bay_red: "#E63946"
  brushed_brass: "#D4A359"
typography:
  studio_wordmark_room_tier_headings_rack_unit_labels_and_primary_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  backline_equipment_specs_acoustic_details_load_in_guidance_and_helper_notes: { family: "Inter", weights: [400, 500, 600] }
  hourly_slot_matrix_cells_wattages_stc_decibels_rental_prices_and_6_digit_door_pin: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 视口内遵循利落的 4px 工业机架栅格：16px 左右屏幕边距、12px 纵向模块间距、14px 面板内边距，且每个房型选择卡、时段矩阵格、设备拨动开关、门禁按键与底部导航栏均确保不小于 44px 触控热区。桌面端（>640px）保留 40px 舒展展示留白，居中排布 410px 同步控制台总览侧栏与 390px 极简深色建筑感移动视口壳层，两者间距 52px。"
radius: "主拉丝机架房型卡与智能门锁模块 18px，1U 设备加租条与键盘按键 12px，房型筛选胶囊、STC 隔音标签与 LED 徽章全胶囊圆角 9999px，设备详情抽屉顶部圆角 22px，桌面建筑感移动视口展示壳层外圆角 34px。"
---

# 乐队排练房预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **隔音荔枝纹黑** `#0E0F12` — 移动壳层与桌面机架舞台的深沉吸音暗黑主底色
- **机架拉丝炭灰** `#181A20` — 触感倒角房型卡片、1U 设备加租模块与智能门锁键盘外壳底色
- **凹陷拨片槽** `#23262F` — 按下态拨动开关凹槽、已约时段格与门禁按键内凹背景
- **滚花精钢边框** `#343946` — 锐利 1px 硬件面板接缝边线、机架螺丝点缀与排班矩阵细线
- **机台丝印暖白** `#F3F1EC` — 高对比暖调丝印主标题、房型名称、门禁密码数字与 WCAG AAA 正文色
- **控台石墨灰** `#9A9EA8` — 次级鼓组/音箱功率参数、声学隔音等级与未激活底部标签文字
- **电子管暖橙** `#FF7A1A` — 主预约按钮、选中房型 LED 辉光、激活时段格与暖管功放指示色
- **VU 荧光翠绿** `#38D39F` — 空闲时段 LED、STC-64 隔音徽章、设备开启指示灯与门锁解锁状态色
- **跳线盘赤红** `#E63946` — 已约时段指示灯、音效静音 LED 与高功率 PA 预警强调色
- **拉丝黄铜金** `#D4A359` — 电子管胆机参数点缀、旗舰展演厅饰边与旋钮刻度标记

## 字体排版
- **排练室字标、房型标题、机架模块铭牌与主操作按钮** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **乐器设备配置、声学隔音细节、进场须知与辅助说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **小时排班矩阵格、功率瓦数、STC 分贝值、租赁单价与 6 位门禁密码** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循利落的 4px 工业机架栅格：16px 左右屏幕边距、12px 纵向模块间距、14px 面板内边距，且每个房型选择卡、时段矩阵格、设备拨动开关、门禁按键与底部导航栏均确保不小于 44px 触控热区。桌面端（>640px）保留 40px 舒展展示留白，居中排布 410px 同步控制台总览侧栏与 390px 极简深色建筑感移动视口壳层，两者间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的触感深色工业 SVG 图形与 Lucide 图标，零外部图片加载。包含为 [BRAND] 定制的发光电子管声波徽标、随房型实时变化的交互式俯视 SVG 隔音排练室声学平面图（含墙角低频陷阱、鼓台、双电子管分体箱、返听音箱与调音机柜）、6 款利落极简 SVG 排练设备小插画（效果器盘、动圈麦、手工镲片、8 轨录机、DI 盒与监听耳机），以及背光硬件智能门锁键盘模块。

## 形状与圆角
- 圆角规范：主拉丝机架房型卡与智能门锁模块 18px，1U 设备加租条与键盘按键 12px，房型筛选胶囊、STC 隔音标签与 LED 徽章全胶囊圆角 9999px，设备详情抽屉顶部圆角 22px，桌面建筑感移动视口展示壳层外圆角 34px。（规范档位：`full`）

## 动效语言
- 点选房型档位时，其电子管暖橙电源 LED 在 160ms 内点亮，顶部俯视 SVG 排练室声学平面图与设备摆位在 240ms 内平滑切换。
- 点击小时排班矩阵格具备 100ms 干脆机械压感回弹，并以发光电子管暖橙连片高亮连续预约区间。
- 拨动任意 1U 设备租赁开关时，实体拨片在 160ms 内滑向开启位、点亮 VU 荧光翠绿状态灯并即时刷新设备小计。
- 点击揭晓 6 位智能门禁密码时，硬件防窥快门在 220ms 内顺滑拉开；在互动键盘输入密码解锁时，状态灯带瞬间闪亮 VU 荧光翠绿「门锁已开启」。
- 全部 LED 脉动、快门扫动与机械按压反馈严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
触感深色工业音频机架、暖光电子管琥珀指示灯、拉丝硬件面板精度与夜间弱光下的无阻力清晰可读性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/music-rehearsal-room-book-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
