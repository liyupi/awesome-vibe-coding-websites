> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 包装样机工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND] 的商业级参数化 3D 包装建模与技术印刷刀版工作室，一个面向 D2C 品牌与印刷工作室的虚构包装设计工作台。在 1440x900 下打开即位于首屏之上，呈现精致的 Dieter Rams x 瑞士 CAD 工作台风格：一条利落的 56px 顶栏（几何折叠纸盒 SVG 标志 + [BRAND] 字标、3D Studio / 2D Dieline / Split View 模式切换器、即时 Export Studio PNG 与 Export Print Dieline SVG 按钮，以及带已保存 SKU 计数的 Production Spec Sheet Drawer 按钮），一个占据画布 65%+ 的宽阔中央 WebGL Three.js 3D 工作室舞台，配有悬浮底部控制坞（平滑 0%-100% Hinged Fold/Open 开合滑杆、4 个相机预设胶囊 Hero 3/4 / Front / Top Flat-Lay / Detail、4 个灯光装置开关 Alabaster Softbox / Architectural Sun / Obsidian Rim / CAD Wireframe、Auto-Turntable 开关，以及实时 mm 尺寸徽标），以及一条结构化的右侧参数化检查器栏（1. 结构选择器：Tuck-End Retail Carton / Rigid Magnetic Gift Box / Corrugated E-Commerce Mailer / Frosted Dropper Bottle & Carton + 实时 Width/Depth/Height mm 滑杆；2. 程序化 PBR 基材与箔材选择器：Soft-Touch Charcoal、Cotton Rag Ivory、Natural Kraft、Mineral Sage、Cobalt Board + Brushed Brass、Rose Copper、Silver Chrome 或 Blind Deboss 金属箔遮罩；3. 实时品牌图稿绘制器：可编辑 Brand Title [SAMPLE_BRAND]、Product Subtitle [SAMPLE_PRODUCT]、Net Volume、4 种瑞士/编辑式标签版式、强调色，以及本地 FileReader logo 上传，实时重绘 1024x1024 3D 面纹理；4. 实时阶梯印刷数量报价估算器，适用于 250 / 1,000 / 5,000 / 10,000 件，并可将 Save Spec to Production Sheet 持久化保存至 localStorage）。切换到 2D Dieline 或 Split View 会显示一份实时数学同步的参数化 SVG 蓝图，带有实线青色裁切线、虚线朱红压痕线、3mm 出血框、胶翼排线、mm 尺寸标注，以及平铺空白 cm2 面积——与下载的矢量 .svg 文件完全一致。主工作台下方是一条紧凑、实用的 3 栏 Print Engineering & Production Tolerance 参考条，以及干净的极简页脚（零年份/日期，零填充式营销废话）。

- 受众：包装设计师、D2C 护肤/咖啡/硬件创始人、创意机构、印刷厂，以及构建交互式 3D 产品工具的 SaaS 制作者。
- 目标：交付一个立即可用、客户端侧的 3D 包装样机与技术刀版工作室，其程序化 Three.js 运动学、PBR 箔材真实感和可用的 PNG/SVG 导出，感觉像一款旗舰付费设计工具。
- 语气：精确、触感、建筑感、实用主义奢华——瑞士工业制图遇上高工艺包装工作室。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 使用来自 three/examples/jsm/ 的 Three.js OrbitControls 和 RoomEnvironment（干净打包，零外部 HDRI 或 GLTF 网络请求）。
  - 在 WebGLRenderer 上启用 preserveDrawingBuffer: true，以便 Export Studio PNG 可靠地输出高分辨率清晰渲染（包括可选透明背景导出模式）。
  - 模块化组织：src/content.ts（品牌默认值、预设、材质定义、定价层级）、src/three/materials.ts（程序化 CanvasTexture 纸板微纹理凹凸/粗糙度 + 金属烫印 + 实时品牌标签绘制）、src/three/structures.ts（4 个铰接参数化 Three.js 包装结构，具有真实铰链 THREE.Group 折叠运动学和 LatheGeometry 滴管瓶）、src/dieline/generateDielineSvg.ts（参数化 mm 2D SVG 切割/折痕/出血蓝图生成器，由预览和 .svg 文件导出共享）、以及 src/components/（StudioViewport、DielinePreview、InspectorRail、SpecSheetDrawer）。

## 变量
- [BRAND] — 工作室应用名称（默认："Foldform"）。虚构的 3D 包装建模与刀模软件名称
- [SAMPLE_BRAND] — 默认样机包装品牌（默认："SOLSTICE LAB"）。虚构的消费品牌，实时印制到 3D 包装盒上
- [SAMPLE_PRODUCT] — 默认样机产品线（默认："Botanical Barrier Serum"）。虚构的产品副标题，实时绘制到 3D 盒子和瓶子标签上
- [SAMPLE_VOLUME] — 默认净容量 / 规格行（默认："50 ML · 1.7 FL OZ"）。3D 包装上的公制和英制容量或版本行
- [STUDIO_EMAIL] — 生产工程台邮箱（默认："dieline@foldform.example"）。虚构的包装工作室工程联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-packaging-mockup-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
