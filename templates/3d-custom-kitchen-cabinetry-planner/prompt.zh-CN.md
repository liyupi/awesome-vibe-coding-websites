> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 定制厨房橱柜规划器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超深度、博物馆级的 3D 定制厨房与橱柜建筑工作室，预加载 '[PROJECT_NAME]'（[UNIT_SYSTEM]、[CURRENCY]）。以温暖的哥本哈根石灰水洗灰泥（Copenhagen limewash plaster）、建筑墨色（architectural ink）、烟熏橡木（smoked oak）和拉丝青铜（brushed bronze）为框架，工作台结合四个紧密同步的视图：分屏工作室（Split Studio，Three.js 3D + 2D 平面/立面 CAD）、全 3D 展厅（Full 3D Showroom）、全 2D 建筑蓝图（Full 2D Architectural Blueprint，平面 + 墙面立面切换）以及承包商 BOM 与粗装规格（Contractor BOM & Rough-In Spec）。用户可自定义 4 种完整房间布局（哥本哈根岛亭 Copenhagen Island Pavilion、米兰厨房长廊阁楼 Milan Galley Loft、京都雪松 L 型厨房 Kyoto Cedar L-Kitchen、北欧 U 型工作室 Nordic U-Shape Atelier），放置/替换/旋转/复制 18 个模块化橱柜与电器 SKU（基础抽屉柜组、电磁灶台 + 雕塑感石材烟罩、嵌入式镶板冰箱高柜、凹槽高身食品柜、围裙式前脸水槽底柜、带吧凳的瀑布石材岛台、墙面吊柜、开放式橡木搁架、酒柜柱），切换动画抽屉与柜门的开/关状态，切换 5 种柜门样式（平板 Slab、凹槽芦苇纹 Fluted Reed、夏克 Shaker、内嵌拉手 Recessed Pull、框式玻璃 Framed Glass）、5 种台面石材和 4 种五金饰面，拖动太阳时刻（07:00–22:00）并自动触发黄昏橱柜下 LED 照明，实时监测 NKBA 工作三角距离与净空合规性，并导出 2x PNG 渲染图、带尺寸标注的 SVG 蓝图、JSON 项目文件和可打印的承包商规格 PDF。

- 受众：厨房展厅、住宅建筑师、定制木作工作室、室内设计师，以及规划高端翻新的业主。
- 目标：交付一个旗舰级浏览器原生建筑厨房工作室，具备商业配置器的精致度、深度程序化 3D 材质表现、真实人体工学验证和生产级导出能力。
- 基调：斯堪的纳维亚建筑专著般的清晰感、可触摸的木作精度、平静的奢华，零通用 SaaS 装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }，使所有资源在任何子路径下都能正确解析，且不泄漏任何 .map 文件。
  - 在 src/main.tsx 中本地导入纯拉丁字符的 @fontsource/cormorant-garamond（500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/（kitchenModel.ts、nkbaValidator.ts、materialsPbr.ts、scene3d.ts）、src/presets/（layouts.ts、catalog.ts）、src/store/（studioStore.ts，含 50 步撤销/重做与 localStorage）、src/components/（TopBar.tsx、CatalogRail.tsx、Viewport3D.tsx、Blueprint2D.tsx、ElevationCAD.tsx、InspectorPanel.tsx、BomSpecView.tsx、ShortcutsModal.tsx）和 src/exporters/（exportKitchen.ts）中架构 14+ 个模块化 TypeScript 文件。
  - 在 src/engine/materialsPbr.ts 中，为裂切北欧橡木、凹槽烟熏胡桃木、磨光纹理洞石、Calacatta viola 大理石、水磨石、哑光陶瓷 zellige 防溅墙、人字拼橡木地板和拉丝未上漆黄铜程序化生成高分辨率 HTML5 CanvasTexture 反照率 + 凹凸 + 粗糙度贴图。
  - 在 src/engine/scene3d.ts 中，构建详细的多部件 Three.js 建筑网格（内嵌踢脚板、带铣削垂直凹槽或黄铜拉手的框式门、瀑布斜接岛台悬挑、鹅颈黄铜水龙头、带发光环的电磁炉灶头、雕塑感石膏抽油烟机、罗纹玻璃吊灯球、高侧窗阳光光束），使用 PCFSoftShadowMap、平滑阻尼相机预设（Architectural Hero、Island Perspective、Front Elevation、Top Plan）、射线投射点击选择，以及平滑弹簧动画开合橱柜门和抽屉。
  - 在 src/engine/nkbaValidator.ts 中，计算实时水槽-灶台-冰箱工作三角边长、总周长、过道净空（标记 <1050mm 瓶颈）、台面落地区域，以及逐项木作 + 石材 + 五金 + 电器 BOM，含电气/管道预埋数量。
  - 在 src/components/Blueprint2D.tsx 和 ElevationCAD.tsx 中，渲染清晰的建筑 SVG CAD 平面图和墙面立面图，带外部毫米/英制尺寸链、门扇开启弧线、实时绿色/琥珀色工作三角叠加、吸附到 100mm 的拖拽/旋转编辑，以及缩放/平移。
  - 在 src/exporters/exportKitchen.ts 中实现完整的离线导出：2x 工作室 PNG 渲染、独立带尺寸 SVG 蓝图（平面 + 立面）、JSON 项目保存/加载，以及干净的 @media print 承包商提案与 BOM 规格表。
  - 在 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下运行全面的 Playwright 自验证，点击视图模式、布局、开门动画、材质色板、太阳光擦洗和导出，控制台零错误或水平溢出。

## 变量
- [BRAND] — 工作室品牌名称（默认：“Køkken Atelier”）。虚构的建筑厨房工作室名称
- [PROJECT_NAME] — 默认项目标题（默认：“Sunlit Copenhagen Pavilion”）。初始加载的厨房布局名称
- [UNIT_SYSTEM] — 测量系统（默认：“Metric (mm)”）。默认建筑测量系统
- [CURRENCY] — BOM 货币代码（默认：“USD”）。承包商 BOM 定价的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-custom-kitchen-cabinetry-planner（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-custom-kitchen-cabinetry-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
