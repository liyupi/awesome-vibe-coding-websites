> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 参数化网壳应力 CAD

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一座令人惊叹的瑞士工程风格 3D 参数化网壳应力 CAD 工作台，预载模型“[PAVILION_NAME]”（“[SOLVER_TAG]”、“[EXPORT_SPEC]”）。整体宛若权威的苏黎世结构工程与计算设计工作台（`#F4F2EC` 建筑浅色制图台面，并可一键切换深色工程暗房 `#0E1117`、锐利 1px 网格标线，以及经过标定的有限元色阶 `#2563EB` 受拉 → `#10B981` 正常 → `#F59E0B` 高压应力 → `#EF4444` 屈服预警）：(1) **4 种参数化 3D 结构拓扑**——“斜交网格自由曲面穹拱”（流畅蜿蜒的展厅大跨拱壳）、“双曲抛物面马鞍壳”（负高斯曲率双曲木/钢壳体）、“测地线三角网格穹顶”（带天窗的二十面体/球面空间网架）与“悬挑雨棚网壳”（极具张力的非对称悬挑展亭），可通过丝滑参数滑块实时塑形（`跨度 12–40m`、`顶点高度 4–16m`、`网格细分 U×V`、`曲率 / 扭转`、`天窗开口`、`圆管直径 mm` 与 `ETFE / 玻璃幕墙透明度`）；(2) **真正的实时 3D 有限元桁架静力平衡求解器**——构建精确的 3D 节点拓扑图（节点、杆件、以机加工钢底板呈现的地面铰接支座锚栓！），在实时可调的**结构自重**、带发光 3D 方向风荷载箭头的**侧向风荷载（kN/m²）**、**均布雪荷载（kN/m²）**以及**顶点集中荷载（kN）**作用下，真实求解节点位移与杆件轴力（`N = EA/L · ΔL`）！支持 4 种工程显示模式：“轴向应力热力图（MPa）”、“拉压应力分布图”、“利用率 % 警报”与“建筑材质成景”——外加实时**“变形放大倍率（0× → 25×）”**滑块与可开关的未变形虚影线框叠加，让用户直观洞察网壳在暴风荷载下的真实弯曲形态！；(3) **4 种结构工程材料**（“结构钢 S355”、“胶合木 GL28”、“铝合金 6061-T6”、“碳纤维复合材料 CFRP”），实时重算弹性模量 `E (GPa)`、屈服强度 `fy (MPa)`、结构自重吨位、最大挠度（`mm` 与 `L/xxx` 规范校核：`通过 / 预警`）、峰值应力利用率 %、结构造价估算以及**隐含碳排放（`tCO₂e`）**；(4) **点击检视杆件与节点遥测**——点击任意 3D 杆件即可高亮并呈现精确长度（`m`）、轴力（`kN`）、应力（`MPa`）、长细比与验算通过/失败利用率；(5) **18 秒自动荷载扫频建筑演示导演 + 细腻触感 Web Audio**——流畅贯穿“形体建立 → 阵风应力扫频 → 挠度微距 → 建筑表皮呈现”，配以干净克制的声学参数轻点音效；(6) **真正的多格式工程导出**——18 秒应力测试 `.webm` 视频、**3D `.obj` 结构框架网格**、**带尺寸标注平/立面蓝图 `.svg`**、**FEA 杆件内力表 `.csv`** 以及 2x 渲染图 `.png`！

- 受众：计算建筑师、结构/土木工程师、参数化设计专业学生及建筑工程事务所。
- 目标：交付一款兼具严谨数学求解与雕塑美感的 3D 参数化 CAD 与实时有限元结构模拟器，证明 Web 软件同样能够以 60fps 流畅运行实时有限元可视化并导出真实的 OBJ/SVG/CSV/WebM 文件。
- 调性：苏黎世计算建筑学派：刀锋般精准的瑞士制图克制、明晰的荷载矢量表达与富有雕塑感的结构诚实性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36+ 清晰解耦的 TypeScript 模块，分布于 src/fea/（topologies.ts 4 种参数化 3D 网壳节点/杆件/支座/面板生成器；materials.ts 钢材/胶合木/铝合金/CFRP 的精确 E/fy/密度/碳排放/造价数据；trussSolver.ts 真正的快速稀疏自由度共轭梯度 3D 直接刚度法有限元求解器，单帧 <4ms 完成节点挠度、轴力、MPa 应力与利用率计算；bomCarbon.ts 吨位/造价/tCO2e/挠跨比规范校核计算器）、src/scene/（gridshellMesh.ts 按应力平滑着色的实例化 3D 圆柱杆件、球形节点连接件、机加工钢铰支座底板、半透明三角玻璃/ETFE 幕墙面板与未变形虚影线框；loadVectors.ts 发光 3D 方向风/雪/点荷载矢量场；sitePlinth.ts 沐浴阳光的建筑广场基座与比例人物剪影；cadEngine.ts Three.js 60fps 棚拍光照、杆件点击射线检测、18 秒应力扫频导演样条运镜、OrbitControls 与 preserveDrawingBuffer）、src/audio/（tactileTicks.ts 细腻的 Web Audio 交互与风扫频共鸣音效，带 MediaStreamDestination）、src/exporters/（objExporter.ts、svgBlueprintExporter.ts、feaCsvExporter.ts、webmShowcase.ts）以及 src/components/（TopBar.tsx、CadViewport.tsx、StressLegend.tsx、ParametricInspector.tsx、LoadTimeline.tsx、ExportModal.tsx）。
  - 打开即默认以极具戏剧张力的日光 3/4 建筑视角构图，展示洁净瑞士广场上凌空飞架的 28m 斜交网格穹拱、通透玻璃表皮、清晰标定的蓝→翠绿→琥珀轴向应力热力杆件、青色方向风荷载矢量、建筑比例人物以及利落的 L/410 PASS 工程规范徽章！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端开展全面验证，覆盖全部 4 种拓扑、4 种结构材料、跨度/高度/细分滑块、风/雪/点荷载应力变化（验证最大挠度与利用率产生真实数学更新！）、全部 4 种显示模式、明暗工作台切换、18 秒演示短片以及 OBJ/SVG/CSV/WebM 导出弹窗，确保零控制台或 WebGL 报错。

## 变量
- [STUDIO_NAME] — CAD 软件名称（默认：“桁构工坊 TrussForm”）。虚构的结构 CAD 品牌
- [PAVILION_NAME] — 默认结构模型（默认：“28m 斜交网格穹拱 · S355 结构钢”）。初始加载的网壳模型
- [SOLVER_TAG] — 有限元引擎徽章（默认：“3D 直接刚度有限元 · 60fps”）。求解器能力标签
- [EXPORT_SPEC] — 导出格式徽章（默认：“OBJ 网格 · 蓝图 SVG · WebM”）。支持的导出格式
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-parametric-gridshell-stress-cad 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-parametric-gridshell-stress-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
