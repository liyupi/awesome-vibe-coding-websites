> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑蓝图正投影比例尺

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色普鲁士蓝晒图画布（#0A2540）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚锐利 1px 粉白建筑工程制图比例尺与实时游标卡尺测量组件，精炼装裱于技术蓝图图板框内。组件内置可切换正投影比例尺胶囊（`1:20`、`1:50`、`1:100`、`1:250`）、公制/英制（`mm / ft`）主单位切换、严格约束于图板内的原创 1px 矢量现代展厅平面图与精密坐标网格、支持指针丝滑拖拽的白色竖向测量游标卡尺（实时跨越平面图与图解比例尺更新双制等宽跨度读数，首屏默认在 `1:50` 比例下精准定格于 `4,200 mm · 13.78 ft`）、快速轴网吸附按钮（「入口柱跨」「主展厅跨度」「全轴贯通」）以及清脆的机械制图刻度咔哒 Web Audio 音效。静音开关、Controls 参数弹层（网格吸附步长、结构轴网标注开关、蓝图网格对比度、卡尺复位）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造正统工程蓝图测量控件与技术比例尺界面的建筑设计事务所、CAD/BIM 网页工具团队、工程产品研发与设计工程师。
- 核心目标：在纯粹的 `#0A2540` 普鲁士蓝晒画布中央呈现一枚辨识度极高的建筑制图比例尺与实时卡尺测量器，让 1px 粉白细线、零延迟指针卡尺滑动、四大正投影比例下的严密 `mm/ft` 换算以及机械制图咔哒声效宛如大师级精密制图仪器。
- 整体调性：普鲁士蓝晒工艺精密度、1px 粉白细线清晰度、正投影工程纪律与机械刻度触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/ibm-plex-sans`（400, 500, 600）与 `@fontsource/ibm-plex-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/blueprint.ts`、`src/lib/scaleMath.ts`、`src/lib/draftingAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/FloorplanViewportSvg.tsx`、`src/components/ScaleRulerBar.tsx`、`src/components/BlueprintScaleWidget.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 `#0A2540`！绝不可在居中蓝图图板外部绘制全屏背景网格或角落暗角渐变——全部 1px 蓝晒坐标网格与制图裁切标记必须严格封闭在居中图板框内部（`overflow-hidden`），确保舞台外围 100% 均匀纯正 `#0A2540`。
  - 在 `src/lib/scaleMath.ts` 中实现严密建筑比例数学模型：将交互导轨物理图面长度定义为 `160 mm`（归一化位置 `t` 属 `[0, 1]`）。针对四种可选正投影比例（`1:20` 最大 3,200 mm、`1:50` 最大 8,000 mm、`1:100` 最大 16,000 mm、`1:250` 最大 40,000 mm），精确计算 `realMm = Math.round(t * 160 * ratioDenom / snapStep) * snapStep` 与 `realFt = realMm / 304.8`。初始静息状态锁定为 `1:50` 比例与 `t = 0.525`，确保首屏加载即精确显示 `4,200 mm · 13.78 ft`（`4200 / 304.8 = 13.7795 -> 13.78 ft`）！同时精确计算图面实长（`84.0 mm on sheet`）与英尺英寸格式（`13' 9.4"`），杜绝浮点抖动。
  - 在 `src/components/FloorplanViewportSvg.tsx` 中绘制锐利 1px 白色建筑工程展厅平面图（虚构单层现代主义美术亭：带 45 度剖面填充线的双线承重墙、带圆形轴号泡的 A/B/C/D 三跨结构柱网、四分之一圆建筑开门弧线、凹嵌指北针与零点基准十字丝，以及从左侧 `0.00` 基准轴笔直延伸至可拖拽白色竖向卡尺准星的发光薄荷青双箭头实时尺寸标注线）。
  - 在平面图视窗与正下方黑白/青白交替式正投影图解比例尺（`ScaleRulerBar.tsx`）上均实现稳健流畅的 Pointer Events 拖拽（`pointerdown` + `setPointerCapture` + `pointermove`，并支持点击网格/标尺任意处直达跳转与 `role='slider'` 键盘左右方向键及 Shift 微调），配发光白色菱形准星卡尺手柄与随动等宽读数浮签（`4,200 mm · 13.78 ft`）。
  - 在 `src/lib/draftingAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由首次用户手势解锁）：卡尺滑过主刻度时触发清脆游标卡尺与黄铜圆规微咔哒声（短促滤波噪声 + 高 Q 2400Hz 金属瞬态，18ms，带节流），切换正投影比例（`1:20`..`1:250`）时发出更沉稳的机械棘轮定位响，切换公制/英制时发出利落双点轻响，静音时彻底闭音。
  - 确保 `BlueprintScaleWidget.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构建筑制图事务所名（默认：「矢量建筑制图所」）。用于页面标题、图签印章与导出 TSX 文件头的虚构建筑机构名。
