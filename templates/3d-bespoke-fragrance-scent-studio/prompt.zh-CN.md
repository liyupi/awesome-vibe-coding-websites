> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 定制香水调香工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个为 [CITY] 的 [BRAND] 打造的丝绒奢华 Three.js 3D 定制香水工作室，预置 '[EDITION_NAME]'（[BATCH_CODE]）。舞台置于深茄紫-黑曜石色调之中，由温暖的烟熏琥珀轮廓光和植物玫瑰铜点缀照亮，一座雕塑般的程序化 3D 凹槽玻璃香水瓶居于舞台中央，配有滚花实心黄铜瓶盖和闪烁的内部香水液体，周围环绕着细微升腾的雾气微粒。访客通过交互式三层嗅觉金字塔选择前调、中调和基调植物香调及强度权重来调配其定制配方——实时观看 3D 液体色调、折射辉光和实时五轴 SVG 香气雷达（Woody、Citrus、Floral、Smoky、Fresh）平滑变形——通过 CanvasTexture 将雕刻羊皮纸瓶身标签实时定制到 3D 香水瓶上，切换浓度（Eau de Toilette / Eau de Parfum / Extrait 30%）和瓶身尺寸（50ml / 100ml）并实时显示奢华礼盒定价，以及导出离线 2x 定制配方卡 PNG。

- 受众：奢华香水品牌、定制化妆品 DTC 品牌、美妆电商工作室和体验式产品设计师。
- 目标：唤起高级香水的感官魅力与玻璃和黄铜材质的触感真实感，同时提供真正的交互式定制和可分享的离线配方卡。
- 基调：仪式感、静谧奢华、植物学精准、温暖编辑式精致。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对路径始终能干净地解析。
  - 在 src/main.tsx 中直接导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，启用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供清晰的 Canvas2D 玻璃香水瓶回退方案——控制台零错误。
  - 建模一个精致的程序化 3D 凹槽玻璃香水瓶（厚重的玻璃底座、垂直建筑感凹槽、MeshPhysicalMaterial 透射/清漆高光、独立的内部着色香水液体体积带弯月面边缘、金属雾化器颈圈、细长吸管，以及滚花重型拉丝黄铜磁吸瓶盖），并通过 CanvasTexture 渲染一个实时清晰的羊皮纸正面瓶身标签，显示 [BRAND]、自定义 [EDITION_NAME]、浓度和 [CITY]。
  - 在 src/content.ts 中集中管理品牌变量、4 个精选调香大师预设配方、12 种植物成分（4 种前调、4 种中调、4 种基调）及其十六进制色调贡献和 5 轴嗅觉向量、浓度/容量定价以及礼盒选项。
  - 实现离线 2x 高 DPI 定制配方与 3D 香水瓶卡片 PNG 导出，结合捕获的 3D 香水瓶渲染、嗅觉金字塔香调列表、5 轴雷达图和自定义批次印章。

## 变量
- [BRAND] — 香水世家名称（默认：“Maison Vesper”）。虚构的奢华香水品牌名称
- [EDITION_NAME] — 默认定制香氛标题（默认：“Oud & Bergamot”）。自定义香氛名称，实时印在 3D 玻璃瓶标签上
- [BATCH_CODE] — 瓶身批次铭文（默认：“NO. 07 · EXTRAIT”）。瓶身标签上的简短雕刻副行
- [CITY] — 工坊城市署名（默认：“Grasse”）。瓶身标签和配方卡上的香水工坊城市
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-bespoke-fragrance-scent-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-bespoke-fragrance-scent-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
