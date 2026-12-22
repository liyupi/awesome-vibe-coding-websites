> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 参数化 2D 技术 CAD 工作室

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
为 [BRAND] 打造一座极高复杂度、真正面向工程制图的**参数化 2D 技术 CAD 与蓝图绘制工作台**，预载图纸「[DRAWING_NAME]」（「[DRAWING_NO]」、「[UNITS_LABEL]」）。整体包裹在经典精密 CAD 炭黑模型空间（`#0F141B`）中，配利落十字准星光标、发光翡翠绿/琥珀黄对象捕捉（OSNAP）标记、青色尺寸标注链，并支持一键切换瑞士纸质工程蓝图浅色模式；系统完全采用 TypeScript 实现真实的数学级 2D CAD 内核：(1) 完备的绘图与修改工具集（`选择/编辑夹点`、`直线`、`多段线`、`圆`、`圆弧`、`矩形`、`正多边形`、`线性标注`、`半径/直径标注`、`偏移`、`镜像`、`旋转`、`环形阵列`、`删除/修剪`），选中图元时显示可实时拖拽的顶点夹点；(2) 真实磁性对象捕捉（OSNAP）引擎，精准侦测端点（方形）、中点（三角形）、圆心（圆形）、象限点（菱形）与网格交点，附带实时坐标提示框（`X 124.50, Y 68.00 · Δ 42.00 ∠ 30°`）及正交（`F8`）/极轴角度锁定；(3) 规范的多图层 ISO 128 制图管理器（结构实线 `0.35mm`、不可见虚线 `0.18mm`、中心点划线 `0.15mm`、尺寸标注青、剖面阴影线、激光/CNC 切割红），支持显隐、锁定、配色与当前绘图层切换；(4) 交互式底部 CAD 命令行，支持输入真实指令（`LINE`、`CIRCLE`、`RECT`、`OFFSET`、`ZOOM`、`GRID`，以及 `100,50` 或 `@40,0` 等精确绝对/相对坐标！）并记录命令历史；(5) 5 套精细编制的工程蓝图预设（行星齿轮箱壳体、CNC 伺服安装支架、高压法兰剖面图、建筑螺旋楼梯平面图、精密光学镜座），均配备标准 ISO 工程标题栏（`DWG-408-REV.C`、比例 `1:1`、材料、公差 `±0.05mm`、第三角投影符号）与实时几何遥测（所选图元长度/半径/面积、总切割路径 mm、外包络边界框）；以及 (6) 真实离线导出能力，包含真正合法可解析的 **ASCII DXF R12（`.dxf`）**导出器（完整保留图层、直线、圆、圆弧与多段线），外加独立**工程蓝图 `.svg`**、**JSON 图纸保存/载入**，以及 **`@media print` A3/A4 带标题栏工程蓝图 PDF 打印**。

- 目标受众：机械工程师、CNC 与激光切割创客、工业设计师、建筑师以及 CAD/CAM 专业师生。
- 目标：交付一款令人惊叹的真实可用浏览器端 2D CAD 制图工具，首帧即呈现专业精密绘图软件质感，并可导出真实 DXF 文件。
- 语气与氛围：纯粹的工程制图严谨度：锋锐清晰的 ISO 线宽等级、精准磁性 OSNAP 反馈、明晰遥测参数，零装饰性冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录架构 14 个以上模块化 TypeScript 文件：src/engine/（cadTypes.ts；geometryMath.ts 实现距离、交点、偏移、镜像、旋转、环形阵列与面积计算；osnap.ts 按屏幕空间容差计算磁性端点/中点/圆心/象限点/网格捕捉；commandParser.ts 解析 CAD 命令及绝对/相对坐标；dxfExporter.ts 生成真正规范的 ASCII DXF R12 `ENTITIES`/`TABLES` 区段）、src/presets/（blueprints.ts 收录 5 套高密度精密机械与建筑工程图纸，含真实中心线、螺栓孔圆、倒圆与尺寸标注）、src/store/（cadStore.ts 支持 50 步撤销/重做与 localStorage 持久化）、src/components/（TopBar.tsx、ToolRail.tsx、CadViewport.tsx、LayerInspector.tsx、CommandLine.tsx、TitleBlockOverlay.tsx）以及 src/exporters/（exportCad.ts）。
  - 在 CadViewport.tsx 中渲染锐利的高 DPI Canvas2D 或 SVG 矢量几何图形，支持平移（鼠标中键拖拽或 Space+拖拽）、滚轮以光标为中心缩放、动态主次网格、真实十字准星、分色 OSNAP 捕捉标、带浮动距离/角度胶囊的橡皮筋动态绘图预览、可拖拽顶点夹点，以及画幅右下角可开关的标准 ISO 工程标题栏。
  - 确保全部 5 套预载工程图纸首次加载时即宛如真正的机加工/建筑工程蓝图（完整的螺栓孔圆、分度圆、剖面斜线填充、带毫米公差的锐利青色尺寸箭头，绝无标注重叠！）。
  - 完整实现离线导出：真正规范的 `.dxf` ASCII R12 文件下载、独立带标注 `.svg`、JSON 项目保存/加载，以及整洁的 `@media print` 工程蓝图 PDF 输出。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 进行全面验证，覆盖全部 5 套图纸、绘制新直线/圆/标注图元、图层显隐切换、深浅蓝图主题切换、命令行输入与 DXF/SVG 导出，确保零控制台报错。

## 变量
- [BRAND] — CAD 平台名称（默认值："图核 CAD"）。虚构工程 CAD 软件名称
- [DRAWING_NAME] — 默认蓝图标题（默认值："行星齿轮箱壳体"）。初始载入的技术 CAD 图纸名称
- [DRAWING_NO] — 工程图纸编号（默认值："DWG-408-REV.C"）。标题栏图纸识别代号
- [UNITS_LABEL] — 制图标准与单位标签（默认值："mm · ISO 128"）。蓝图单位与制图规范徽章
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/parametric-2d-technical-cad-studio（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/parametric-2d-technical-cad-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
