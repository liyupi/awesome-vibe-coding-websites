> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 等距城市街区规划器

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
为 [BRAND] 打造一座博物馆级 Three.js 3D 等距城市街区与广场建筑工作室，预加载片区「[DISTRICT_NAME]」（[SITE_AREA]，[UNIT_SYSTEM]）。以哥本哈根/苏黎世建筑竞赛椴木与石膏实体模型的宁静触感为美学基调（`#F3EFE6` 画廊暖亚麻、`#1A1D1F` 制图炭黑、`#C8623B` 陶土坡屋顶点缀、`#3A6653` 建筑冠层鼠尾草绿、`#2C4C69` 运河/广场岩蓝），支持城市设计师在精确标定的 10×10 地块总图网格（12×12m 单地块）上自由规划。内置 14 种程序化多层建筑与公共空间类型（带阳台遮阳翼片与屋顶温室的 CLT 重木中层建筑、欧洲合院街区、阶梯式陶土住宅、悬挑文化展馆、光伏雨棚轻轨站、口袋白桦公园、镜面运河水池、首层商业拱廊、市民图书馆穹顶圆厅、城市果园广场、步行林荫大道、木构人行天桥、街角红砖阁楼、植物玻璃温室）。用户可在 3D 模型底板上点击/涂抹地块进行建造、调节建筑层数（`1–12` 层）、旋转朝向，或在 4 套完整城市片区预设间切换（北欧港重木超级街区、苏黎世合院街区、京都运河街区、地中海台地广场）。提供 4 种视觉分析模式（`建筑模型`、`椴木单色专著`、`用地性质分区着色`、`微气候热环境图`），支持基于 PCFSoftShadowMap 的实时 **日照时刻（06:00–20:00）与季节（夏至 / 春秋分 / 冬至）阴影研究**、实时 **交互式剖面裁切平面滑块**（可沿 3D 街区利落剖切）、同步联动的 2D 用地分区总图小地图、实时量化城市主义 KPI 引擎（容积率 FAR、总建筑面积 GFA m²、住宅套数、透水绿地率 %、街道日照可达率 %、步行友好指数、城市热岛温差 `Δ°C`）、50 步撤销/重做，以及真正的离线导出（含标题图例的 2x 建筑汇报图版 PNG、2D 用地分区总图 `.svg`、JSON 片区保存/加载，以及 `@media print` 城市设计竞赛简报 PDF）。

- 目标受众：城市设计师、建筑事务所、地产总体规划师、市政创新团队及建筑高校教师。
- 目标：打造一款令人惊艳的竞赛模型级 3D 城市规划工作台，每次地块编辑都实时更新日照阴影、微气候、用地密度与视觉表达。
- 语调：北欧建筑竞赛专著质感：克制温润的材质表现、精准犀利的分区遥测数据、绝无电子游戏卡通风。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cormorant-garamond (500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中构建 14+ 个模块化 TypeScript 文件：src/engine/（urbanModel.ts、urbanMetrics.ts 计算容积率 FAR、分用途 GFA、住宅套数、绿地覆盖率 %、透水径流滞留、街谷高宽比天空可视系数、步行评分与热岛 Δ°C；solarMath.ts 根据日照时刻与季节纬度计算真实太阳方位角与高度角向量；buildingMeshes.ts 程序化建筑体块生成，含窗框竖梃、木格栅遮阳、内凹庭院、坡屋顶/绿化屋顶、纤细树群、水体微光与斜切底座；scene3d.ts 启用 renderer.localClippingEnabled 实现实时 X/Z 剖面裁切与阻尼正交/透视机位预设）、src/presets/（districts.ts 含 4 套精心编排的 10x10 城市总图）、src/store/（urbanStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、TypologyPalette.tsx、Viewport3D.tsx、ZoningMiniMap.tsx、UrbanKpiInspector.tsx、BriefExportView.tsx），以及 src/exporters/（exportDistrict.ts）。
  - 让「建筑模型」成品质感真正达到博物馆级：温润斜切椴木场地底座附蚀刻指北针罗盘、通过 CanvasTexture 绘制的清晰立面窗格线条、屋顶绿植/光伏阵列，以及平滑掠过院落的柔和日光阴影。
  - 接入真正的 Three.js `ClippingPlane` 剖面裁切功能，拖动剖切滑块即可利落切开建筑体块，展现清晰的建筑剖面几何结构。
  - 实现完整离线导出：2x 建筑汇报图版 PNG（将高 DPI 3D 渲染画面与精致衬线标题签、指北针、容积率与绿地率遥测条合成一张图版！）、独立 2D 用地分区平面 `.svg`、JSON 保存/加载，以及 `@media print` 竞赛简报 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：覆盖全部 4 套片区预设、4 种分析模式、日照阴影拖动、剖切滑块、地块涂绘与导出，全程零控制台报错。

## 变量
- [BRAND] — 城市规划工作室名称（默认：「城形工坊」）。虚构的建筑与城市规划工具名称
- [DISTRICT_NAME] — 默认城市片区名称（默认：「北港重木超级街区」）。初始加载的城市街区预设名
- [SITE_AREA] — 街区场地尺寸（默认：「1.44 公顷（120×120m）」）。场地面积徽章
- [UNIT_SYSTEM] — 规划度量体系（默认：「公制（m² / 容积率）」）。单位制标识
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-isometric-urban-block-planner（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-isometric-urban-block-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
