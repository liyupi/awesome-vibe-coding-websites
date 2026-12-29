---
name: "机场贵宾厅与快速通道小程序"
name_en: "Airport Lounge FastTrack Pass Mini-App"
rounded: "full"
colors:
  tarmac_obsidian: "#080A0E"
  smoked_lounge_slate: "#11151C"
  concourse_recessed_well: "#181E28"
  brushed_champagne_gold: "#D8B774"
  burnished_brass_foil: "#A68344"
  runway_clearance_emerald: "#22C55E"
  boarding_call_amber: "#F59E0B"
  alabaster_ivory_ink: "#F5F2EB"
  slate_telemetry_ink: "#94A0B2"
  precision_hairline: "#242C3A"
typography:
  editorial_display_lounge_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_body_amenity_pills: { family: "Inter", weights: [400, 500, 600] }
  gate_codes_walk_times_occupancy_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端遵循克制杂志节奏，水平留白 16px、卡片间距 14px、触控目标 >=44px、底部黑曜导航栏高 68px。>640px 桌面端居中排布双栏奢雅展台（max-w-1160px，栏间距 48px），在 1440x900 视口内从容呈现 396px x 812px 移动端框体与 420px 场景控制台。"
radius: "利落定制几何：贵宾厅卡与金属会员卡 18px、套房隔间与安检通道卡 12px、设施胶囊与步行徽章 9999px、无品牌建筑桌面展示框 36px。"
---

# 机场贵宾厅与快速通道小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **停机坪黑曜** `#080A0E` — 移动端主画布与深邃航空展台背景
- **烟熏休息室岩灰** `#11151C` — 抬升贵宾厅卡片、套房面板与桌面场景控制台
- **连廊凹槽深灰** `#181E28` — 设施筛选胶囊、航站楼平面画布与上座率轨道底色
- **拉丝香槟金** `#D8B774` — 杂志级奢雅主强调色、金属卡箔光泽与激活焦点
- **锻磨黄铜箔** `#A68344` — 温润金属渐变辅色、蚀刻细纹与等级徽标
- **跑道畅行翠绿** `#22C55E` — 静谧低负载状态、快速安检开启标识与套房空闲圆点
- **登机提醒琥珀** `#F59E0B` — 中等上座率警示、登机脉冲与排队等待标签
- **象牙雪花白** `#F5F2EB` — 杂志衬线展示标题、贵宾厅名与高对比核心数值
- **遥测石板灰** `#94A0B2` — 连廊指引文字、次级设施说明与时长单位
- **精密细描边** `#242C3A` — 清晰 1px 结构边框、分隔细线与桌面视口框边缘

## 字体排版
- **杂志展示标题与贵宾厅名称** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **界面正文与设施胶囊** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **登机口代码、步行时长与上座率遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端遵循克制杂志节奏，水平留白 16px、卡片间距 14px、触控目标 >=44px、底部黑曜导航栏高 68px。>640px 桌面端居中排布双栏奢雅展台（max-w-1160px，栏间距 48px），在 1440x900 视口内从容呈现 396px x 812px 移动端框体与 420px 场景控制台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制视觉且零外部请求：标注各贵宾厅位置与通往 [BOARDING_GATE] 步行路线的建筑级矢量 SVG 航站楼连廊图、6 间淋浴套房与静音睡眠舱 SVG 平面图、快速安检排队趋势 SVG 迷你折线图、蚀刻几何细纹金属卡 SVG 底纹、确定性光学 SVG 二维码与 Lucide 图标。

## 形状与圆角
- 圆角规范：利落定制几何：贵宾厅卡与金属会员卡 18px、套房隔间与安检通道卡 12px、设施胶囊与步行徽章 9999px、无品牌建筑桌面展示框 36px。（规范档位：`full`）

## 动效语言
- 贵宾厅详情抽屉、淋浴套房确认单与全屏扫码核销层采用 240ms cubic-bezier(0.22, 1, 0.36, 1) 上滑动画
- 悬停、轻点或切换流光开关时，细腻香槟金属反光平滑扫过拉丝金属入场卡表面
- 切换不同航站楼贵宾厅时，SVG 上座率分段进度条平滑伸缩并驱动虚线登机步行路线扫光
- 模拟礼宾扫码核销时，香槟金激光扫描线水平扫过光学级二维码框

## 品牌语气
克制、静谧、从容且富于建筑秩序感——如同融合瑞士精密仪表清晰度的受邀制国际出发静谧圣殿。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/airport-lounge-fasttrack-pass-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