- [SHEET_TITLE] — 图纸工程标题（默认：「展厅平面 · 正投影图」）。展示在蓝图图板左上角的精炼工程图纸标题。
- [SHEET_CODE] — 图纸索引图号（默认：「SHEET A-104 · GRID 01」）。等宽大写建筑图号索引印记（严禁公历年份）。
- [DATUM_LABEL] — 实时跨度读数眉标（默认：「实测跨度」）。配对实时卡尺尺寸读数的简洁工程标头。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/blueprint-orthographic-scale-bar（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 蓝晒普鲁士蓝 `#0A2540` — 100dvh 均匀纯色建筑蓝图画廊舞台画布
- 深蓝制图底板 `#0D2E50` — 带边框建筑蓝图组件内部图板底面
- 凹嵌网格视窗 `#081E35` — 平面图绘图视窗与比例尺凹槽底色
- 粉白工程细线 `#F0F7FF` — 1px 建筑墙线、可拖拽白色卡尺光标与主等宽尺寸读数（对比度 >12.5:1）
- 蓝晒雾蓝辅助 `#9CC2E5` — 次级标尺刻度、轴号泡文字与未激活比例按钮（对比度 >6.8:1）
- 蓝图坐标细网 `#1E4B78` — 严格局限于图板内部的 1px 正投影坐标细分网格
- 制图薄荷青光 `#5EEAD4` — 激活卡尺跨度高亮标注线、当前比例指示点与实时吸附标
- 基准琥珀标点 `#FBBF24` — 可选零点基准刻度与原点十字准星强调色

### 字体排版
- 图板工程标题与主跨度数字：Space Grotesk (OFL)，字重 500/600/700
- 单位切换、快捷柱跨标签与 Controls 界面：IBM Plex Sans (OFL)，字重 400/500/600
- 正投影比例（`1:20–1:250`）、等宽 `mm/ft` 读数、轴号泡与 TSX 代码：IBM Plex Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一块利落矩形建筑蓝图比例尺与平面图卡尺图板正中置于充裕 `#0A2540` 普鲁士蓝留白之中。桌面端图板宽 `clamp(600px, 56vw, 760px)`，内边距 22px，外缘配双细线制图边框与四角裁切准星，中部 220px 高精密平面图视窗、下方 68px 分格图解比例尺与紧凑轴网吸附底栏；390×844 手机端平滑适配 `calc(100vw - 24px)`，顶栏利落换行、触控卡尺手柄 ≥44px 且 0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：2px 锐利建筑制图板转角配精密四角裁切细线；2px 正投影比例与单位切换格；9999px 右下角控制胶囊。
- 动效：实时卡尺滑动：60fps 零延迟指针跨平面图与标尺同步追踪，伴随动态伸展尺寸箭头与等宽数值实时刷新。
- 动效：比例尺重校准：切换 `1:20`、`1:50`、`1:100`、`1:250` 时，260ms `cubic-bezier(0.22, 1, 0.36, 1)` 平滑插值刻度分格与高亮脉冲。
- 动效：轴网快捷吸附：点击「入口柱跨」「主展厅跨度」「全轴贯通」在 280ms 内平滑滑移卡尺至对应结构轴线。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，卡尺吸附与比例刻度瞬时清晰落位。
- 视觉素材：100% 纯内联 SVG 1px 正投影展厅平面图、建筑开门弧线、结构轴号泡、分格图解比例尺、工程尺寸标注箭头与 Lucide 矢量图标——零外部图片或 CDN 链接。

## 页面与区块
### [BRAND] — 建筑蓝图正投影比例尺 (`index.html`)
1. **普鲁士蓝晒画廊舞台** — 全视口均匀纯色普鲁士蓝画布（`#0A2540`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦呈现唯一的建筑蓝图正投影比例尺图板。
   布局：`min-h-[100dvh] w-full bg-[#0A2540] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#0A2540` 蓝晒外围，绝无全屏背景网格或边缘渐变。
