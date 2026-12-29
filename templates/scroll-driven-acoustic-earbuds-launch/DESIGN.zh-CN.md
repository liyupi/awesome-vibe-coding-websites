---
name: "滚动驱动 3D 声学耳机旗舰发布站"
name_en: "Scroll-Driven Acoustic Earbuds Launch"
rounded: "full"
colors:
  daylight_alabaster: "#F4F5F7"
  frosted_glass_surface: "#FFFFFF"
  machined_graphite_ink: "#101318"
  precision_slate_muted: "#525C6B"
  acoustic_chamber_charcoal: "#0B0D11"
  chamber_telemetry_surface: "#151922"
  chamber_chalk_ink: "#F2F4F8"
  signal_copper: "#D95D39"
  acoustic_cobalt: "#2563EB"
typography:
  display_headings_and_giant_hardware_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_ui_controls_and_feature_descriptions: { family: "Inter", weights: [400, 500, 600] }
  acoustic_telemetry_db_readouts_frequencies_and_spec_matrix_values: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "舒展克制的建筑感节奏，1280px 最大内容容器，移动端 24px / 桌面端 48px 水平内边距，区块垂直留白 96px–136px，以 1px 发丝分割线区隔技术模块。"
radius: "工业切削精度：参数矩阵与遥测徽章使用 2px 微倒角，磨砂卡片与棚拍视口使用 12px–16px 柔和圆角，行动按钮与音频模式切换胶囊使用 9999px 全圆角。"
---

# 滚动驱动 3D 声学耳机旗舰发布站 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雾面日光白** `#F4F5F7` — 首屏、配色画廊与工程参数区块的清透日光主背景
- **磨砂玻璃面** `#FFFFFF` — 悬浮半透明卡片、导航栏与技术抽屉表面，搭配 1px #D8DEE6 发丝边框
- **切削石墨黑** `#101318` — 日光浅色界面的高对比度展示标题与正文墨色
- **精密岩灰字** `#525C6B` — 日光浅色界面的次级工程注释、标签与表格脚注色
- **消声炭黑舱** `#0B0D11` — 粘性 3D 爆炸解剖与 Web Audio 降噪实验室的深空消声暗舱主背景
- **暗舱仪表盘** `#151922` — 深色声学舱内的仪器控制卡、FFT 频谱框体与章节指示卡表面
- **暗舱粉笔白** `#F2F4F8` — 深色声学舱界面的主文案与遥测读数前景色
- **信号铜橙** `#D95D39` — 标志性硬件强调色，用于平板铜音圈高光、主预订 CTA、当前频响曲线与声波波前
- **声学钴蓝** `#2563EB` — 次级精密强调色，用于反相 ANC 抵消声波、声学遥测指示灯与交互激活状态

## 字体排版
- **展示标题与巨型硬件数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文内容、界面控件与功能描述** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **声学遥测读数、分贝值、频率刻度与参数矩阵数值** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：舒展克制的建筑感节奏，1280px 最大内容容器，移动端 24px / 桌面端 48px 水平内边距，区块垂直留白 96px–136px，以 1px 发丝分割线区隔技术模块。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js PBR 硬件几何体并由本地 RoomEnvironment 镜面穹顶打光，搭配原创精密 SVG 工程蓝图、声学波形图与实时 HTML5 Canvas FFT 可视化。零第三方照片、零受版权保护的硬件轮廓、零外部资源链接。

## 形状与圆角
- 圆角规范：工业切削精度：参数矩阵与遥测徽章使用 2px 微倒角，磨砂卡片与棚拍视口使用 12px–16px 柔和圆角，行动按钮与音频模式切换胶囊使用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 跨 4 个粘性叙事章节的连续滚动驱动 Three.js 轴向爆炸分解与镜头推拉，采用阻尼 lerp 平滑插值
- 日光首屏硬件舞台响应指针的细微 3D 视差倾角，以及配色转盘区的阻尼拖拽环绕旋转
- Web Audio 主动降噪实验室内的 60fps HTML5 Canvas 实时双波叠加与 32 段 FFT 频谱分析
- 切换声学频响预设或拖动均衡器推子时的弹簧阻尼 SVG 三次样条曲线形变
- 利落的磨砂表面侧滑抽屉过渡（260ms cubic-bezier(0.22, 1, 0.36, 1)），完整内置 prefers-reduced-motion 降级

## 品牌语气
克制、笃定、精密工程化的工业极简主义，以透明的声学遥测数据取代空洞营销辞藻。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/scroll-driven-acoustic-earbuds-launch · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
