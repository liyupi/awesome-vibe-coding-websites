> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 机械臂运动学工作台

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一款极致精密、德瑞工业级机器人工程工作台，在「[WORKCELL_NAME]」（[PAYLOAD_UNIT]）中展示「[ROBOT_MODEL]」。整体采用阳极氧化碳黑板岩、拉丝精钢装饰、警示琥珀色以及青色 TCP 轨迹线风格，将真实的 6-DOF Denavit-Hartenberg 正向运动学（FK）与阻尼最小二乘/CCD 逆向运动学（IK）数学引擎和交互式 Three.js 3D 工作单元无缝融合。用户可在以下功能间流畅切换：IK 笛卡尔控制（拖动 X/Y/Z/Roll/Pitch/Yaw 滑块或点击 3D 工作单元目标点）、FK 关节直驱点动（J1–J6 附带硬限位仪表）、路点程序编排器（添加、编辑、重排、关节/直线路径插补、控制夹爪开合、调节 0–12 kg 负载与循环速度，内置 5 套工业预设：PCB 贴装抓取、弧面电弧焊接、3×3 码垛堆叠、光学环绕巡检、料箱分拣）、实时遥测示波器（多通道 J1–J6 角度/速度/扭矩 Nm 与雅可比可操作度曲线），以及 DH 矩阵与代码导出视图（实时 4×4 TCP 变换矩阵、类 URScript 运动代码、G-code、JSON 程序与 2x PNG 高清快照）。

- 目标受众：机器人工程师、工业自动化团队、硬件初创企业、机电一体化实验室及高校工科教学人员。
- 核心目标：在一套令人过目难忘的浏览器工作台中，集中呈现实时数学运动学、多关节 3D 机器人可视化与深度多通道工程遥测。
- 整体调性：精密航空航天/工业仪器仪表风格，沉静暗室光学对比度，数学逻辑严谨真实，杜绝玩具感噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 及 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14 个以上 TypeScript 模块，分布在 src/engine/（dhKinematics.ts 含 4x4 矩阵运算与 FK、ikSolver.ts 含阻尼最小二乘雅可比 + 关节限位 + 可操作度指标、dynamics.ts 计算各关节重力与惯性扭矩 Nm、trajectory.ts 三次样条 + 笛卡尔直线规划器、workcell3d.ts）、src/presets/（programs.ts 含 5 个完整工业任务）、src/store/（robotStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、WaypointRail.tsx、Viewport3D.tsx、ControlInspector.tsx、TelemetryDeck.tsx、MatrixCodeView.tsx）及 src/exporters/（exportTrajectory.ts）。
  - 在 src/engine/workcell3d.ts 中，构建精细的多部件 Three.js 6 轴工业机械臂（螺栓固定落地底座、倒角伺服电机外壳、带安全琥珀色饰条的阳极氧化铝机械臂连杆、螺旋线缆护套细节、3 轴腕部万向节、具备真实行程的平行双指夹爪），置于网格标定的工作单元内，配备光学输送台、取放料盘、夹爪靠近闭合时可真实吸附抓取的可移动工件、发光 3D TCP 轨迹丝带、可开关的半透明球形工作空间包络壳、各关节 XYZ 坐标三轴架以及柔和的定向棚拍阴影。
  - 在 src/components/TelemetryDeck.tsx 中，渲染清晰同步的实时 SVG/Canvas 遥测图表，绘制 J1–J6 关节角度（deg）、关节扭矩利用率（额定 Nm 百分比）、TCP 线速度（mm/s）及带红色奇异点警示带的雅可比可操作度指标。
  - 在 src/components/MatrixCodeView.tsx 中，渲染实时刷新的 4×4 齐次 TCP 变换矩阵、交互式 Denavit-Hartenberg 参数表以及实时生成的运动脚本（结构化 RobotScript + G-code）。
  - 在 src/exporters/exportTrajectory.ts 中实现完整离线导出：RobotScript (.txt)、CNC/运动 G-code (.gcode)、JSON 工作单元程序保存/加载、遥测 CSV 及 2x 棚拍级 PNG 渲染图。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 以及 prefers-reduced-motion 下全面验证 IK 目标更新、FK 点动、程序回放、工作空间包络开关、遥测视图与各项导出功能，确保零控制台报错。

## 变量
- [BRAND] — 机器人平台名称（默认：「动轴智工」）。虚构工业机器人品牌
- [ROBOT_MODEL] — 机械臂型号标识（默认：「K-600 六轴臂」）。多关节机械臂型号代码
- [WORKCELL_NAME] — 当前工作单元名称（默认：「PCB 贴装抓取单元」）。默认加载的工业任务
- [PAYLOAD_UNIT] — 力/质量单位标识（默认：「kg / Nm」）。工程遥测单位显示
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-robotic-arm-kinematics-workbench 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-robotic-arm-kinematics-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
