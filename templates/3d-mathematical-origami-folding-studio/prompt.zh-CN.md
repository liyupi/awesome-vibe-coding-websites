> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 数学折纸折叠工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个极致触感、数学严谨的 3D 数学折纸工作室，以 '[MODEL_TITLE]'（'[MATH_TAG]'、'[EXPORT_SPEC]'）作为开场。将工作室置于宁静的日光桧木与温暖档案石制图台面上（`#F5F2EB` 温暖的日式工作室纸张浅色界面、朱红山折线 `#DC2626`、靛蓝谷折线 `#2563EB`、深墨色 `#18181B` 字体排版）：(1) **6 个真正的分层刚性折叠 3D 折纸模型**，由干净的多面体多边形网格构建，具有独特的双面正面与背面纸张材质（通过干净的微小法线分离 / 自定义双面着色实现零 Z-fighting！）围绕真实的数学折痕轴平滑旋转：`01: Deployable Miura-Ori Tessellation`（精确解析的 Kawasaki-Maekawa 刚性折叠数学，将 6×6 平行四边形晶格从平面纸张平滑压缩/展开为紧凑的折叠包！）、`02: Classic Crane (Orizuru)`（多步骤鸟基础折叠序列，最终以 100% 轻柔拍动的翅膀收尾！）、`03: Blooming Geometric Lotus`（同心径向花瓣折叠开合）、`04: Waterbomb Accordion Dome`（弯曲的同向/反向刚性镶嵌）、`05: Architectural Pleated Vault`（折叠板结构壳体）以及 `06: Classic Folded Sailboat`；(2) **实时同步的 2D 山/谷折痕图案图（`SVG/Canvas`）**——停靠在旁边或干净地叠加显示，带有清晰的红色虚线山折线（`M`）、蓝色点划线谷折线（`V`），当用户拖动 `Fold Progress (0% → 100%)` 或通过 `Step 1 → Step N` 逐步推进时，实时高亮当前活动的折叠折痕，并附有简洁的几何说明（`Flat-Foldability Check: Maekawa M−V = ±2 ✓`、`Facet Count`、`Deployment Area Ratio %`、`Dihedral Angle °`）！；(3) **8 种手工程序化纸张饰面（高 DPI 纤维 `CanvasTexture` + 凹凸/粗糙度）**——`Vermilion & Gold Foil`、`Indigo Yuzen Washi`、`Unbleached Kozo Fiber`、`Swiss Cobalt & Ivory`、`Matcha Botanical Specks`、`Brushed Copper Foil`、`Drafting Blueprint Grid` 和 `Iridescent Pearl`——外加独立的背面颜色与细微折痕辉光线框开关；(4) **触感程序化纸艺拟音（Web Audio）**——逼真的清脆干燥滤波噪声纸张折痕沙沙声与平滑骨刀滑动低语声，由折叠速度动态调制（带静音开关）；(5) **18 秒展开至雕塑电影导演与 4 个摄像机**（`Sunlit Desk Hero`、`Overhead Flat Crease Alignment`、`Low Grazing Fiber Macro`、`18s Origami Fold Film`）；以及 (6) **真正的多格式导出**——18 秒折纸折叠电影 `.webm` 影片（带触感纸张拟音！）、**可打印的 2D 山/谷折痕图案 `.svg`**（可直接打印并手工折叠！）、**3D `.obj` 折叠雕塑网格**，以及 2x 工作室静帧 `.png` 导出。

- 受众：折纸艺术家、数学家、计算设计师、航空航天/机器人工程师、教育工作者和纸艺爱好者。
- 目标：交付一个明亮、触感十足的 3D 折纸实验室，在其中拖动 0%→100% 能让真实的和纸面片毫不费力地铰接成复杂的雕塑，并与可打印的山/谷折痕图 1:1 同步。
- 基调：京都纸艺工作室遇上 ETH 计算几何：日光桧木、纤维手工和纸、锐利清晰的山/谷制图标记。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/origami/ 下架构 28–36+ 个模块化 TypeScript 文件（models.ts 包含 6 个真正的数学刚性折叠模型，具备解析运动学——Miura-Ori 精确二面角公式、Crane 多步铰链树 + 翼瓣、Lotus 径向花瓣、Waterbomb 手风琴镶嵌、Pleated Vault、Sailboat——每个模型同时导出折叠 t∈[0,1] 时的 3D 顶点/面状态，以及精确的 2D 山/谷折痕图 + 步骤注释！，papers.ts 包含 8 种日本和纸/箔纸/牛皮纸正反面程序化 CanvasTexture 纤维与凹凸生成器，foldMath.ts 包含展开面积比、面/折痕数量与 Maekawa/Kawasaki 遥测），src/scene/（paperMesh.ts 干净的双面非 Z-fighting 多面 BufferGeometry，带清晰发光的折痕线叠加与微妙的纸张半透明感，studioDesk.ts 阳光照射的桧木制图垫与柔和的方向性窗户阴影，origamiEngine.ts Three.js 60fps 循环、4 个相机、18s 折叠/展开电影导演与 preserveDrawingBuffer），src/audio/（paperAudio.ts 速度调制的滤波纸张沙沙声与骨制折痕工具折痕拟音，带 MediaStreamDestination），src/exporters/（svgCreaseExporter.ts 可打印的山/谷折痕 .svg 生成器，objExporter.ts 3D 折叠 .obj 网格导出器，webmOrigamiFilm.ts），以及 src/components/（TopBar.tsx、OrigamiViewport.tsx、CreaseDiagram2D.tsx、CraftInspector.tsx、FoldTimeline.tsx、ExportModal.tsx）。
  - 打开时预先构图在明亮阳光书桌的 3/4 英雄视角，展示雕塑般的朱红与金箔 Miura-Ori 镶嵌（或经典 Crane），折叠至 68% 的中段雕塑状态，温暖掠射阴影横跨纤维和纸面，同时清晰的红/蓝 2D 山/谷折痕图在侧面板中整齐发光！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试全部 6 个折纸模型、拖动折叠进度 0%→100%、逐步浏览编号折叠步骤、全部 8 种和纸饰面、折痕线框切换、18s 影片播放，以及可打印 SVG / OBJ / WebM 导出模态框，且控制台或 WebGL 错误为零。

## 变量
- [STUDIO_NAME] — 折纸工作室品牌（默认：“Orikami”）。虚构的纸艺工作室名称
- [MODEL_TITLE] — 默认折纸雕塑（默认：“Miura-Ori Tessellation · 48 Facets”）。初始加载的纸雕塑
- [MATH_TAG] — 运动学徽章（默认：“Rigid-Fold Kinematics · 2D↔3D Creases”）。数学亮点标签
- [EXPORT_SPEC] — 导出格式徽章（默认：“Printable Crease SVG · OBJ · WebM”）。支持的导出格式标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-mathematical-origami-folding-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-mathematical-origami-folding-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
