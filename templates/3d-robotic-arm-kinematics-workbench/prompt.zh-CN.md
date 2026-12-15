> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 机械臂运动学工作台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超复杂、精密德国/瑞士工业机器人工程工作台，在 '[WORKCELL_NAME]'（[PAYLOAD_UNIT]）内展示 '[ROBOT_MODEL]'。采用阳极氧化碳板岩、拉丝钢点缀、警示琥珀色和青色 TCP 轨迹线风格，将真实的 6-DOF Denavit-Hartenberg 正运动学与阻尼最小二乘/CCD 逆运动学数学引擎，与交互式 Three.js 3D 工作单元融为一体。用户可在以下模式间无缝切换：IK 笛卡尔控制（拖动 X/Y/Z/Roll/Pitch/Yaw 滑块或点击 3D 工作单元目标点）、FK 直接关节点动（J1–J6，带硬限位仪表）、路点程序序列器（添加、编辑、重排、在关节路径与直线路径之间插值、控制夹爪开/合、调节负载 0–12 kg 与循环速度，覆盖 5 个工业预设：PCB Pick & Place、Curved Arc Welding、3×3 Palletizing、Optical Orbit Inspection、Bin Sorting）、实时遥测示波器（多通道 J1–J6 角度/速度/力矩 Nm 与雅可比可操作度曲线），以及 DH 矩阵与代码导出视图（实时 4×4 TCP 矩阵、URScript 风格运动代码、G-code、JSON 程序，以及 2x PNG 快照）。

- 受众：机器人工程师、工业自动化团队、硬件初创公司、机电一体化实验室和大学工程教育者。
- 目标：在一个令人难忘的浏览器工作台中，展示实时数学运动学、铰接式 3D 机器人可视化和深度多通道工程遥测。
- 基调：精密航空航天/工业仪器仪表，平静暗室光学对比，数学上真实可信，零玩具噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/（dhKinematics.ts 含 4x4 矩阵数学与 FK，ikSolver.ts 含阻尼最小二乘雅可比 + 关节限位 + 可操作度指标，dynamics.ts 计算每关节重力与惯性力矩 Nm，trajectory.ts 三次样条 + 线性笛卡尔规划器，workcell3d.ts）、src/presets/（programs.ts 含 5 个完整工业任务）、src/store/（robotStore.ts 含 50 步撤销/重做）、src/components/（TopBar.tsx、WaypointRail.tsx、Viewport3D.tsx、ControlInspector.tsx、TelemetryDeck.tsx、MatrixCodeView.tsx）和 src/exporters/（exportTrajectory.ts）中架构 14+ 个 TypeScript 模块。
  - 在 src/engine/workcell3d.ts 中，在网格校准的工作单元内构建一个详细的多部件 Three.js 6 轴工业机械臂（螺栓固定落地基座、倒角伺服电机外壳、带安全琥珀色强调带的阳极氧化铝臂连杆、盘绕线缆整理装饰、3 轴腕部万向节、带真实夹爪行程的驱动平行夹爪），工作单元包含光学传送台、拾取/放置托盘、实际可移动工件（当夹爪在其附近闭合时附着到夹爪上）、发光的 3D TCP 轨迹带、可切换的半透明球形可达包络外壳、每个关节处的 XYZ 坐标三轴框架，以及柔和的方向性工作室阴影。
  - 在 src/components/TelemetryDeck.tsx 中，渲染清晰的实时同步 SVG/Canvas 遥测图表，绘制 J1–J6 关节角度（deg）、关节力矩利用率（额定 Nm 的 %）、TCP 线速度（mm/s）和雅可比可操作度指标，并带有红色奇异警告带。
  - 在 src/components/MatrixCodeView.tsx 中，渲染实时更新的 4×4 齐次 TCP 变换矩阵、交互式 Denavit-Hartenberg 参数表和实时生成的运动脚本（结构化 RobotScript + G-code）。
  - 在 src/exporters/exportTrajectory.ts 中实现完整的离线导出：RobotScript（.txt）、CNC/运动 G-code（.gcode）、JSON 工作单元程序保存/加载、遥测 CSV 和 2x 工作室 PNG 渲染。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 和 prefers-reduced-motion 下彻底验证 IK 目标更新、FK 点动、程序回放、工作空间外壳切换、遥测视图和导出，确保零控制台错误。

## 变量
- [BRAND] — 机器人平台名称（默认："KineAxis"）。虚构的工业机器人品牌
- [ROBOT_MODEL] — 机器人型号标识符（默认："K-600 6-DOF"）。关节臂型号代码
- [WORKCELL_NAME] — 当前工作单元标题（默认："PCB Pick & Place Cell"）。默认加载的工业任务
- [PAYLOAD_UNIT] — 力/质量单位标签（默认："kg / Nm"）。工程遥测单位显示
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-robotic-arm-kinematics-workbench（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-robotic-arm-kinematics-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
