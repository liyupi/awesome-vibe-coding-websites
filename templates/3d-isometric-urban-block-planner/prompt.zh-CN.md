> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 等距城市街区规划器

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个博物馆级的 Three.js 3D 等距城市街区与广场建筑工作室，预载 '[DISTRICT_NAME]'（[SITE_AREA]，[UNIT_SYSTEM]）。以哥本哈根/苏黎世建筑竞赛模型那种宁静的触感美学精心打造——椴木与石膏质感（`#F3EFE6` 画廊暖亚麻色、`#1A1D1F` 制图炭黑、`#C8623B` 陶土屋顶点缀、`#3A6653` 建筑雨棚鼠尾草绿、`#2C4C69` 运河/广场石板蓝），让城市设计师能够与一个经过校准的 10×10 地块总体规划网格（12×12m 地块）进行交互。包含 14 种程序化多层建筑与市政类型（带阳台鳍片与屋顶温室的 CLT 大木结构中层建筑、欧洲庭院街区、阶梯式陶土住宅、悬挑文化展亭、太阳能雨棚轻轨站、口袋桦树公园、倒影运河水池、底层零售拱廊、市政图书馆圆厅、城市果园广场、步行大道、木制人行桥、转角砖砌阁楼、植物玻璃温室）。用户可在 3D 板上点击/涂绘地块进行建造、调整楼层数（`1–12` 层）、旋转朝向，或切换 4 套完整的城市街区预设（Nordhavn Timber Superblock、Zurich Courtyard Quarter、Kyoto Canal Precinct、Mediterranean Terraced Plaza）。包含 4 种视觉分析模式（`Architectural Model`、`Basswood Monograph`、`Land-Use Zoning Colors`、`Microclimate Thermal Map`）、实时 **Solar Hour (06:00–20:00) & Season (Summer / Equinox / Winter) Shadow Study**（采用 PCFSoftShadowMap）、一个实时 **Interactive Cross-Section Clipping Plane Slider** 横切 3D 街区、同步的 2D Zoning Plan 小地图、实时定量 Urbanism KPI Engine（FAR、Total GFA m²、Housing Units、Permeable Green Cover %、Daylight Street Access %、Walkability Index、Urban Heat Island `Δ°C`）、50 步撤销/重做，以及真正的离线导出（带标题图例的 2x Architectural Presentation Plate PNG、2D Zoning Masterplan `.svg`、JSON 街区保存/加载，以及 `@media print` Urban Design Competition Brief PDF）。

- 受众：城市设计师、建筑事务所、房地产总体规划师、市政创新团队和建筑教育工作者。
- 目标：交付一个令人惊叹的竞赛模型级 3D 城市主义工作室，让每一次地块编辑都立即更新阴影、微气候、分区密度和视觉叙事。
- 基调：北欧建筑竞赛专著：宁静的材料质感、锐利精准的分区遥测、零电子游戏式卡通风格。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 14+ 个模块化 TypeScript 文件（urbanModel.ts、urbanMetrics.ts 计算 FAR、按用途划分的 GFA、住房单元数、绿化覆盖率 %、可渗透径流滞留、峡谷 H/W 天空视野比、步行性评分与 UHI 差值 °C，solarMath.ts 根据太阳时 + 季节纬度计算真实方位角与高度角向量，buildingMeshes.ts 程序化建筑体量，包含窗棂、木百叶、内凹庭院、坡屋顶/绿色屋顶、细长树丛、水面波光与基座倒角，scene3d.ts 使用 renderer.localClippingEnabled 实现实时 X/Z 剖面平面切割与阻尼正交/透视相机预设）、src/presets/（districts.ts 包含 4 个精心编排的 10x10 城市总体规划）、src/store/（urbanStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、TypologyPalette.tsx、Viewport3D.tsx、ZoningMiniMap.tsx、UrbanKpiInspector.tsx、BriefExportView.tsx）以及 src/exporters/（exportDistrict.ts）。
  - 让建筑模型成品呈现真正的博物馆级质感：温暖的倒角椴木场地基座，带指北针罗盘蚀刻；通过 CanvasTexture 生成清晰纤细的立面窗格；屋顶绿化/太阳能阵列；柔和阳光阴影平滑扫过庭院。
  - 接入真实的 Three.js `ClippingPlane` 剖面切割，使拖动 Section Cut 滑块时能干净地切过建筑，并显露清晰的建筑剖面几何。
  - 实现完整的离线导出：2x 建筑展示图版 PNG（合成高 DPI 3D 渲染 + 清晰衬线标题栏、指北针、FAR 与绿化覆盖率遥测条！）、独立 2D 分区规划 `.svg`、JSON 保存/加载，以及 `@media print` 竞赛简报 PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对全部 4 个分区、全部 4 种分析视觉模式、太阳阴影拖动、剖面切割滑块、地块绘制和导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 城市工作室名称（默认："Civitas Form"）。虚构的建筑与城市主义工作室工具名称
- [DISTRICT_NAME] — 默认城市街区（默认："Nordhavn Timber Superblock"）。初始加载的城市街区预设名称
- [SITE_AREA] — 地块街区尺寸（默认："1.44 Hectares (120×120m)"）。场地面积徽章
- [UNIT_SYSTEM] — 规划指标标签（默认："Metric (m² / FAR)"）。单位系统标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-isometric-urban-block-planner（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-isometric-urban-block-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
