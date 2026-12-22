---
name: "3D 机械臂运动学工作台"
name_en: "3D Robotic Arm Kinematics Workbench"
colors:
  machined_carbon: "#0E1116"
  anodized_slate: "#161B23"
  steel_hairline: "#2A3342"
  instrument_ink: "#EDF2F7"
  safety_amber: "#F59E0B"
  trajectory_cyan: "#22D3EE"
typography:
  brand_wordmark_engineering_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_labels_waypoint_lists_inspector_tabs: { family: "Inter", weights: [400, 500, 600] }
  joint_angles_4x4_matrices_torque_nm_cycle_time_g_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口铺满的 1440x900 工程控制台：顶部 48px 命令栏、左侧 260px 程序与路点编排器、中央 Three.js 3D 工作单元视口（下方停靠 180px 可折叠实时遥测示波器条）、右侧 300px IK/FK 与关节扭矩检查器。390x844 移动端堆叠呈现 46vh 高清 3D 工作单元视口及回放条，下方为 IK/FK、路点与遥测选项卡面板。"
radius: "工业精密规范：示波器网格 2px、数字读数框 4px、工具栏按钮 6px。"
---

# 3D 机械臂运动学工作台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **精加工碳黑** `#0E1116` — 主 3D 工作单元与深色工程画布
- **阳极氧化板岩** `#161B23` — 侧边面板、路点卡片与遥测机箱
- **精钢细线** `#2A3342` — 1px 精密面板分隔线与仪表边框
- **仪器亮白** `#EDF2F7` — 主标题、关节标签与锐利数字读数
- **安全琥珀** `#F59E0B` — 机械臂关节强调色、活动回放指针与主操作按钮
- **轨迹青蓝** `#22D3EE` — 3D TCP 路径丝带、IK 目标向量与当前坐标系叠加层

## 字体排版
- **品牌标识与工程区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控制标签、路点列表与检查器选项卡** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **关节角度、4x4 矩阵、扭矩 Nm、节拍时间与 G-code** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全视口铺满的 1440x900 工程控制台：顶部 48px 命令栏、左侧 260px 程序与路点编排器、中央 Three.js 3D 工作单元视口（下方停靠 180px 可折叠实时遥测示波器条）、右侧 300px IK/FK 与关节扭矩检查器。390x844 移动端堆叠呈现 46vh 高清 3D 工作单元视口及回放条，下方为 IK/FK、路点与遥测选项卡面板。
- 圆角：工业精密规范：示波器网格 2px、数字读数框 4px、工具栏按钮 6px。

## 动效语言
- 60fps 流畅插补 6-DOF 多关节机械臂沿三次样条路点运动，并具备物理工件抓取效果。
- 实时发光 TCP 路径尾迹，并与实时示波器回放指针拖拽同步。
- 调整笛卡尔目标坐标时呈现即时弹簧阻尼式 IK 收敛。

## 视觉与图像风格
100% 程序化生成的 Three.js 工业机械臂与工作单元几何模型、坐标三轴架及锐利矢量工程遥测图表。

## 品牌语气
精密航空航天/工业仪器仪表风格，沉静暗室光学对比度，数学逻辑严谨真实，杜绝玩具感噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-robotic-arm-kinematics-workbench · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
