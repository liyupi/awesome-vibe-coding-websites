---
name: "3D 深海载人潜器海沟探索器"
name_en: "3D Deep-Sea Submersible Trench Explorer"
rounded: "full"
colors:
  hadal_void: "#030A14"
  twilight_abyss: "#09263D"
  pressure_hull_panel: "#0B1624"
  safety_ochre: "#E89A2C"
  sonar_cyan: "#22E3FF"
  hydrothermal_amber: "#FF6B2B"
  brushed_titanium: "#9CB0C4"
  ice_telemetry: "#E8F4FA"
typography:
  display_headings_vessel_callsigns: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_mission_briefings: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  hydrostatic_metrics_coordinates_sonar_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100vw x 100dvh WebGL 视口舞台，桌面端 HUD 留 16px 安全边距（移动端 12px）。确保桌面端至少 68% 的视口区域围绕居中 3D 潜器保持无遮挡；顶部采用 52px 紧凑遥测栏，左下为 272px 声纳遥测舱，右侧为 308px 可折叠操舵控制抽屉。"
radius: "6px 精密倒角仪表盘面板，4px 遥测数值卡与分段开关，9999px 状态指示灯与水层快速跳转胶囊。"
---

# 3D 深海载人潜器海沟探索器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深渊玄墨** `#030A14` — 主深海视口背景与深渊水雾基色
- **暮光深蓝** `#09263D` — 上层水柱渐变、中层带水雾过渡与浮层 HUD 玻璃底调
- **耐压舱灰蓝** `#0B1624` — 半透明遥测边栏与可折叠操舵抽屉底面（82% 不透明度配 1px 青灰描边）
- **安全赭橙** `#E89A2C` — 潜器复合泡沫浮力罩主视觉强调色、信标高光与深水警示刻度
- **声纳电青** `#22E3FF` — 实时 3D 主动测深声纳波、地形等高线、聚光灯光学与交互控件主强调色
- **热液熔琥珀** `#FF6B2B` — 火山海沟裂隙辉光、超高压应力预警与驾驶舱内部仪表暖光
- **拉丝钛银** `#9CB0C4` — 钛合金耐压球舱外壳、多关节机械臂主梁与次级工程参数标签
- **冰白遥测** `#E8F4FA` — 主高对比度 HUD 文字与等宽数值读数（深色玻璃底上超过 WCAG AA 对比度）

## 字体排版
- **展示标题与潜器呼号** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签与任务简报** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **静水压指标、坐标与声纳遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100vw x 100dvh WebGL 视口舞台，桌面端 HUD 留 16px 安全边距（移动端 12px）。确保桌面端至少 68% 的视口区域围绕居中 3D 潜器保持无遮挡；顶部采用 52px 紧凑遥测栏，左下为 272px 声纳遥测舱，右侧为 308px 可折叠操舵控制抽屉。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL Three.js 几何体、自定义 GLSL 着色器、运行时生成的 HTML5 CanvasTexture PBR 贴图（拉丝钛合金焊缝、复合泡沫微粒质感、驾驶舱发光仪表盘贴图、柔和径向粒子精灵）、内联 SVG 测深剖面图与 Lucide 图标。零外部图片、HDRI 或远程资源。

## 形状与圆角
- 圆角规范：6px 精密倒角仪表盘面板，4px 遥测数值卡与分段开关，9999px 状态指示灯与水层快速跳转胶囊。（规范档位：`full`）

## 动效语言
- 持续细腻的 6-DOF 流体浮力微幅悬浮、随航速与偏航响应的俯仰/横滚姿态，以及 5 组预设机位间的阻尼 OrbitControls 平滑过渡（0.9s cubic ease-out）。
- 双 7-DOF 关节采样机械臂实时运动学插值，平滑切换 4 种作业姿态（收拢、采样伸展、岩芯钻取、样本抓取），导管推进器桨叶转速随推力输出实时联动。
- 每次主动声纳发射后，3D 测深声纳光环在 3.2 秒内沿程序化海沟地形向外扩散扫描，并与左下角 2D HUD 径向声纳扫描臂严格同步。
- 持续漂移的生物发光海雪、缓慢上升的热液黑烟囱羽流粒子，以及双束体积聚光灯内的水下焦散微光。

## 品牌语气
科学严谨、电影级质感、精密工程化、在深渊高压下沉着克制，杜绝空洞营销腔或占位凑字。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-deep-sea-submersible-trench-explorer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
