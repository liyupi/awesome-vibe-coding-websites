> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 旗舰零售空间规划器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个博物馆级的 Three.js 3D 奢侈品旗舰零售与商品陈列空间规划器，预载 '[STORE_CONCEPT]'（'[FLOORPLATE]'，[CURRENCY]）。以温暖的画廊洞石（`#F4F1EA`）、水磨石亚麻色（`#EAE4D9`）、建筑墨色（`#171717`）、暖黄铜射灯点缀（`#B48544`）与人流遥测翡翠绿（`#266858`）为框架，它结合了雕塑感的 Three.js 建筑零售剖视图、同步的 2D 平面图 CAD 与商业零售经济学：(1) 4 个精选旗舰概念（米兰极简服饰画廊、眼镜与香氛精品店、浓缩咖啡与陶瓷概念店、模块化工业科技展厅），配 18 个吸附网格建筑固定装置（哑光洞石主展台、拉丝钢挂衣杆、罗纹橡木展示桌、背光玻璃陈列柜、雕塑感石材 POS 收银台、弧形亚麻长椅、帷幔式试衣间亭、雕塑感榕树花盆、橱窗展示台、吸音墙面搁架）；(2) 戏剧性画廊轨道射灯与灯光氛围（`Morning Clerestory Daylight`、`Gallery Evening Spotlights`、`Launch Event Warm Amber`），配可切换的体积感半透明聚光锥，突出关键商品展台；(3) 动画化的**顾客人流动线路径与停留区叠加层**，追踪从入口减压区经焦点陈列到 POS 收银台的发光曲线购买轨迹，识别死角与黄金停留区；(4) 实时零售经济学与商品陈列遥测引擎（SKU 陈列面数、动线比率 %、减压区净空、预估日访客数、平均客单价、月营收/m² 与租金收入健康度 %）；(5) 4 套材质调色板（罗马洞石与拉丝钢、京都雪松与原色灰泥、水磨石与烟熏橡木、哑光混凝土与黄铜）、50 步撤销/重做，以及离线导出（2x 画廊渲染 PNG、带尺寸标注的 2D 零售平面图 `.svg`、JSON 保存/加载，以及 `@media print` 房东租约与建店提案 PDF）。

- 受众：零售建筑师、开设旗舰店的奢侈 DTC 品牌、视觉陈列师、快闪店代理机构与商业租赁团队。
- 目标：将令人惊叹的米兰/东京画廊零售 3D 材质感与可执行的人流动线及每平方英尺销售额的商业经济学融为一体。
- 基调：静谧的建筑画廊式奢华：阳光洒落的石灰岩宁静、明亮轨道灯的戏剧感、清晰利落的零售分析。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 14+ 个模块化 TypeScript 文件（retailModel.ts、retailEconomics.ts 计算 SKU 容量、流通通道百分比、停留区评分、预计月收入/平方米、租金销售比，以及交钥匙装修 CapEx BOM，materialsPbr.ts 程序化洞石纹理、水磨石骨料斑点、烟熏橡木与生石灰石膏 CanvasTextures，scene3d.ts Three.js 剖切店面，带转角玻璃立面、天花板轨道梁配柔和半透明聚光灯锥、雕塑基座/衣架/展示柜/收银单体、动画发光客流样条丝带与相机预设）、src/presets/（concepts.ts 含 4 个完整零售概念与 18 个固定装置）、src/store/（retailStore.ts 含 50 步撤销/重做）、src/components/（TopBar.tsx、FixtureCatalogRail.tsx、Viewport3D.tsx、FloorplanTraffic2D.tsx、EconomicsInspector.tsx、LeaseProposalView.tsx）和 src/exporters/（exportRetail.ts）。
  - 直接打开阳光明媚的米兰服装旗舰店，处于 Split/3D Showcase 模式，展示磨光石灰岩基座、拉丝钢架配极简折叠服装、戏剧性天花板聚光灯束和流畅的动画客流路径。
  - 实现完整的离线导出：2x Studio Render PNG、2D Retail Plan & Traffic SVG、JSON 保存/加载，以及 `@media print` Commercial Lease & Buildout Proposal PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对所有 4 个概念、Lighting Moods、Traffic Flow 切换、固定装置放置、Economics 视图和导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 零售建筑工具（默认：“GalerieForm”）。虚构的零售空间设计平台
- [STORE_CONCEPT] — 默认店铺预设（默认：“Milan Apparel Flagship”）。初始加载的零售旗舰店概念
- [FLOORPLATE] — 楼层平面规格徽章（默认：“118 m² · Corner Glass Facade”）。店铺面积与立面规格
- [CURRENCY] — 经济模型货币（默认：“USD”）。用于收入和装修模型的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-flagship-retail-space-planner（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-flagship-retail-space-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
