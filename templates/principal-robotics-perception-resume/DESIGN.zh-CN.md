---
name: "首席机器人感知工程师简历"
name_en: "Principal Robotics Perception Resume"
rounded: "none"
colors:
  archival_drafting_paper: "#F6F4EE"
  technical_slate_band: "#EBE7DC"
  obsidian_graphite_ink: "#111317"
  signal_vermilion: "#D9381E"
  lidar_telemetry_cyan: "#0E7490"
  calibration_hairline: "#D4CFC2"
  blueprint_muted_slate: "#4B5262"
  oscilloscope_viewport: "#0F172A"
typography:
  display: { family: "Space Grotesk", weights: [500, 600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "严格 12 列瑞士模块化栅格，居中最大宽度 max-w-[1220px]，以 1px 通栏横线分隔各编号章节（01–06），桌面端章节间距 48px–64px，390px 移动端折叠为单列配 16px 侧边距；A4 打印预览模式居中呈现等效 210mm 纯白纸面（max-w-[794px]）及 10pt–11pt 紧凑印刷间距。"
radius: "精密建筑直角语言：网格块、章节边线与表格采用 0px–2px 锐利直角；交互按钮、模式切换与代码条最大圆角 4px。"
---

# 首席机器人感知工程师简历 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案制图硫酸纸** `#F6F4EE` — 交互式网页简历主底色，呈现瑞士工程硫酸纸质感（ATS 预览与打印切为纯白 #FFFFFF）
- **工程灰阶饰带** `#EBE7DC` — KPI 指标格、表头、技能栏与架构抽屉规格表次级底面
- **黑曜石墨油墨** `#111317` — 主标题、瑞士结构线与正文油墨色（在 #F6F4EE 上对比度 16.4:1）
- **信号朱红** `#D9381E` — 瑞士核心强调色 #1：章节序号（01–06）、打印/导出 PDF 主按钮、套准十字与激活态标线
- **激光雷达遥测青** `#0E7490` — 工程强调色 #2：交互式 LiDAR/SLAM 原理图高亮、延迟连线、专利徽章与 C++ 库强调
- **标定刻度细线** `#D4CFC2` — 1px 瑞士模块化分栏线、台账隔线与制图坐标刻度
- **蓝图静谧灰** `#4B5262` — 次级注释、任职时长、期刊副标题与编号代码（在 #F6F4EE 上达 7.1:1 AAA 对比度）
- **示波器暗视窗** `#0F172A` — 专用于首屏交互式 LiDAR 点云可视化器与架构抽屉框图的深色高对比视窗（打印自动隐藏）

## 字体排版
- **展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：严格 12 列瑞士模块化栅格，居中最大宽度 max-w-[1220px]，以 1px 通栏横线分隔各编号章节（01–06），桌面端章节间距 48px–64px，390px 移动端折叠为单列配 16px 侧边距；A4 打印预览模式居中呈现等效 210mm 纯白纸面（max-w-[794px]）及 10pt–11pt 紧凑印刷间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制精密工程图形：首屏交互式俯视三维投影 LiDAR 点云与 SLAM 轨迹示波视窗、架构抽屉内多传感器融合 SVG 框图、瑞士套准十字与等宽延迟直方图，零外部照片与 CDN 图形。

## 形状与圆角
- 圆角规范：精密建筑直角语言：网格块、章节边线与表格采用 0px–2px 锐利直角；交互按钮、模式切换与代码条最大圆角 4px。（规范档位：`none`）

## 动效语言
- 在交互式网页简历与 A4 ATS 打印预览间切换时呈现 180ms 干脆交叉淡入，保持滚动位置稳定。
- 首屏 SVG/Canvas LiDAR 点云视窗平滑旋转 360 度扫描线并微脉动位姿图节点，图层开关即时显隐点云、闭环与 3D 包围框。
- 点击感知系统卡片时，架构规格抽屉以 220ms cubic-bezier(0.22, 1, 0.36, 1) 从右侧（桌面）或底部（移动）滑入并填充阶段延迟条。
- 全部动效严格遵循 prefers-reduced-motion: reduce，停止扫描旋转并切换为无动画即时过渡。

## 品牌语气
严谨、克制、瑞士编辑部美学、数据驱动且低调权威。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/principal-robotics-perception-resume · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
