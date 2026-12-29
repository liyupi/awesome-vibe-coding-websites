---
name: "智能睡眠周期与鼾声闹钟应用"
name_en: "Mobile Sleep Snore Cycle Alarm App"
rounded: "full"
colors:
  midnight_indigo_void: "#070913"
  frosted_nocturne_glass: "#111629"
  deep_sleep_well: "#192038"
  twilight_periwinkle: "#818CF8"
  dawn_sunrise_amber: "#FBBF24"
  restorative_deep_teal: "#2DD4BF"
  coral_snore_pulse: "#FB7185"
  moonlit_ivory_ink: "#F1F5FD"
  dusk_mist_ink: "#94A3C4"
  glass_rim_hairline: "#283354"
typography:
  display_titles_sleep_insights: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_copy_mixer_controls: { family: "Inter", weights: [400, 500, 600] }
  clock_numerals_cycles_decibel_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端遵循舒缓夜间间距，水平留白 16px、玻璃卡片纵向间距 14px、触控目标 >=44px、磨砂底栏高 68px。>640px 桌面端居中呈现双栏夜幕玻璃展台（max-w-1160px，栏间距 48px），在 1440x900 视口内平衡放置 396px x 812px 移动端框体与 420px 场景控制台。"
radius: "柔和微光玻璃几何：圆弧表盘舞台与核心玻璃卡 24px、混音通道与分期图面板 16px、周期胶囊与滑块圆柄 9999px、无品牌桌面展台视口 36px。"
---

# 智能睡眠周期与鼾声闹钟应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜靛蓝虚空** `#070913` — 移动端主画布与深邃夜间展台背景
- **磨砂夜幕玻璃** `#111629` — 半透明玻璃卡片、圆弧表盘容器、底部抽屉与桌面演示面板
- **深眠凹槽靛灰** `#192038` — 滑块轨道、未选中胶囊与分期图底带
- **暮光长春花紫** `#818CF8` — 睡眠时长圆弧渐变、REM 分期高亮与激活导航焦点
- **晨曦日出琥珀** `#FBBF24` — 日出唤醒窗口弧段、唤醒把手微光与破晓预览光晕
- **修复深眠青碧** `#2DD4BF` — 深度睡眠柱条、睡眠效率环与呼吸引导光晕
- **鼾声珊瑚脉冲** `#FB7185` — 分期图上的鼾声声学事件定位钉与峰值分贝徽章
- **月光象牙白** `#F1F5FD` — 高对比度昼夜钟表数字、展示标题与主标签
- **暮雾石板灰** `#94A3C4` — 次级说明文案、周期副标与分贝遥测注释
- **玻璃微光细边** `#283354` — 清晰 1px 玻璃卡片高亮边缘与建筑视口框轮廓

## 字体排版
- **展示标题与睡眠洞察** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **正文与混音控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **时钟数字、周期计数与分贝遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端遵循舒缓夜间间距，水平留白 16px、玻璃卡片纵向间距 14px、触控目标 >=44px、磨砂底栏高 68px。>640px 桌面端居中呈现双栏夜幕玻璃展台（max-w-1160px，栏间距 48px），在 1440x900 视口内平衡放置 396px x 812px 移动端框体与 420px 场景控制台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制视觉且零外部请求：带 90 分钟周期刻度的交互式 24 小时 SVG 圆形睡眠弧度滑块、实时 HTML5 Canvas 声景极光波形仪、含鼾声分贝定位钉与波形条的四阶 SVG 睡眠分期图、4-7-8 呼吸节拍 SVG 光环及 Lucide 图标。

## 形状与圆角
- 圆角规范：柔和微光玻璃几何：圆弧表盘舞台与核心玻璃卡 24px、混音通道与分期图面板 16px、周期胶囊与滑块圆柄 9999px、无品牌桌面展台视口 36px。（规范档位：`full`）

## 动效语言
- 24 小时 SVG 睡眠圆弧把手支持实时 60fps 鼠标/触控拖拽，并带细腻 15 分钟磁吸刻度
- HTML5 Canvas 多频段环境极光波形实时响应 Web Audio 混音通道增益（在 prefers-reduced-motion 下优雅静止）
- 点击「预览日出闹钟」时，移动端视口内展开 1.8s 温暖晨曦地平线径向渐亮光晕
- 睡前舒缓页内置遵循 4-7-8 节律平滑舒张收缩的呼吸引导光环

## 品牌语气
静谧、深邃、通透、安抚且仪表般精准——如同昏暗卧室床头柔光泛起的玻璃睡眠时计。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-sleep-snore-cycle-alarm-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
