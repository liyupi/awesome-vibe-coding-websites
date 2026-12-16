> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 参数化网格壳应力 CAD

完全按照下文所述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一款令人惊叹的瑞士工程风格 3D 参数化网格壳应力 CAD，预载 '[PAVILION_NAME]'（'[SOLVER_TAG]'、'[EXPORT_SPEC]'）。风格仿照权威的苏黎世结构工程与计算设计工作台（`#F4F2EC` 建筑浅色绘图基座，或可切换的深色工程暗房 `#0E1117`，清晰的 1px 网格线，校准的 FEA 色谱 `#2563EB` 受拉 → `#10B981` 标称 → `#F59E0B` 高受压 → `#EF4444` 屈服警报）：(1) **4 种参数化 3D 结构拓扑** — `Diagrid Freeform Vault`（蜿蜒起伏的展览馆拱形）、`Hyperbolic Paraboloid Saddle`（反鞍形双曲木/钢壳）、`Geodesic Triangulated Dome`（带 oculus 的二十面体/球形空间网架）和 `Cantilevered Canopy Shell`（戏剧性不对称悬挑展亭）— 通过平滑的参数滑块（`Span 12–40m`、`Apex Height 4–16m`、`Mesh Subdivision U×V`、`Curvature / Twist`、`Oculus Opening`、`Tube Diameter mm` 和 `ETFE / Glass Cladding Opacity`）实时塑形；(2) **真正的实时 3D 有限元桁架平衡求解器** — 构建精确的 3D 节点图（节点、杆件、地面铰支座锚固渲染为机加工钢制底板！），在实时可调的**重力自重**、**侧向风荷载（kN/m²）**（带发光的 3D 方向风箭头矢量）、**均布雪荷载（kN/m²）**和**顶点集中点荷载（kN）**作用下求解真实的节点位移与杆件轴力（`N = EA/L · ΔL`）！以 4 种工程显示模式可视化结果：`Axial Stress Heatmap (MPa)`、`Tension vs Compression Map`、`Utilization % Alarm` 和 `Architectural Material Finish` — 外加一个实时 **`Deflection Amplification (0× → 25×)`** 滑块 + 可切换的幽灵化未变形线框叠加层，让用户直观看到网格壳在暴风下如何弯曲！；(3) **4 种结构工程材料**（`Structural Steel S355`、`Glulam Timber GL28`、`Aluminum 6061-T6`、`Carbon Composite CFRP`）动态重算真实的弹性模量 `E (GPa)`、屈服强度 `fy (MPa)`、自重吨位、最大挠度（`mm` 与 `L/xxx` 建筑规范校核：`PASS / WARN`）、峰值利用率 %、结构成本估算和**隐含碳（`tCO₂e`）**；(4) **点击检查杆件与节点遥测** — 点击任意 3D 杆件即高亮并显示精确长度（`m`）、轴力（`kN`）、应力（`MPa`）、长细比和通过/失败利用率；(5) **18s 自动荷载扫描建筑展示导演 + 细腻触感 Web 音频** — 平滑掠过 `Form Establish → Wind Gust Stress Sweep → Deflection Macro → Architectural Cladding Reveal`，伴随干净细腻的声学参数点击声；以及 (6) **真正的多格式工程导出** — 18s 应力测试 `.webm` 视频、**3D `.obj` 结构框架网格**、**带尺寸标注的平面/立面蓝图 `.svg`**、**FEA 杆件内力 `.csv`** 和 2x 渲染 `.png`！

- 受众：计算建筑师、结构/土木工程师、参数化设计学生和建筑工程公司。
- 目标：交付一款真正数学化、视觉雕塑感的 3D 参数化 CAD 与实时 FEA 结构模拟器，证明 Web 软件能以 60fps 运行实时有限元可视化，并导出真实的 OBJ/SVG/CSV/WebM 文件。
- 基调：苏黎世计算建筑：锐利的瑞士制图精度、干净的荷载矢量、雕塑般的结构诚实。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/fea/ 中架构 28–36+ 个清晰分离的 TypeScript 模块（topologies.ts 4 个参数化 3D 网壳节点/边/支座/面板生成器，materials.ts 精确的 E/fy/密度/碳/成本数据，用于 Steel/Glulam/Aluminum/CFRP，trussSolver.ts 真正的快速稀疏自由度共轭梯度 3D 直接刚度有限元求解器，每帧在 <4ms 内计算节点挠度、轴力、MPa 应力和利用率，bomCarbon.ts 吨位/成本/tCO2e/L 比率合规计算器），src/scene/（gridshellMesh.ts 实例化 3D 圆柱杆件按应力平滑着色、球形节点连接器、机加工钢销支座底板、半透明三角玻璃/ETFE 覆板面板和未变形幽灵线框，loadVectors.ts 发光的 3D 方向风/雪/点荷载箭头场，sitePlinth.ts 阳光照射的建筑广场基座，带比例人形剪影，cadEngine.ts Three.js 60fps 工作室照明、构件点击射线检测、18s 应力扫描导演样条、OrbitControls 和 preserveDrawingBuffer），src/audio/（tactileTicks.ts 微妙的 Web Audio UI 和风扫共振，带 MediaStreamDestination），以及 src/components/（TopBar.tsx、CadViewport.tsx、StressLegend.tsx、ParametricInspector.tsx、LoadTimeline.tsx、ExportModal.tsx）。
  - 打开时预先构图在戏剧性的建筑 3/4 日光取景，展示横跨干净瑞士广场的 28m Diagrid Vault 网壳，带有微妙的玻璃覆板、鲜艳校准的蓝→翠绿→琥珀色轴向应力热图杆件、方向性青色风荷载矢量、比例建筑人物，以及清晰的 L/410 PASS 工程徽章！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试所有 4 种拓扑、所有 4 种结构材料、Span/Height/Subdivision 滑块、Wind/Snow/Point Load 应力变化（验证 Max Deflection 和 Utilization 在数学上更新！）、所有 4 种显示模式、Light/Dark 工作室切换、18s Showcase Film，以及 OBJ/SVG/CSV/WebM 导出模态框，且控制台或 WebGL 错误为零。

## 变量
- [STUDIO_NAME] — CAD 软件名称（默认：“TrussForm”）。虚构的结构 CAD 品牌
- [PAVILION_NAME] — 默认结构模型（默认：“Diagrid Vault 28m · S355 Steel”）。初始加载的网格壳
- [SOLVER_TAG] — FEA 引擎徽标（默认：“3D Direct-Stiffness FEA · 60fps”）。求解器能力标签
- [EXPORT_SPEC] — 导出格式徽标（默认：“OBJ Mesh · Blueprint SVG · WebM”）。支持的导出格式
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-parametric-gridshell-stress-cad（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-parametric-gridshell-stress-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
