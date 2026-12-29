---
name: "3D 紧凑型家庭健身房空间规划器"
name_en: "3D Compact Home Gym Space Planner"
rounded: "none"
colors:
  tactical_carbon: "#0A0C10"
  armored_slate: "#131720"
  console_steel: "#1C2230"
  hyper_volt_lime: "#C6FF00"
  signal_crimson: "#FF3B5C"
  telemetry_cyan: "#2CE5FF"
  bone_white: "#F2F5FA"
  gunmetal_border: "#2A3244"
typography:
  tactical_display_headings_and_hud_section_headers: { family: "Chakra Petch", weights: [500, 600, 700] }
  body_copy_and_control_descriptions: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  dimensions_clearance_telemetry_and_bom_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口指挥工作台（桌面端高度 calc(100vh - 60px)，最小高度 640px），紧凑 12px–16px HUD 内边距，8px–10px 网格卡片间距，下方结构规格区块采用 64px 垂直节奏。"
radius: "硬朗战术几何造型：4px–6px 切角面板与控制按钮，2px 遥测进度条，4px 徽章标签。"
---

# 3D 紧凑型家庭健身房空间规划器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **战术碳黑** `#0A0C10` — 主视口外框与深邃暗黑底色
- **装甲岩灰** `#131720` — 主 HUD 指令侧栏、顶部导航栏与器械模块卡片
- **控制台钢灰** `#1C2230` — 悬浮交互卡片、激活态输入框与分段托盘
- **高压电光青柠** `#C6FF00` — 主战术高亮色，用于选中框、安全净空区、主 CTA 按钮与 LED 灯边
- **警示信号猩红** `#FF3B5C` — 第二强视觉强调色，用于碰撞预警、杠铃净空受阻包络与峰值荷载提示
- **遥测冰青** `#2CE5FF` — 辅助数据强调色，用于尺寸标注、灯光预设与镜头视角切换
- **骨白主墨** `#F2F5FA` — 高对比度界面主文字与等宽数值读数
- **枪钢细线** `#2A3244` — 1px 锐利折角分隔线与切角 HUD 面板边框

## 字体排版
- **战术展示标题与 HUD 分区标题** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **正文说明与控件描述** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **尺寸标注、净空遥测与 BOM 报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口指挥工作台（桌面端高度 calc(100vh - 60px)，最小高度 640px），紧凑 12px–16px HUD 内边距，8px–10px 网格卡片间距，下方结构规格区块采用 64px 垂直节奏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 力量器械、斑点硫化橡胶地垫纹理、哑光混凝土剖切墙面与顶部线性 LED 灯具配锐利 Lucide 图标，零外部图片 URL。

## 形状与圆角
- 圆角规范：硬朗战术几何造型：4px–6px 切角面板与控制按钮，2px 遥测进度条，4px 徽章标签。（规范档位：`none`）

## 动效语言
- 带阻尼的平滑 Three.js OrbitControls，在战术 3/4、顶视蓝图、架体特写与角落广角预设间执行 480ms ease-out 镜头切换
- 实时折叠深蹲架运动学动画，切换至停车收纳模式时侧臂平顺向后墙内折
- 器械在 0.5 ft 战术网格移动时呈现 120ms 利落吸附位移并实时重算净空包络
- 冲突模块或受阻杠铃装卸区外围呈现细腻脉动猩红 #FF3B5C 警示框
- 遵循 prefers-reduced-motion，关闭环境光晕脉冲并使镜头预设直接瞬切

## 品牌语气
战术硬核、锐利精准、工程感强、充满运动张力，数据密集却井然有序。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-compact-home-gym-space-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
