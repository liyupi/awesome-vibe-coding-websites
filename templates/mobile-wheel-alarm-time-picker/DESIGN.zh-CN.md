---
name: "移动端 3D 滚轮闹钟时间选择器"
name_en: "Mobile Wheel Alarm Time Picker"
rounded: "full"
colors:
  matte_obsidian_canvas: "#090B10"
  anodized_chassis_slate: "#121620"
  recessed_drum_chamber: "#0D1017"
  selection_lens_surface: "#1A202E"
  machined_steel_hairline: "#273042"
  luminous_chalk_ink: "#F4F7FB"
  brushed_titanium_muted: "#8893A7"
  signal_amber_accent: "#FF7A1A"
  instrument_cyan_telemetry: "#38BDF8"
typography:
  alarm_title_weekday_repeat_chips_tone_controls_save_cta_and_drawer_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  3d_cylindrical_hour_minute_am_pm_tabular_numerals_live_rings_in_xh_ym_countdown_and_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "光学居中的纯净零干扰黑曜展台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、主视觉文案或可见页脚。独立闹钟选择器卡片宽度为 w-[min(396px,calc(100vw-32px))]，壳体内边距 20px，内置 224px 高的内凹 3D 圆柱滚轮舱（每格离散槽位高 44px，清晰呈现 5 行透视数字），与下方 7 日重复胶囊条保持 16px 节奏，所有星期胶囊、铃声触发器与保存主按钮均保证 >=42px 触控面积。"
radius: "精加工壳体卡片 28px（rounded-[28px]），内凹圆柱滚轮舱 20px（rounded-[20px]），居中选区视窗带 12px，星期重复胶囊、布防开关、铃声徽章及右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），浮动弹层 18px。"
---

# 移动端 3D 滚轮闹钟时间选择器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光黑曜展台** `#090B10` — 纯净统一、零干扰的全视口暗色展台底色
- **阳极氧化岩灰** `#121620` — 独立精加工闹钟卡片外壳，边缘带克制顶面高光
- **内凹滚轮槽腔** `#0D1017` — 深邃圆柱凹槽，承托三组 3D 透视时间滚轮
- **居中视窗镜面** `#1A202E` — 居中水平高亮选区带，框定锁定中的时、分与 AM/PM 数字
- **精加工钢丝边** `#273042` — 1px 精密倒角边框、滚轮列分隔线与未激活胶囊描边
- **发光粉笔白** `#F4F7FB` — 居中槽位 32px 等宽激活滚轮数字、闹钟标题与选中态胶囊文字
- **拉丝钛灰** `#8893A7` — 远端透视衰减滚轮数字、次级遥测标签与未激活星期按钮
- **信号琥珀强调** `#FF7A1A` — 居中滚轮准星缺口、激活星期胶囊光环、布防开关与保存主按钮
- **仪器冰青遥测** `#38BDF8` — 实时「距响铃还有 Xh Ym」指示光点、柔和音频脉动标识与 Controls 备选主题

## 字体排版
- **闹钟标题、星期重复胶囊、铃声控制、保存按钮与抽屉标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **3D 圆柱时/分/AM-PM 等宽数字、实时「距响铃还有 Xh Ym」倒计时与 TSX/CSS 代码检视器** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的纯净零干扰黑曜展台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、主视觉文案或可见页脚。独立闹钟选择器卡片宽度为 w-[min(396px,calc(100vw-32px))]，壳体内边距 20px，内置 224px 高的内凹 3D 圆柱滚轮舱（每格离散槽位高 44px，清晰呈现 5 行透视数字），与下方 7 日重复胶囊条保持 16px 节奏，所有星期胶囊、铃声触发器与保存主按钮均保证 >=42px 触控面积。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的暗色工业精密仪表视觉，零外部图片请求。包含滚轮舱两侧精加工细线滚花装饰、发光 SVG 居中准星三角刻度、滚轮曲面凹陷渐变阴影、定制 [BRAND] 几何刻度标识以及 Lucide 1.75px 细线图标。

## 形状与圆角
- 圆角规范：精加工壳体卡片 28px（rounded-[28px]），内凹圆柱滚轮舱 20px（rounded-[20px]），居中选区视窗带 12px，星期重复胶囊、布防开关、铃声徽章及右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），浮动弹层 18px。（规范档位：`full`）

## 动效语言
- 拖拽任意圆柱滚轮列时以 60fps 追踪指针速度（touch-action: none），配合自然指数减速与弹簧阻尼磁吸回正至最近 44px 离散槽位，每次整数索引越过中心视窗即触发清脆的合成 Web Audio 机械旋转咔嗒声。
- 每个可见滚轮槽位依据相对中心的带符号偏移量实时更新 3D 圆柱变换（rotateX(offset * -24deg)，径向缩放由中心 1.0 递减至 ±2 槽的 0.82，透明度由 1.0 衰减至 0.22），上方与下方覆盖平滑的内凹壳体渐暗暗角。
- 在 12 小时制与 24 小时制间切换时，AM/PM 滚轮列在 220ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑收起或展开，同时精准保持等效小时值不变。
- 点按星期重复胶囊（M T W T F S S）或右上角实体闹钟布防开关时呈现利落的 150ms 按压缩放（active:scale-95）与发光描边点亮，并即时重算「距响铃还有 Xh Ym」徽章。
- 所有惯性滚轮动画、细腻 LED 呼吸与提示条过渡均严格遵循 prefers-reduced-motion: reduce，降级为利落无多余动效的步进切换。

## 品牌语气
阳极氧化黑曜金属切削质感、精密暗色 SaaS 遥测美学、克制琥珀细线微光以及干脆利落的机械旋转卡顿触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-wheel-alarm-time-picker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
