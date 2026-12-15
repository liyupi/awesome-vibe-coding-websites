> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 参数化 2D 技术 CAD 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超复杂、真正的工程参数化 2D 技术 CAD 与蓝图绘图工作台，预加载 '[DRAWING_NAME]'（'[DRAWING_NO]'、'[UNITS_LABEL]'）。以经典精密 CAD 炭黑色（`#0F141B`）为框架，配有清晰的十字准星光标、发光的翡翠绿/琥珀色 OSNAP 标记、青色尺寸链，以及即时可切换的瑞士纸蓝图浅色模式，完全用 TypeScript 实现一个真正的数学 2D CAD 引擎：(1) 完整的绘图与修改工具集（`Select/Edit Grip`、`Line`、`Polyline`、`Circle`、`Arc`、`Rectangle`、`Polygon`、`Linear Dimension`、`Radial/Diameter Dimension`、`Offset`、`Mirror`、`Rotate`、`Array Circular`、`Delete/Trim`），在选中实体上带有可实时拖拽的顶点控制柄；(2) 真正的磁性 OSNAP 引擎，可检测端点（方形）、中点（三角形）、圆心（圆形）、象限点（菱形）和网格交点，并带有实时坐标工具提示（`X 124.50, Y 68.00 · Δ 42.00 ∠ 30°`）以及正交（`F8`）/ 极轴角度锁定；(3) 真正的多图层 ISO 128 绘图管理器（结构实线 `0.35mm`、隐藏虚线 `0.18mm`、中心点划线 `0.15mm`、尺寸青色、剖面线、激光/CNC 切割红色），具有可见性、锁定、颜色和活动图层开关；(4) 交互式底部 CAD 命令提示符，接受真实命令（`LINE`、`CIRCLE`、`RECT`、`OFFSET`、`ZOOM`、`GRID`，以及像 `100,50` 或 `@40,0` 这样的精确键入坐标！），并带有命令历史日志；(5) 5 个精心编写的工程蓝图（行星齿轮箱、CNC 伺服安装支架、高压法兰横截面、建筑螺旋楼梯平面图、精密光学镜头座），配有真正的 ISO 工程标题栏（`DWG-408-REV.C`、比例 `1:1`、材料、公差 `±0.05mm`、第三角投影符号）和真实几何遥测（选中实体的长度/半径/面积、总切割路径 mm、边界包络）；以及 (6) 真正的离线导出，包括真正有效的 **ASCII DXF R12（`.dxf`）** 导出器，保留图层、直线、圆、圆弧和多段线，外加独立的 **蓝图 `.svg`**、**JSON 图纸保存/加载**，以及 **`@media print` A3/A4 标题栏工程蓝图 PDF**。

- 受众：机械工程师、CNC 与激光切割创客、工业设计师、建筑师和 CAD/CAM 学生。
- 目标：交付一个令人震惊地真实、真正可用的浏览器 2D CAD 绘图工具，可输出真正的 DXF 文件，并且从第一帧起就看起来像精密绘图软件。
- 基调：纯粹的工程绘图严谨性：锐利的 ISO 线宽、清晰的磁性 OSNAP、简洁的遥测、零装饰性冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 14+ 个模块化 TypeScript 文件（cadTypes.ts、geometryMath.ts，包含距离/交点/偏移/镜像/旋转/环形阵列/面积计算；osnap.ts 在屏幕空间容差内计算磁性端点/中点/圆心/象限/网格捕捉；commandParser.ts 解析 CAD 命令和绝对/相对坐标；dxfExporter.ts 输出真正有效的 ASCII DXF R12 `ENTITIES`/`TABLES` 段）、src/presets/（blueprints.ts，包含 5 张真实、细节密集的精密机械与建筑图纸，具有真实的中心线、螺栓圆、圆角和尺寸标注）、src/store/（cadStore.ts，包含 50 步撤销/重做和 localStorage）、src/components/（TopBar.tsx、ToolRail.tsx、CadViewport.tsx、LayerInspector.tsx、CommandLine.tsx、TitleBlockOverlay.tsx）以及 src/exporters/（exportCad.ts）。
  - 在 CadViewport.tsx 中，渲染清晰的高 DPI Canvas2D 或 SVG 矢量几何图形，支持平移（中键拖动或 Space+拖动）、滚轮缩放至光标位置、动态主/次网格、真实十字准星、颜色编码的 OSNAP 标记、带浮动距离/角度胶囊的实时橡皮筋绘图预览、可拖动的顶点编辑手柄，以及位于图纸右下角、可切换的真实 ISO 工程标题栏。
  - 确保所有 5 张预加载工程图纸在首次加载时看起来像真正的机加工/建筑蓝图（完整的螺栓孔圆、节圆、剖面线、清晰的青色尺寸箭头及 mm 公差、零重叠标签！）。
  - 实现完整的离线导出：真正有效的 `.dxf` ASCII R12 文件下载、带尺寸标注的独立 `.svg`、JSON 项目保存/加载，以及干净的 `@media print` 工程蓝图 PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对所有 5 张图纸、绘制新的 Line/Circle/Dimension 实体、图层可见性切换、浅色/深色蓝图主题、命令行输入以及 DXF/SVG 导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — CAD 平台名称（默认："DraftCore CAD"）。虚构的工程 CAD 软件名称
- [DRAWING_NAME] — 默认蓝图标题（默认："Planetary Gear Housing"）。初始加载的技术 CAD 图纸
- [DRAWING_NO] — 工程图纸编号（默认："DWG-408-REV.C"）。标题栏中的图纸标识符
- [UNITS_LABEL] — 标准与单位标签（默认："mm · ISO 128"）。蓝图单位与制图标准徽标
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/parametric-2d-technical-cad-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/parametric-2d-technical-cad-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
