> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 地形路线规划器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个精准的瑞士制图风格 Three.js 3D 地形地貌与路线规划工作区，面向 [BRAND]，预加载 [ROUTE_NAME]，横跨 [REGION_TITLE]，起点海拔为 [BASE_ELEVATION_M]。整体采用清爽的日光探险纸张质感，搭配高山松绿、测量朱红与冰川蓝点缀；用户可环绕一个程序化生成的 3D 位移高程山体，该山体以动态等高线渲染，并提供可选的坡度陡峭度叠加层与实时定向太阳角度阴影（Dawn → Alpine Noon → Golden Hour → Night Contour）。用户可在 4 个程序化生成的山体之间切换，点击 3D 地形以追加/撤销航点，航点会干净地贴合到网格表面；拖动底部 SVG 海拔剖面以让实时 3D 信标沿轨迹滑行；查看实时距离/爬升/下降/最陡坡度/预计时间遥测数据；并离线导出高 DPI 3D 路线卡片 PNG 或有效的 GPX 文件。

- 受众：越野跑者、高山徒步者、骑行者、户外装备品牌、地图初创公司以及制图爱好者。
- 目标：交付一个非凡的、可立即交互的 3D 地形仪器，具备地道的制图工艺以及真正可离线使用的路线卡片 + GPX 工具。
- 基调：瑞士高山制图——清爽、权威、明亮、触感强、深度工程化。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源始终可靠加载。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，启用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap，并在 WebGL 不可用时提供清晰的 Canvas2D 地形图后备方案——零控制台错误。
  - 在 src/terrain.ts 中为 4 个不同区域（Alpine Twin Peaks、Volcanic Caldera Ridge、Coastal Fjord Pass、High Desert Mesa）生成确定性的多倍频分形高程高度场，并将清晰程序化等高线 + 高程着色 / 坡度热力图 CanvasTextures 覆盖到高密度 PlaneGeometry 网格上，网格框定在干净的剖面地质基座上。
  - 在 src/content.ts 中集中管理品牌变量、区域元数据、精选默认多航点路线、配速预设（Trail Run、Fast Hike、Alpine Trek）和太阳预设。
  - 实现真正的离线高 DPI 3D 地形路线海报 PNG 导出（结合 3D 地形快照 + 高程剖面 + 路线指标页眉）和有效的可下载 .gpx XML 导出。

## 变量
- [BRAND] — 地图应用品牌（默认：“CairnTopo”）。虚构的户外制图品牌名
- [ROUTE_NAME] — 默认精选步道线路（默认：“Valora Alpine Traverse”）。预加载的多航点线路标题
- [REGION_TITLE] — 主要地形山体名称（默认：“Valora Massif”）。精选山地区域标签
- [BASE_ELEVATION_M] — 山谷基准海拔标签（默认：“1,180m”）。步道起点海拔徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-topographic-route-planner（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
