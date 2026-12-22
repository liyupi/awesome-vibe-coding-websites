> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D CNC G 代码刀路模拟器

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
为 [BRAND] 打造一款超高复杂度、工业级精度的 Three.js 3D CNC 数控与增材制造 G 代码刀路模拟器，预加载零件程序「[PART_NAME]」（「[MACHINE_MODE]」，「[UNITS_LABEL]」）。以精密机加车间黑曜暗色（`#0D1015`）、阳极氧化枪灰面板（`#161B24`）、快移琥珀橙（`#F59E0B`）、切削进给青（`#22D3EE`）、精加工翡翠绿（`#10B981`）与下刀警示珊瑚红（`#FB7185`）为视觉体系，将真正的实时 **RS-274 G 代码解析器与圆弧插补引擎** 与高工艺 Three.js 3D CAM 视口深度结合。核心能力包括：（1）可实时编辑的语法高亮 G 代码控制台（支持左/右侧停靠），完整解析 `G00`、`G01`、`G02`、`G03`（同时支持 `I/J` 圆心增量与 `R` 半径圆弧并细分为平滑 3D 曲线！）、`G90/G91`、`F` 进给速度、`S` 主轴转速 RPM 及注释；点击任意代码行即令动态 3D 主轴精准跳转至该行 XYZ 坐标，实时键入修改即时重算整条 3D 刀路与加工工时，并输出即时语法诊断！；（2）交互式 Three.js 3D 刀路与动态机床视口，展示精密 T 型槽工作台网格、带工件坐标系原点三轴（`G54`）的半透明拉丝铝毛坯方料、清晰的多色刀路段（着色模式支持 `运动类型` 快移/切削/圆弧/下刀 或 `进给热力图`），随着旋转刀柄 + 硬质合金立铣刀（增材预设中切换为加热挤出喷头！）沿编程路径平滑运行，已完成与未完成路径以明暗对比清晰区分；（3）双轨 **分层 / Z 轴切削深度滑块** 与 **程序段进度时间轴**，配备播放/暂停/单步/倍速（`0.5x–20x`）走带控制；（4）**5 套丰富真实的多工序 CAM 加工程序**，均以规范有效的纯程序化 G 代码生成（1. 带螺旋自适应开粗与精加工圆弧的五叶整体叶轮型腔；2. 带沉头孔与圆形型腔的精密螺栓圆伺服法兰；3. 3D 正弦波建筑浮雕曲面；4. 渐开线齿轮毛坯轮廓与轮毂；5. 48 层 Z 轴增材螺旋花瓶模式）；（5）实时机加工程师遥测 HUD（预估循环工时 `mm:ss`、切削与快移总行程 `mm`、快移占比 %、最大切深 `Z`、毛坯包围盒 `X×Y×Z`、实时 XYZ 数显 DRO、当前有效 `F/S/T` 模态状态，以及材料去除率 MRR `cm³/min`）；以及（6）真正的离线导出（经校验的 `.gcode` 下载、2x 高 DPI 工作室刀路 `.png`、运动日志 CSV，以及 `@media print` 机加装夹与刀具工艺单 PDF）。

- 目标受众：CNC 机加工程师、CAM 编程师、硬件创业团队、3D 打印创客及机械工程专业学生。
- 目标：打造一款首帧即具旗舰桌面制造软件气场、具备真实解析能力的 3D CAM G 代码验证工作台。
- 语调：机加工业级精密美学：高对比度深色光学视口、锐利 DRO 数显读数、零冗余花哨元素。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中构建 13+ 个模块化 TypeScript 文件：src/engine/（gcodeParser.ts 完整解析真实 G0/G1/G2/G3/G90/G91/F/S/M/T 指令，支持精确圆弧/螺旋插补、包围盒计算、按 Z 层索引与考虑加减速的精准工时估算；camGenerators.ts 程序化生成全部 5 套复杂多工序零件的地道 RS-274 G 代码，每套程序包含 250–800 行真实可执行代码！；scene3d.ts Three.js 3D 刀路 BufferGeometry 渲染器，支持顶点色运动类型/进给率着色、半透明毛坯方料、T 型槽平口钳/工作台网格、G54 原点坐标轴、高速旋转刀柄 + 螺旋刃立铣刀，以及平滑的等轴测/顶视/前视/侧视机位预设）、src/store/（camStore.ts）、src/components/（TopBar.tsx、GCodeEditorPane.tsx、Viewport3D.tsx、TransportScrubber.tsx、DroTelemetryPanel.tsx、SetupSheetView.tsx），以及 src/exporters/（exportGcode.ts）。
  - 页面初始预定位在「整体叶轮型腔」约 62% 加工进度处，确保首帧即同时呈现鲜亮已加工的青/翡翠色精加工圆弧、幽微半透明的待加工预览刀路，以及正切入当前切削点的旋转硬质合金立铣刀！
  - 同步联动点击 GCodeEditorPane 中任意代码行跳转 3D 主轴位置，并在播放期间平滑高亮当前执行的 G 代码行。
  - 实现完整离线导出：`.gcode` 文本文件下载、2x 工作室 PNG 截图、运动日志 CSV，以及 `@media print` 机加装夹与刀具工艺单 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：覆盖全部 5 套零件程序、实时编辑 G 代码、切换快移/毛坯/进给热力图、拖动 Z 分层滑块与导出功能，全程零控制台报错。

## 变量
- [BRAND] — CAM 模拟器品牌名（默认：「铣迹 CAM」）。虚构的 CNC/CAM 工具名称
- [PART_NAME] — 默认加工零件名（默认：「整体叶轮型腔」）。初始加载的 G 代码零件程序
- [MACHINE_MODE] — 机床配置徽章（默认：「三轴立加 VMC · 6061-T6」）。机床型号与毛坯材料标识
- [UNITS_LABEL] — 单位与进给标识（默认：「mm · mm/min」）。机加度量单位徽章
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-cnc-g-code-toolpath-simulator（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-cnc-g-code-toolpath-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
