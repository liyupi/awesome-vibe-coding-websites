> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# SVG 矢量图标编辑器工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为 [BRAND] 打造的精准深石墨色浏览器 SVG 矢量与几何图标编辑器（默认文档 '[DOC_NAME]'、'[GRID_SIZE]'）。它以瑞士制图工具般沉稳的仪器清晰感为设计基调（深碳炭黑、利落的细线分隔、电青色矢量选择手柄、干净的珊瑚色贝塞尔切线手柄），让用户直接在浏览器中进行真正的矢量编辑：画板平移/缩放（25%–1600%）并带像素网格、关键线参考线（圆形/方形/垂直/水平图标关键线）和像素标尺；选择/移动/缩放/旋转边界框；节点/钢笔工具，可拖拽贝塞尔路径锚点与三次控制手柄；参数化形状创建（矩形、椭圆、多边形、星形、直线、自由路径）；对齐与布尔运算可视化预览；完整图层树（重排、重命名、锁定、隐藏、复制、删除）；丰富的属性检查器（X/Y/W/H/旋转、纯色与线性渐变填充、描边宽度/端点/连接/虚线、圆角半径、不透明度）；50 步撤销/重做 + 键盘快捷键（V、P、R、O、L、G、⌘Z）；6 份精选可编辑矢量起始文档；实时多尺寸光学预览（16px/24px/48px/128px，浅色与深色底片上）；以及真正的离线导出（干净优化的 `.svg` 下载 + 实时代码检查器、React `.tsx` 图标组件复制、1x/2x/4x `.png` 画布导出，以及 JSON 项目持久化）。

- 受众：图标设计师、品牌设计师、前端工程师、设计系统维护者和独立 SaaS 创始人。
- 目标：交付一个真正可用、触感精准的矢量工作室，让每一次点击、手柄拖拽、图层开关和导出都能在离线状态下干净利落地正常工作。
- 基调：锐利的几何仪器感、暗室制图般的精准、清晰的等宽几何度量。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个纯 TypeScript 矢量场景图与命令历史引擎（src/engine/vectorModel.ts），支持 Rect、Ellipse、Polygon、Star、Line 和 Cubic Bézier Path 节点、完整的 SVG 序列化/压缩、React TSX 生成器、吸附到网格数学、对齐/分布操作，以及带 localStorage 持久化的 50 步不可变撤销/重做。
  - 在 src/content.ts 中预加载 6 个清晰、多层可编辑矢量文档：(1) Prism Aperture Mark（加载时默认，鲜艳的几何分层徽标），(2) Isometric Cube Badge，(3) Botanical Compass Emblem，(4) Precision Camera Shutter Icon，(5) Modular Wave Monogram，(6) 24px Navigation Glyph。
  - 渲染交互式 SVG 画板，带像素标尺、缩放/平移（滚轮 + Space-拖拽 + 工具栏缩放）、可切换的图标关键线（Icon Keyline）叠加层（圆形/方形/矩形安全区域）、清晰的青色变换边界框，带 8 个调整大小 + 旋转手柄，以及在切换到节点（Node）模式或双击路径时实时 Bézier 锚点/手柄编辑。
  - 实现真正的离线导出：实时干净的 SVG 代码抽屉，带复制/下载 `.svg`、复制 React `.tsx` 组件，以及离屏 Canvas 光栅化器导出清晰的 1x/2x/4x 透明 `.png` 文件。
  - 遵循 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 矢量编辑器品牌名称（默认：“Vectra”）。虚构的矢量工作室名称
- [DOC_NAME] — 默认作品标题（默认：“Prism Aperture Mark”）。初始预加载的几何作品名称
- [GRID_SIZE] — 默认画板网格标签（默认：“64×64 Vector Grid”）。坐标系说明文字
- [ACCENT_NAME] — 矢量手柄颜色标签（默认：“Electric Cyan”）。选择框强调色描述
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/svg-vector-icon-editor-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/svg-vector-icon-editor-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
