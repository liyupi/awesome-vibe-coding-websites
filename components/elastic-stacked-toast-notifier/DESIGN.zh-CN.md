---
name: "弹性 3D 堆叠吐司通知组件"
name_en: "Elastic Stacked Toast Notifier"
rounded: "full"
colors:
  obsidian_stage: "#090C14"
  elevated_carbon: "#131926"
  electric_cobalt: "#5B5BFF"
  acid_mint: "#00E5A0"
  solar_amber: "#FFB020"
  signal_coral: "#FF4769"
  electric_violet: "#8B5CF6"
  porcelain_ink: "#F3F6FF"
  alabaster_light_stage: "#EEF2FA"
typography:
  display_studio_title_numeric_telemetry: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_toast_headlines_descriptions: { family: "DM Sans", weights: [400, 500, 600, 700] }
  code_drawer_shortcut_chips_physics_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧凑的一屏式工作室韵律：56px 极简顶栏、16px–24px 舞台留白、居中置于 min-h-[460px] 建筑感舞台垫中的 420px 大比例吐司堆叠组，以及 12px 紧凑编组的控制坞；确保 1440x900 桌面端首屏完整呈现，390px 移动端以 16px 边距清爽堆叠。"
radius: "嵌套式精密切角几何：24px 工作室舞台垫、18px 吐司卡片、12px 触发坞按钮与分段胶囊、9999px 状态徽章与快捷键芯片。"
---

# 弹性 3D 堆叠吐司通知组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石舞台底** `#090C14` — 默认深色工作室画布背景，叠加精密微点网格与深邃氛围层次
- **悬浮碳灰面** `#131926` — 默认 Obsidian 吐司卡片表面与悬浮控制坞容器底色
- **电光钴蓝** `#5B5BFF` — 主强调色（[PRIMARY_ACCENT]），驱动激活态选项卡、异步 Promise 形变光环与左上角舞台主聚光
- **酸性薄荷绿** `#00E5A0` — 首屏辅助强色，用于成功状态吐司徽章、Promise 完成对勾与右下角环境漫光
- **炽阳琥珀** `#FFB020` — 警告状态吐司图标徽章、描边强调与限流遥测指示
- **信号珊瑚红** `#FF4769` — 错误状态吐司强调色、Promise 失败光环与滑动销毁警示染色
- **电光紫罗兰** `#8B5CF6` — 撤销操作吐司徽章与实时径向倒计时圆弧
- **瓷白文字** `#F3F6FF` — 深色与毛玻璃画布上的高对比度主文字色
- **雪花石浅色舞台** `#EEF2FA` — 浅色背景画布模式，搭配 #0E1320 深墨文字与锐利 #D5DDF0 精密网格线

## 字体排版
- **展示标题、工作室标识与数字遥测** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与吐司标题/正文** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **代码抽屉、快捷键芯片与物理参数读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：紧凑的一屏式工作室韵律：56px 极简顶栏、16px–24px 舞台留白、居中置于 min-h-[460px] 建筑感舞台垫中的 420px 大比例吐司堆叠组，以及 12px 紧凑编组的控制坞；确保 1440x900 桌面端首屏完整呈现，390px 移动端以 16px 边距清爽堆叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制矢量工艺：几何工作室徽标、动态 SVG 状态图形（形变加载环、路径绘制对勾、警报脉冲、径向撤销倒计时环）、建筑感微点网格画布及钴蓝/薄荷绿双极光照明；零位图照片、零外部图片 URL。

## 形状与圆角
- 圆角规范：嵌套式精密切角几何：24px 工作室舞台垫、18px 吐司卡片、12px 触发坞按钮与分段胶囊、9999px 状态徽章与快捷键芯片。（规范档位：`full`）

## 动效语言
- 3D 景深递退堆叠：首张卡片位于 translateY(0) scale(1) opacity(1)，后方卡片依次按 scale(1 - i * 0.055)、translateY(i * 14px)（顶部锚定时为 -14px）与 opacity(1 - i * 0.16) 递退，配合 perspective(1100px) 与动态阴影压缩。
- 悬停与切换扇形展开：通过弹簧过渡平滑将每张堆叠吐司展开至实测完整高度加 12px 垂直间距，同时暂停自动消失倒计时并在卡片底缘展示细腻的剩余时间微进度条。
- 指针拖拽关闭：水平或沿堆叠方向拖拽时卡片 1:1 跟随指针移动，伴随 ±4deg 倾角与橡皮筋阻尼；位移超过 96px 或释放速度超过 480px/s 时沿轴线利落甩出并阻尼淡出，提前松手则带触感过冲弹性回位。
- 异步 Promise 原地形变：加载旋转 SVG 描边在同一卡片内平滑形变为对勾或叉号，卡片高度与强调光晕同步弹簧插值，杜绝生硬 DOM 卸载闪动。
- 全部弹簧过渡严格遵循 prefers-reduced-motion，开启减弱动态效果时收拢位移距离并切换为利落的 120ms 透明度过渡。

## 品牌语气
建筑感、触感细腻、锋利克制——犹如一座只为打磨单个交互式 UI 原语而生的瑞士精密仪器工作台。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/elastic-stacked-toast-notifier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
