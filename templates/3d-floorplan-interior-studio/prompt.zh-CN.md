> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 户型图与室内设计工作室

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为 [BRAND] 打造的建筑级双模式 2D CAD 户型图与 Three.js 3D 室内漫游工作室，用于呈现「[PROJECT_TITLE]」（[UNIT_SYSTEM]，[CURRENCY]）。整体采用温暖的建筑绘图硫酸纸、炭黑墨线、拉丝古铜与日光原木点缀，支持用户在分屏视图（桌面端 2D 平面图 + 3D 剖面视图并排联动）、全屏 3D 漫游以及全屏 2D 蓝图绘制之间无缝切换。用户可拖放、吸附、旋转、复制与删除 24 款程序化家具与构件（沙发、餐桌、厨房中岛、床具、书桌、置物架、地毯、室内绿植、吊灯、门、窗），在 4 套精选材质方案（北欧橡木、米兰洞石、京都桧木、清水混凝土）之间调整墙面与地面饰面，拖动日照时刻滑块（07:00–20:00）实时观看真实方向性阳光阴影掠过室内空间，查看实时室内面积与分项 BOM 预算清单，并离线导出清晰的 2D SVG 建筑蓝图、3D PNG 渲染图、JSON 项目文件及可打印规格说明书。

- 目标受众：室内设计师、住宅建筑师、筹备装修改造的业主、家具零售商及房产科技（PropTech）产品团队。
- 核心目标：交付一款真正融合 CAD 与 3D 空间能力的工作台，第一帧即呈现出建筑专著工具般的质感，同时具备深度的实时编辑、日照模拟与导出实用性。
- 语调风格：建筑级明晰度、沉静的绘图桌精度、温润触感材质，零 SaaS 营销浮夸感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径资源在任意子路径下均可正常加载。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond (500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 构建清晰的共享状态引擎（src/engine/floorplan.ts），支持墙体、房间、门窗洞口、24 款带精确宽/深/高/成本元数据的家具与构件目录定义、碰撞感知吸附网格（0.1m）、多步撤销/重做（50 步）、公制/英制单位换算，以及跨 4 套建筑户型预设（北欧阁楼、京都木构公寓、米兰庭院住宅、开放式工作室）的 localStorage 持久化存储。
  - 构建高水准 Three.js 程序化 3D 建筑渲染器（src/engine/scene3d.ts），包含带门窗洞口切割的挤出墙体、程序化 Canvas PBR 地面纹理（人字拼橡木、哑光洞石、桧木地板、批刮混凝土）、精细多组件程序化家具网格（软包沙发、格栅餐椅、厨房中岛、吊灯、阔叶琴叶榕绿植、编织地毯）、联动日照时刻与方位角并启用 PCFSoftShadowMap 的动态定向太阳光、在等轴剖面、人眼视角室内漫游与顶视立面之间平滑阻尼过渡的相机系统，以及与 2D 视图同步的点击选中联动。
  - 构建交互式 2D SVG/Canvas 建筑蓝图编辑器（src/components/Blueprint2D.tsx），具备清晰的建筑线宽层级、门扇开启弧线、窗棂分格、实时毫米/英尺外部尺寸链、拖放/吸附/旋转手柄、缩放/平移与可切换网格。
  - 内置完整的纯离线导出能力：（1）清晰独立的 2D 建筑蓝图 .svg 下载；（2）高 DPI Three.js 3D 工作室渲染 .png 下载（启用 preserveDrawingBuffer 或按需渲染帧）；（3）JSON 项目保存与载入；（4）整洁的 @media print 建筑规格与 BOM 清单打印样式。
  - 将 [BRAND]、[PROJECT_TITLE]、[UNIT_SYSTEM]、[CURRENCY]、户型预设、目录项与材质色板集中管理在 src/content.ts 中。遵循 prefers-reduced-motion 规范，并确保在 1440x900 与 390x844 分辨率下零控制台报错、零水平溢出。

## 变量
- [BRAND] — 工作室品牌名称（默认：「构境图研」）。原创建筑工作室工具名称
- [PROJECT_TITLE] — 默认项目名称（默认：「北欧日光阁楼」）。初始载入的住宅户型图标题
- [UNIT_SYSTEM] — 默认单位体系标签（默认：「公制 (m / m²)」）。主尺寸体系标签
- [CURRENCY] — BOM 计价币种代码（默认：「CNY」）。用于实时室内材料与家具造价估算的货币代码
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-floorplan-interior-studio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
