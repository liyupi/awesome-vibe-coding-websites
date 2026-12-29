---
name: "建筑蓝图 CAD 制图工作室"
name_en: "Architectural Blueprint CAD Studio"
rounded: "none"
colors:
  prussian_cyanotype_ground: "#0A2540"
  blueprint_vellum_surface: "#0D3158"
  deep_indigo_recess: "#071A2E"
  technical_chalk_ink: "#F0F7FF"
  drafting_cyan_accent: "#5EEAD4"
  blueprint_cobalt_grid: "#225388"
  surveyor_slate_muted: "#93B8DC"
  calibrated_amber_marker: "#F5C451"
  section_coral_datum: "#F87171"
typography:
  display_structural_headings: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  technical_editorial_body: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  coordinate_rulers_engineering_specs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1360px] 装框图纸容器内严格执行 8px 模数制图节奏，桌面端沿顶边与左边留出 28px 外露毫米坐标标尺（移动端精简为 16px 顶尺条），以 1px #225388 结构线分隔 64px–88px 区块带，面板内边距保持 20px–28px 舒朗余量。"
radius: "严格遵循建筑 CAD 直角几何：蓝图纸张、坐标标尺、视口画框与 ISO 图签栏统一采用 0px 锐利直角；触控拨动开关、图层芯片与操作按钮最多保留 2px 微倒角。"
---

# 建筑蓝图 CAD 制图工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **普鲁士氰版蓝底** `#0A2540` — 主画布背景与建筑制图桌底色
- **蓝图硫酸纸面** `#0D3158` — 抬升态 CAD 视口面板、技术图板卡片与模态图纸表面
- **深靛蓝凹槽** `#071A2E` — 凹陷态毫米坐标标尺轨道、工具栏槽位与规范表头底色
- **技术白垩主墨** `#F0F7FF` — 主前景排版文字、1px 锐利正交墙体白线与结构主标题
- **制图青强调色** `#5EEAD4` — 主交互强调色，用于尺寸标注线、实时卡尺矢量、激活图层切换与主按钮高亮
- **钴蓝基准网格** `#225388` — 外露 1px 主/次坐标网格线、结构分隔线与 1px 极细面板边框
- **测绘岩蓝辅灰** `#93B8DC` — 次级技术元数据、标尺毫米刻度数字、轴号注释与明细备注
- **校准琥珀标示** `#F5C451` — 次级工程强调色，用于暖通主风管路径、承重应力标注与基准校准箭头
- **剖面珊瑚基准** `#F87171` — 精密点缀色，专用于 A-A 剖切基准线、剪力墙轴线与测距端点锚标

## 字体排版
- **展示结构标题** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **技术编辑正文** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **坐标标尺与工程规格** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1360px] 装框图纸容器内严格执行 8px 模数制图节奏，桌面端沿顶边与左边留出 28px 外露毫米坐标标尺（移动端精简为 16px 顶尺条），以 1px #225388 结构线分隔 64px–88px 区块带，面板内边距保持 20px–28px 舒朗余量。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码手绘精密建筑 CAD SVG 矢量图板与程序化正交工程图：包含氰版建筑平面、结构柱网、基础桩基、暖通风管路由、剖面立面切图、风荷载剪力图、指北针罗盘、公制比例尺与等轴测线框，全由 1px 锐利 SVG 笔触构成——零外部图库、零外部图片 URL。

## 形状与圆角
- 圆角规范：严格遵循建筑 CAD 直角几何：蓝图纸张、坐标标尺、视口画框与 ISO 图签栏统一采用 0px 锐利直角；触控拨动开关、图层芯片与操作按钮最多保留 2px 微倒角。（规范档位：`none`）

## 动效语言
- 所有区块在首屏加载时即以完全不透明状态直接呈现，严禁使用 opacity:0 或 clip-path 滚动揭示陷阱；结构图层显隐/描边绘制、比例图板切换与图纸导出面板弹出均采用 160ms–220ms cubic-bezier(0.2, 0.8, 0.2, 1) 缓动。
- 切换任意 CAD 结构 SVG 图层时，以平滑的 stroke-dashoffset 描边动画勾勒新增管线与骨架，同时保持基础建筑平面常驻清晰可见；桌面端坐标标尺实时渲染追踪鼠标 X/Y 毫米坐标的细丝十字准星刻度。
- 当开启 prefers-reduced-motion 时，所有指针驱动动画、图层描边过渡与实时十字准星遥测均无损退化为利落的静态即时状态。
- 可选的 Web Audio API 机械继电器轻响（18ms 滤波噪声脉冲 + 1.8kHz 定位短音）与卡尺吸附滴答声严格仅在用户点击顶栏音频开关主动开启后触发。

## 品牌语气
精确、克制、仪器级、冷静而权威——如同资深结构总工在签发正式蓝图图板时写下的技术批注。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/architectural-blueprint-cad-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
