> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Architectural Villa Sun-Path CAD

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个卓越的、桌面 CAD 级 3D 建筑别墅太阳轨迹 CAD 工作台，预加载 '[PROJECT_NAME]'（'[LATITUDE_TAG]'、'[ENGINE_SPEC]'）。风格为宁静的瑞士建筑精度（`#EFECE6` 石灰岩工作室外壳或暗房展示模式，锐利的 1px 建筑制图细线，焦琥珀色 `#D97706` 太阳轨迹弧线，深石板色 `#161920` 字体排版）：(1) **同步 2D↔3D 建筑体量 CAD**——一个交互式分屏或可折叠的 2D 标注平面图画布（Ground Floor / Upper Floor / Roof Plan 标签页），用户可拖拽房间模块（Living Pavilion、Cantilevered Master Wing、Courtyard Pool、Sunken Lounge、Kitchen Gallery、Studio Annex），切换墙体开口（Solid Concrete / Mullion Glass / Motorized Cedar Brise-Soleil Louvers / Open Terrace），调整屋顶悬挑外伸与女儿墙高度，并观看逼真的 Three.js 3D 别墅即时重建，零闪烁！支持 50 步撤销/重做；(2) **逼真的程序化建筑材质与环境**——高 DPI 程序化 `CanvasTexture` PBR 贴图，用于带对拉螺栓孔的木模板混凝土、磨砂多孔洞石、温暖涂油雪松板条、深色阳极氧化窗竖框、反射式无边泳池自定义 GLSL 动画涟漪与焦散着色器、极简室内家具剪影（沙发、餐桌、雕塑感楼梯、黄昏时自动发光的吊灯暖灯！）、雕塑感柏树/橄榄树，以及梯田式地形景观基座；(3) **真实天文太阳日照仪与日光勒克斯求解器**——真实球面天文方程，针对任意纬度（`-55° → +60°`）、季节（`Winter Solstice / Equinox / Summer Solstice`）和太阳时（`05:30 → 20:30`）计算精确的太阳方位角、太阳高度角、日照时长和入射辐照度（W/m²）。包含可切换的 **3D 日照仪太阳轨迹穹顶**，拱跨别墅上方，带发光逐时珠点 + 实时 **日光勒克斯与太阳得热地板热力图** 模式，绘制于室内地板之上；(4) **5 个完整建筑别墅预设**（`Casa Travertino Courtyard`、`Cliffside Cantilever Horizon`、`Nordic Timber Pine Retreat`、`Desert Rammed-Earth Oasis`、`Coastal Glass Pavilion`），外加 6 种相机模式（`Architectural Hero`、`2D/3D Split CAD`、`Section Cutaway`、`Roof Top Plan`、`Courtyard Eye-Level`、`20s Daylight-to-Twilight Cinema Orbit`）；(5) **实时建筑工程与可持续性面板**——总建筑面积（m²）、窗墙比（%）、被动遮阳效率、预估年太阳能屋顶发电量（kWh）、材料数量 BOM（Concrete m³、Glazing m²、Timber m²、Pool L），以及预估建造成本明细；(6) **环境建筑音景（Web Audio）**——细微的庭院风声、轻柔的无边泳池水波拍岸声，以及黄昏蟋蟀氛围声，带静音切换；以及 (7) **多格式真实离线导出**——20s 日光至暮色太阳弧电影 `.webm` 视频（带环境音！）、带标注的 2D 建筑蓝图 `.svg`、真正的 **3D `.obj` 几何网格导出**、2x 建筑渲染 `.png`，以及 JSON 项目保存/加载。

- 受众：建筑师、房地产开发商、室内/空间设计师、可持续性工程师和建筑可视化工作室。
- 目标：交付一个令人惊叹的桌面级 3D 建筑 CAD 与太阳能分析工作站，展示非凡的工程深度、宁静的奢华美学，以及真正的多格式专业导出。
- 基调：博物馆级瑞士建筑软件：严谨的制图几何、温暖的地中海阳光、清晰的定量精度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/cad/（villaTypes.ts、presets.ts 5 个完整的多层别墅、geometrySolver.ts 参数化房间/楼板/竖框/百叶/楼梯/泳池构建器、bomCalculator.ts 精确的 m²/玻璃面积/碳排/太阳能产量工程计算器、store.ts 50 步撤销/重做状态管理器）、src/solar/（astronomy.ts 精确的赤纬/时角/方位角/高度角数学、luxHeatmap.ts 真实网格采样的日光勒克斯与阴影比例求解器、heliodonDome.ts 3D Three.js 天球穹顶与太阳弧渲染器）、src/scene/（pbrTextures.ts 程序化木模板混凝土、洞石、雪松、灰泥与草坪法线/粗糙度贴图，poolShader.ts 动态 GLSL 水波纹与焦散，villaMesh.ts 完整 3D 建筑模型，带剖面裁剪平面、室内家具与黄昏建筑暖光照明，treesAndSite.ts 程序化梯田地形与地中海柏树/橄榄树丛，skyAtmosphere.ts 动态 Rayleigh 黄金时刻至暮色天空穹顶，villaEngine.ts Three.js 60fps 导演 + OrbitControls + preserveDrawingBuffer）、src/blueprint/（Blueprint2DCanvas.tsx 交互式拖拽/缩放房间与墙体类型编辑器，与 3D 实时同步）、src/audio/（courtyardAudio.ts 程序化风声与泳池水声 Web Audio，带 MediaStreamDestination）、src/exporters/（objExporter.ts 真实 3D Wavefront .obj 生成器，svgBlueprintExporter.ts 带尺寸标注的 CAD .svg 生成器，webmDirectorExporter.ts 20 秒黎明至黄昏 .webm 影片录制器）和 src/components/（TopBar.tsx、Viewport3D.tsx、SolarTimelineDeck.tsx、InspectorTabs.tsx、BomModal.tsx、ExportModal.tsx）中架构 28–36+ 个清晰分离的 TypeScript 模块。
  - 以令人惊叹的黄金午后主视觉太阳角度（16:15，36.5°N）打开预合成场景，展示悬挑洞石与混凝土别墅在波光粼粼的 GLSL 无边泳池上投下锐利清晰的建筑阴影，精致的 3D 金色 heliodon 太阳轨迹弧线在头顶干净地划过，室内暖色吊灯开始发光！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，检查全部 5 个别墅预设、2D↔3D 实时房间编辑、Solar Hour 与 Latitude 拖动、Lux Heatmap 切换、Section Cutaway、6 个相机预设、BOM 面板、Undo/Redo，以及 OBJ/SVG/WebM 导出模态框，且控制台或 WebGL 零错误。

## 变量
- [STUDIO_NAME] — CAD 工作室品牌（默认："HelioCAD"）。虚构的建筑 CAD 名称
- [PROJECT_NAME] — 默认别墅项目（默认："Casa Travertino · 420 m² Villa"）。初始别墅规格
- [LATITUDE_TAG] — 日照位置标签（默认："36.5°N · Vernal Equinox"）。场地纬度与季节徽章
- [ENGINE_SPEC] — 技术徽章（默认："2D↔3D CAD · Heliodon · Lux"）。核心能力徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-architectural-villa-sun-path-cad（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-architectural-villa-sun-path-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
