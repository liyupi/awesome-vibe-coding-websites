> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Apparel Mockup Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的交互式 Three.js 3D 服装与周边产品样机工作室，用于展示 [COLLECTION_NAME]（[CITY]），并带有可实时自定义的胸前图案 '[GRAPHIC_HEADLINE]'。整体风格采用清爽的建筑感日光混凝土质感，搭配醒目的国际钴蓝与酸性黄绿色精密控件；用户可以环绕并查看四件程序化雕塑式 3D 服装（Heavyweight Hoodie、Boxy Tee、Structured Cap、Canvas Tote），它们带有程序化棉质抓绒/针织凹凸织纹、实时服装配色色板、实时胸前/背部图案编辑器（自定义文字、字体样式、内置矢量标记，或上传本地 PNG/SVG 文件并映射到 CanvasTexture）、印花工艺选择器（Screen Print / Puff Ink / Embroidery sheen）、相机角度预设、批发单价计算器，以及真正的离线高 DPI PNG 样机导出（Studio Backdrop 或 Transparent Alpha）。

- 受众：街头服饰创始人、DTC 服装品牌、独立设计师、活动组织者和创意机构，用于预览周边产品发售并生成商店摄影图。
- 目标：交付一个具有触感、具备商业实用性的 3D 周边产品工作室，它在第一帧就看起来像旗舰级设计工具，并能离线生成真正可用于生产的样机 PNG。
- 基调：编辑式街头服饰工作室风格，清爽的瑞士工业精密感，注重触感，零噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/syne（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源在任何位置都能干净地解析。
  - 直接在 src/main.tsx 中导入 @fontsource/syne（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，使用 antialias: true、alpha: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供清晰的 Canvas2D 回退——零控制台错误。
  - 生成程序化织物编织凹凸/粗糙度 CanvasTextures（480gsm French Terry Fleece、260gsm Heavy Jersey、Twill Cap Cotton、Heavy Duck Canvas），并实时将实时图稿/排版/上传的徽标合成到高分辨率服装 UV CanvasTextures 上，以便导出保持 100% 同源不受污染。
  - 在 src/content.ts 中集中管理品牌变量、服装配色方案、内置矢量图形图章、印花技术定价层级和光照预设。
  - 包含一个干净的 @media print 生产 tech-pack 样式表，以及支持 Studio Cyclorama 和 Transparent PNG 两种模式的离线 2x PNG 样机下载。

## 变量
- [BRAND] — 服装空白样工作室名称（默认：“Loomform”）。虚构的周边空白样或工作室平台名称
- [COLLECTION_NAME] — 当前发售或套装标题（默认：“Heavyweight Drop 01”）。当前服装胶囊系列的页眉胶囊标签
- [GRAPHIC_HEADLINE] — 默认胸前图案文字（默认：“STUDIO 04”）。在 3D 服装胸前实时渲染的短粗体文字
- [CITY] — 工坊城市署名（默认：“Portland”）。服装领标和规格表上的城市署名
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-apparel-mockup-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-apparel-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
