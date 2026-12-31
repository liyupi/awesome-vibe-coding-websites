---
name: "3D 木质机械自动机时钟实验室"
name_en: "3D Wooden Kinetic Automaton Clock Lab"
rounded: "full"
colors:
  archival_parchment: "#F4EDE0"
  drafting_vellum: "#ECE1CE"
  walnut_alcove: "#231914"
  deep_oiled_walnut: "#3B2418"
  burnished_horology_brass: "#B8862D"
  prussian_blued_steel: "#1E3A5F"
  espresso_ink: "#1E1712"
  sepia_graphite: "#655648"
  drafting_rule_hairline: "#D5C5AD"
typography:
  artisanal_display_serif_headings_calibre_marks: { family: "Fraunces", weights: [400, 500, 600] }
  primary_tactile_ui_controls_labels_prose: { family: "DM Sans", weights: [400, 500, 600, 700] }
  tooth_counts_gear_ratios_beat_frequencies_tolerances: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "桌面端 3D 制表台首屏利落适配单屏视口（calc(100vh - 68px)、min-h-[760px]、max-h-[940px]），左侧为高亮胡桃展龛 3D 画布、右侧为 380px 绘图羊皮纸控制栏；后续区块居中于 max-w-[1360px] 容器，移动端左右内边距 20px、桌面端 44px，区块纵向间距紧致保持 72px–92px，确保交互工具与控制器在首屏同屏可见。"
radius: "温润木作倒角边感：制图规格表采用 4px 圆角，控制工作台卡片与材质色片采用 8px 圆角，紧凑型防裁切机位切换与传动比预设采用 9999px 全胶囊圆角。"
---

# 3D 木质机械自动机时钟实验室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案暖纸** `#F4EDE0` — 跨编辑区块与打印工程表的核心温润棉质绘图纸主画布
- **绘图羊皮** `#ECE1CE` — 浮层触感工作台检查器、蓝图卡片与规格账本底色
- **胡桃展龛** `#231914` — 烘托高亮 3D 钟表机械舞台的温暖深色上油胡桃木工作室背景
- **深油胡桃** `#3B2418` — 浓郁硬木主结构强调色，用于主行动按钮、标题与机架细部
- **温润制表铜** `#B8862D` — 核心金属光泽主强调色，用于首屏亮点、激活滑块、擒纵遥测与黄铜齿轮
- **普鲁士烤蓝** `#1E3A5F` — 鲜明辅助制表强调色，用于烤蓝钢指针、月相珐琅盘、运动学矢量图与示波器波形
- **浓缩墨棕** `#1E1712` — 高对比度正文排版与精密等宽数字（在暖纸背景上达 WCAG AAA 级对比度）
- **棕褐石墨** `#655648` — 次级工程注释、卡尺单位与未激活控件文字（符合 WCAG AA 对比度标准）
- **铜版细线** `#D5C5AD` — 1px 铜版边框、绘图网格细线与轮系账本分隔线

## 字体排版
- **匠艺展示衬线标题与机芯铭牌** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **主界面触感控件、标签与正文** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **齿数、齿轮比、振频与机械公差** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端 3D 制表台首屏利落适配单屏视口（calc(100vh - 68px)、min-h-[760px]、max-h-[940px]），左侧为高亮胡桃展龛 3D 画布、右侧为 380px 绘图羊皮纸控制栏；后续区块居中于 max-w-[1360px] 容器，移动端左右内边距 20px、桌面端 44px，区块纵向间距紧致保持 72px–92px，确保交互工具与控制器在首屏同屏可见。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL Three.js 渐开线直齿轮、直进式锚型擒纵轮、配重黄铜摆锤、盘绕烤蓝钢发条盒、行星月相盘与镂空胡桃木桥板，配确定性 512x512 CanvasTexture 木纹与放射拉丝黄铜贴图；辅以高精度 2D SVG 渐开线齿形蓝图与 HiDPI Canvas 谐振示波器。零外部图片或 HDRI。

## 形状与圆角
- 圆角规范：温润木作倒角边感：制图规格表采用 4px 圆角，控制工作台卡片与材质色片采用 8px 圆角，紧凑型防裁切机位切换与传动比预设采用 9999px 全胶囊圆角。（规范档位：`full`）

## 动效语言
- 每一枚渐开线直齿轮均由配重黄铜摆锤简谐摆动触发的直进式擒纵离散步进脉冲驱动，以数学精确耦合角速度运转。
- 「爆炸拆解」以 800ms 三次缓入缓出平滑插值各夹板、轮轴、小齿轮、指针与月相盘的 Z 轴位移，亦可借由爆炸滑块连续拖拽浏览。
- 「X 光透视轮系」将前后胡桃木镂空桥板不透明度从 1.0 实木平滑淡出至 0.22 烟熏琥珀半透，清晰凸显啮合黄铜齿廓。
- 调节摆长滑块时，3D 车削黄铜摆锤沿胡桃木摆杆实时上下滑动，同步重算摆动周期 T = 2*pi*sqrt(L/g) 与振频。
- 预设机位以 850ms 三次缓动平滑飞跃，用户拖拽或滚轮缩放即刻无缝交回手动 OrbitControls；在 prefers-reduced-motion 模式下镜头切换利落直达并暂停装饰性脉冲。

## 品牌语气
手工制表匠心与严谨机械工程并蓄：温暖的绘图羊皮纸清晰度、精确的齿数/模数/分度圆直径与克制声景，杜绝浮夸噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-wooden-kinetic-automaton-clock-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