2. **制图顶栏、正投影比例与单位切换** — 图板顶部 1px 粉白下划线标题区，左侧展示 `[SHEET_TITLE]` 与 `[BRAND] · [SHEET_CODE]`，右侧排列 4 枚分段正投影比例按钮（`1:20`、默认激活 `1:50`、`1:100`、`1:250`）与公制/英制（`mm / ft`）切换器，紧邻高对比实时跨度主读数区展示 `[DATUM_LABEL]` 及等宽 `4,200 mm · 13.78 ft`（随单位切换主次互换）。
   布局：`flex flex-col gap-3 pb-4 border-b border-[#F0F7FF]/20`。
   动效：180ms 粉白高对比反色切换选中比例与单位。
3. **交互建筑平面图与白色卡尺视窗** — 1px 边框技术蓝图绘图腔（`bg-[#081E35]`，严格 `overflow-hidden`），内部绘制精密正投影网格与 1px 白色现代展厅平面图（剖面斜线承重墙、带圆圈轴号的 A–D 结构柱、四分之一圆入口门弧、幕墙立挺及左侧 X=0 基准轴）。明亮白色竖向卡尺光标贯穿全高，配可拖拽菱形准星手柄与从零点基准延伸至光标的薄荷青双箭头实时跨度标注。
   布局：`relative my-4 h-[210px] sm:h-[228px] w-full border border-[#F0F7FF]/28 bg-[#081E35] overflow-hidden select-none touch-none cursor-ew-resize`。
   动效：60fps 1:1 指针跟手拖拽、跨过轴线触发细微刻度脉冲与尺寸箭头平滑伸缩。
4. **分格正投影图解比例尺与快捷柱跨吸附** — 紧贴平面图导轨正下方的经典黑白/青白交替建筑图解比例尺，左侧首段细分刻度、主体按比例与单位动态标注主刻度（如 `1:50` 下标注 `0`、`1m`、`2m`、`4m`、`6m`、`8m`），顶部游标缺口与卡尺实时同步；最底部制图信息行显示图面实长（`84.0 mm on sheet`）与 3 枚快捷柱跨吸附按钮（「入口柱跨」「主展厅跨度」「全轴贯通」）。
   布局：`flex flex-col gap-3 pt-1`。
   动效：260ms 比例切换刻度重绘与 280ms 快捷柱跨平滑滑移。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简普鲁士蓝胶囊（高 38px，`border-[#F0F7FF]/25`，`bg-[#0D2E50]/95 backdrop-blur-md`），内置三个触发器：音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开蓝图参数弹层，支持切换吸附步长（50mm / 100mm / 自由滑动）、显隐结构轴号泡、开关英尺英寸细分显示与复位至 `4,200 mm`；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`BlueprintScaleWidget.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层显隐与 240ms 代码抽屉滑出，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供标尺控件、音频静音与代码抽屉图标（Ruler、MoveHorizontal、Volume2、VolumeX、SlidersHorizontal、RotateCcw、Code2、Copy、Check、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/space-grotesk`（OFL-1.1）、`@fontsource/ibm-plex-sans`（OFL-1.1）与 `@fontsource/ibm-plex-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中建筑蓝图正投影比例尺图板之外渲染任何常驻顶部导航栏、CAD 软件外框、营销首屏文案、侧边栏或页面页脚。
- 严禁在外层 100dvh 画布上绘制全屏网格或边缘暗角；外层视口必须严格保持均匀纯色 `#0A2540`，全部网格线均约束在图板框内部。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在制图板或图号印章任意位置显示公历年份（如 2024、2025、2026）或日历日期。
- 严禁使用真实 CAD 软件商标（禁止 AutoCAD、Revit、Rhino、SketchUp、ArchiCAD）或受版权保护的建筑图纸。
- 严禁加载外部图片、音频文件或 CDN 字体；全部平面图矢量须以内联 SVG 绘制，机械咔哒声须严格通过手势解锁 Web Audio API 合成，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁出现错误换算数学：务必验证全比例下 `4,200 mm` 精确等于 `13.78 ft`（`mm / 304.8`），且 390×844 手机端与 1440×900 桌面端零水平溢出。
- 严禁在 `BlueprintScaleWidget.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/blueprint-orthographic-scale-bar · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
