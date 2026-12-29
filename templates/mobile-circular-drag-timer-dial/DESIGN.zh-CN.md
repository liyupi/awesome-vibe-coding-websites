---
name: "移动端环形拖拽计时旋钮"
name_en: "Mobile Circular Drag Timer Dial"
rounded: "full"
colors:
  matte_graphite_obsidian: "#0B0D12"
  anodized_chassis_card: "#131720"
  recessed_dial_well: "#0E1118"
  machined_steel_bevel: "#262E3F"
  chalk_telemetry_ink: "#F4F6FA"
  brushed_titanium_muted: "#8B95A8"
  luminous_signal_amber: "#FF7A1A"
  instrument_ice_cyan: "#38BDF8"
typography:
  card_title_mode_badge_preset_pills_transport_buttons_and_drawer_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  central_44px_tabular_mm_ss_countdown_radial_dial_indices_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "光学居中的零干扰暗色展台构图，无外围顶栏、营销文案或页脚，且绝不裁切边缘。独立计时旋钮卡片宽度为 w-[min(392px,calc(100vw-32px))]，壳体内边距 20px，上中部居中置放醒目的 264px 圆形 SVG 径向表盘，距下方 4 胶囊预设条保持 14px 垂直节奏，所有预设与控制按钮均保证 >=44px 触控面积。"
radius: "独立精加工卡片外壳 32px，圆形表盘槽、拖拽手柄、预设胶囊与控制按键 9999px，右下角浮动 Controls/Code 弹层 18px。"
---

# 移动端环形拖拽计时旋钮 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光石墨黑曜** `#0B0D12` — 纯净统一、零多余元素的全视口暗色展台底色
- **阳极氧化机身** `#131720` — 独立悬浮计时器壳体，承托内凹环形表盘与触感按键
- **内凹表盘槽** `#0E1118` — 嵌入式环形轨道沟槽与按压态按键底床
- **精加工钢边** `#262E3F` — 精密 1px 硬件边框、未激活径向刻度与克制预设胶囊描边
- **粉笔遥测白** `#F4F6FA` — 醒目的 44px 等宽 MM:SS 倒计时数字、卡片标题与激活态图标
- **拉丝钛灰** `#8B95A8` — 次级表盘刻度读数（00、15、30、45）、模式副标与未选中预设文字
- **发光信号琥珀** `#FF7A1A` — 核心发光倒计时光弧、激活刻度、拖拽手柄光晕与启动主开关
- **仪器冰青** `#38BDF8` — 次级运行态遥测徽章、+1m 快捷加时高亮与备选发光主题

## 字体排版
- **卡片标题、模式徽章、预设胶囊、控制按钮与抽屉标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **中央 44px 等宽 MM:SS 倒计时、表盘径向刻度值与 TSX 代码检视器** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的零干扰暗色展台构图，无外围顶栏、营销文案或页脚，且绝不裁切边缘。独立计时旋钮卡片宽度为 w-[min(392px,calc(100vw-32px))]，壳体内边距 20px，上中部居中置放醒目的 264px 圆形 SVG 径向表盘，距下方 4 胶囊预设条保持 14px 垂直节奏，所有预设与控制按钮均保证 >=44px 触控面积。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的工业 SVG 表盘仪表与 Lucide 图标，零外部图片请求。包含 264x264 同心精加工 SVG 表盘、60 条精密径向刻度、突出显示的 5 分钟大刻度、等宽四向标尺读数（00、15、30、45）、线性渐变发光倒计时弧、滚花发光拖拽旋钮以及同心完成波纹环。

## 形状与圆角
- 圆角规范：独立精加工卡片外壳 32px，圆形表盘槽、拖拽手柄、预设胶囊与控制按键 9999px，右下角浮动 Controls/Code 弹层 18px。（规范档位：`full`）

## 动效语言
- 指针捕获环形手柄以 60fps 紧贴 60 分钟圆周顺滑跟随指针，启用 touch-action: none，按住时发光光晕外扩 1.15x，每跨越整分钟刻度即清脆吸附并触发合成 Web Audio 棘轮滴答声。
- 点击任意预设胶囊（5m / 15m / 25m / 45m）时，光弧扫角与手柄位置在 280ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑过渡并伴随利落开关轻响。
- 实时倒计时运行期间，发光 SVG stroke-dashoffset 进度弧逐秒平滑收拢，运行状态 LED 以仪器冰青轻柔呼吸。
- 归零至 00:00 时，表盘中心向外依次扩散三圈同心径向提醒光波（1.4s 柔和循环直至关闭或重置），并奏响温润和声提示音。
- 所有手柄光晕、平滑扫角与提醒波纹均遵循 prefers-reduced-motion: reduce，降级为利落清晰的即时状态显示。

## 品牌语气
工业感、精加工切削质感、暗色阳极氧化精密气质，配以利落发光遥测与令人愉悦的段落卡顿触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-circular-drag-timer-dial · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
