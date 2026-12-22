> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 建筑别墅日照轨迹 CAD

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一款卓越的桌面 CAD 级 3D 建筑别墅日照轨迹分析工作台，默认载入项目「[PROJECT_NAME]」（「[LATITUDE_TAG]」、「[ENGINE_SPEC]」）。整体视觉秉承沉静精准的瑞士建筑制图美学（`#EFECE6` 石灰岩工作台界面或暗房演示模式、锐利的 1px 建筑制图细线、焦琥珀色 `#D97706` 太阳轨迹弧线以及深板岩 `#161920` 字体排版）：(1) **实时同步的 2D↔3D 建筑体量 CAD** — 互动式分屏或可折叠 2D 带尺寸标注平面图画布（首层 / 二层 / 屋顶平面标签页），用户可自由拖拽房间模块（起居厅、悬挑主卧翼、庭院泳池、下沉式客厅、厨房画廊、独立工作室副楼）、切换墙体开洞形式（清水混凝土实体墙 / 竖框玻璃幕墙 / 电动雪松遮阳百叶 / 开放露台）、调节屋顶悬挑出檐与女儿墙高度，并实时见证照片级 Three.js 3D 别墅零闪烁瞬时重建！支持 50 步撤销/重做；(2) **照片级程序化建筑 PBR 材质与场地环境** — 高 DPI 程序化 `CanvasTexture` PBR 贴图，细腻还原带拉杆孔的木模板清水混凝土、哑光多孔洞石、温润涂油雪松格栅、深色阳极氧化窗框竖梃、采用自定义 GLSL 编写动态水波与焦散着色器的镜面无边泳池、极简室内家具剪影（沙发、餐桌、雕塑感楼梯以及黄昏时自动点亮的暖光吊灯！）、雕塑感柏树/橄榄树丛以及阶梯状地形景观基底；(3) **真实天文太阳日照仪与自然采光照度求解器** — 基于真实球面天文学公式，精确计算任意纬度（`-55° → +60°`）、节气（`冬至 / 春秋分 / 夏至`）与太阳时（`05:30 → 20:30`）下的太阳方位角、太阳高度角、日照时长与入射太阳辐照度 (W/m²)。内置可开关的 **3D 天球日照轨迹穹顶**，在别墅上方勾勒发光逐时日位珠点，并支持直接绘制在室内地面上的实时**采光照度 Lux 与太阳得热热力图**模式；(4) **5 套完整建筑别墅预设**（`洞石庭院宅邸`、`悬崖悬挑地平线`、`北欧雪松松林隐居`、`荒漠夯土绿洲`、`海岸玻璃亭阁`）与 6 种专业镜头模式（`建筑首图视角`、`2D/3D 分屏 CAD`、`剖面剖切视图`、`屋顶正射平面`、`庭院人视角度`、`20 秒晨曦至暮色电影环绕`）；(5) **实时建筑工程与可持续性能面板** — 总建筑面积 (m²)、窗墙比 (%)、被动遮阳效率、预估年屋顶光伏发电量 (kWh)、建筑材料工程量清单 BOM（混凝土 m³、玻璃幕墙 m²、木材 m²、泳池蓄水量 L）以及预估造价构成明细；(6) **建筑空间环境声景（Web Audio）** — 细腻的庭院微风拂叶、轻柔的无边泳池水波拍岸与黄昏虫鸣环境音，配静音开关；(7) **多格式真实离线导出** — 20 秒晨曦至暮色日照弧线电影 `.webm` 视频（含环境声景！）、带尺寸标注的 2D 建筑蓝图 `.svg`、真实 **3D `.obj` 几何网格导出**、2x 建筑渲染大图 `.png`，以及 JSON 项目保存/加载。

- 目标受众：建筑师、房地产开发商、室内/空间设计师、绿色建筑可持续工程师以及建筑可视化工作室。
- 核心目标：交付一款令人惊叹的桌面级 3D 建筑 CAD 与日照分析工作站，兼具卓越的工程深度、沉静奢华的建筑美学以及真正可用的多格式专业导出能力。
- 品牌基调：博物馆级瑞士建筑软件气质——严谨克制的制图几何、温煦的地中海日光、利落精确的量化指标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将 28–36 个以上职责清晰的 TypeScript 模块架构于以下目录：src/cad/（villaTypes.ts、presets.ts 5 套完整多层别墅预设、geometrySolver.ts 参数化房间/楼板/竖梃/百叶/楼梯/泳池生成器、bomCalculator.ts 精确 m²/窗墙比/碳排/光伏收益工程计算器、store.ts 50 步撤销/重做状态管理器）、src/solar/（astronomy.ts 精确赤纬/时角/方位角/高度角天文算法、luxHeatmap.ts 真实网格采样采光照度与阴影比例求解器、heliodonDome.ts 3D Three.js 天球穹顶与太阳轨迹弧渲染器）、src/scene/（pbrTextures.ts 程序化木模板清水混凝土/洞石/雪松/灰泥/草坪法线与粗糙度贴图、poolShader.ts 动态 GLSL 水波与焦散着色器、villaMesh.ts 支持剖面裁剪平面的完整 3D 建筑模型含室内家具与黄昏建筑暖光照明、treesAndSite.ts 程序化阶梯地形与地中海柏树/橄榄树丛、skyAtmosphere.ts 动态瑞利散射黄金时刻至暮色天空穹顶、villaEngine.ts Three.js 60fps 主控引擎 + OrbitControls + preserveDrawingBuffer）、src/blueprint/（Blueprint2DCanvas.tsx 与 3D 实时同步的互动拖拽/缩放房间与墙体类型编辑器）、src/audio/（courtyardAudio.ts 程序化微风与泳池水波 Web Audio + MediaStreamDestination）、src/exporters/（objExporter.ts 真实 3D Wavefront .obj 生成器、svgBlueprintExporter.ts 带尺寸标注的 CAD .svg 生成器、webmDirectorExporter.ts 20 秒破晓至黄昏 .webm 电影录制器），以及 src/components/（TopBar.tsx、Viewport3D.tsx、SolarTimelineDeck.tsx、InspectorTabs.tsx、BomModal.tsx、ExportModal.tsx）。
  - 首屏预先定格在令人屏息的黄金午后太阳角度（16:15，36.5°N），呈现悬挑洞石与清水混凝土别墅在波光粼粼的 GLSL 无边泳池上投下锐利建筑阴影，精致的 3D 金色日照仪太阳轨迹弧横贯天际，室内暖光吊灯开始渐次点亮！
  - 在 1440x900、1920x1080 与 390x844 移动端运行全面 Playwright 验证，逐一检查全部 5 套别墅预设、2D↔3D 实时房间编辑、太阳时与纬度拖动、采光照度热力图开关、剖面剖切、6 种镜头预设、BOM 面板、撤销/重做，以及 OBJ/SVG/WebM 导出弹窗，确保零控制台或 WebGL 报错。

## 变量
- [STUDIO_NAME] — CAD 工作室品牌名（默认值：「曦纬 CAD」）。原创建筑 CAD 品牌名称
- [PROJECT_NAME] — 默认别墅项目名称（默认值：「洞石庭院宅邸 · 420 m² 别墅」）。初始别墅规格名称
- [LATITUDE_TAG] — 太阳位置标签（默认值：「36.5°N · 春分」）。场地纬度与节气徽章
- [ENGINE_SPEC] — 技术能力徽章（默认值：「2D↔3D CAD · 日照仪 · 照度分析」）。核心能力标签
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-architectural-villa-sun-path-cad（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-architectural-villa-sun-path-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
