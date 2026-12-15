> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D CNC G-Code 刀具路径模拟器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超复杂、工业级 Three.js 3D CNC 与增材 G-Code 刀具路径模拟器，预载 '[PART_NAME]'（'[MACHINE_MODE]'、'[UNITS_LABEL]'）。风格采用精密机加工车间黑曜石（`#0D1015`）、阳极氧化枪金属面板（`#161B24`）、快速移动琥珀色（`#F59E0B`）、切削进给青色（`#22D3EE`）、精加工翡翠绿（`#10B981`）和下刀警告珊瑚色（`#FB7185`），将真正的实时 **RS-274 G-Code 解析器与圆弧插补器** 与高工艺水准的 Three.js 3D CAM 视口相结合。功能包括：(1) 真正可编辑的语法高亮 G-Code 控制台（左/右停靠），支持 `G00`、`G01`、`G02`、`G03`（`I/J` 圆心偏移和 `R` 半径圆弧均细分为平滑 3D 曲线！）、`G90/G91`、`F` 进给率、`S` 主轴转速和注释；点击任意行可将动画 3D 主轴直接跳转到该精确 XYZ 坐标，输入编辑会实时重新计算整个 3D 刀具路径与循环时间，并即时给出语法诊断！；(2) 交互式 Three.js 3D 刀具路径与动画机床视口，显示精密 T 型槽机床工作台网格、带工件坐标系原点三轴（`G54`）的半透明拉丝铝毛坯盒、清晰的多色刀具路径段（颜色模式：`Move Type` 快速/切削/圆弧/下刀 或 `Feedrate Heatmap`），随着实时旋转的夹头 + 硬质合金立铣刀（或增材预设中的加热挤出喷嘴！）沿编程路径平滑滑行，已完成与剩余路径会变暗；(3) 双 **层 / Z 道次刷选器** 与 **段进度时间轴**，带播放/暂停/单步/速度（`0.5x–20x`）传输控制；(4) **5 个丰富的真实多道次 CAM 程序**，以清晰、有效的 G-code 程序化生成（1. 5 叶片毛坯叶轮型腔，带螺旋自适应清腔与精加工圆弧；2. 精密螺栓圆伺服法兰，带沉孔与圆形型腔；3. 3D 正弦波建筑浮雕曲面；4. 渐开线齿轮毛坯轮廓与轮毂；5. 增材螺旋花瓶模式，48 个 Z 层）；以及 (5) 实时机加工遥测 HUD（预计循环时间 `mm:ss`、切削与快速移动距离 `mm`、快速移动比率 %、最大深度 `Z`、毛坯包围盒 `X×Y×Z`、实时 XYZ DRO 数字读数、活动 `F/S/T` 模态状态和材料去除率 `cm³/min`）；以及 (6) 真正的离线导出（经验证的 `.gcode` 下载、2x 高 DPI 工作室刀具路径 `.png`、CSV 移动遥测和 `@media print` 机加工设置与刀具表 PDF）。

- 受众：CNC 机加工人员、CAM 工程师、硬件初创团队、3D 打印创客和机械工程专业学生。
- 目标：交付一个锐利、真实解析的 3D CAM G-code 验证工作台，第一帧即呈现旗舰桌面制造软件的观感。
- 基调：机加工工业精度：高对比度深色光学视口、清晰的 DRO 数字读数、零冗余。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 配置（Setup）：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 13+ 个模块化 TypeScript 文件（gcodeParser.ts 解析真实的 G0/G1/G2/G3/G90/G91/F/S/M/T 命令，具备精确的圆弧/螺旋弧插补、边界计算、按 Z 层索引及精确的加速度感知周期时间估算；camGenerators.ts 以程序化方式为全部 5 个复杂多道次零件生成干净、真实的 RS-274 G-code 程序，使每个程序都有 250–800 行真实可执行代码！；scene3d.ts 为 Three.js 3D 刀路 BufferGeometry 渲染器，带顶点颜色的移动类型/进给率着色、半透明毛坯料、T 型槽台虎钳/工作台网格、G54 原点坐标轴、旋转动画夹头 + 带槽立铣刀，以及平滑的相机预设 Isometric/Top/Front/Side）、src/store/（camStore.ts）、src/components/（TopBar.tsx、GCodeEditorPane.tsx、Viewport3D.tsx、TransportScrubber.tsx、DroTelemetryPanel.tsx、SetupSheetView.tsx）和 src/exporters/（exportGcode.ts）。
  - 打开时预先定位在 Billet Impeller Pocket 程序约 62% 进度处，使第 1 帧立即同时展示鲜艳的已完成青色/翠绿色加工圆弧和幽灵般的即将到来的预览刀路线，且旋转的硬质合金立铣刀正好处于活动切削位置！
  - 将 GCodeEditorPane 中点击任意行与 3D 主轴跳转到该行同步，并在播放期间平滑高亮当前执行的 G-code 行。
  - 实现完整的离线导出：`.gcode` 文本文件下载、2x 工作室 PNG 截图、移动日志 CSV，以及 `@media print` Machinist Setup & Tool Sheet PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对全部 5 个零件、实时编辑 G-code、切换 Rapids/Stock/Feedrate-Heat、拖动 Z 层以及导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — CAM 模拟器名称（默认："MillTrace CAM"）。虚构的 CNC/CAM 工具名称
- [PART_NAME] — 默认加工零件（默认："Billet Impeller Pocket"）。初始加载的 G-code 零件程序
- [MACHINE_MODE] — 机床配置徽章（默认："3-Axis VMC · 6061-T6"）。机床与毛坯材料徽章
- [UNITS_LABEL] — 单位与进给率标签（默认："mm · mm/min"）。加工单位徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-cnc-g-code-toolpath-simulator（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
