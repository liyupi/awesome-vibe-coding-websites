> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 模块化置物架配置器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个参数化 Three.js 3D 模块化置物架与家具配置器，面向 [BRAND]，主打在 [CITY]（[LEAD_TIME]）打造的 [SYSTEM_NAME]。场景置于阳光充足的温暖北欧建筑石膏房间内，点缀赤陶土（terracotta clay）、深森林石板色（deep forest slate）与拉丝黄铜五金，用户可精确调整宽度（120–360 cm）、高度（90–240 cm）、深度（30–48 cm）、列数（3–6）以及层板节奏预设（建筑网格 Architectural Grid、黑胶档案 Vinyl Archive、非对称画廊 Asymmetric Gallery、低矮餐边柜 Low Credenza），同时 3D 置物架系统会实时流畅重建。用户可在 3D 中点击任意层架格，循环切换 开放格 → 柜门 → 双抽屉（配有“Animate Doors/Drawers”预览开关），切换 5 种程序化 PBR 木饰面与哑光粉末涂层饰面，开关毫米尺寸标注与风格化房间道具（艺术书籍、炻器花瓶、黑胶唱片），查看实时承重等级 + 逐项报价，并可离线导出 3D 工作室 PNG 快照或可打印的 2D 毫米级制造规格表。

- 受众：定制家具 DTC 品牌、室内建筑师、木工工作室，以及构建高转化 3D 产品配置器的电商开发者。
- 目标：展示一个博物馆级、真正参数化的 3D 家具配置器，兼具可触摸的工艺感、即时的买家透明度，以及真实的离线规格表 + PNG 导出。
- 基调：温暖北欧建筑极简主义——平静、可触摸、精密榫接、诚实材料、零视觉噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源可在任意子路径下工作。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，启用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供干净的 Canvas2D 高程回退——零控制台错误。
  - 在 src/materials.ts 中生成程序化 Canvas PBR 木纹和微妙的哑光粉末涂层纹理（Nordic Birch Plywood，带可见的胶合板边缘层压、Smoked Walnut、Matte Terracotta Clay、Forest Sage Powder-Coat、Brushed Warm Aluminum）。
  - 在 src/content.ts 中集中管理品牌变量、饰面定义、节奏预设、单价公式、结构载荷工程规则和默认装饰布局。
  - 在 src/audio.ts 中通过 Web Audio API 合成微妙的可选木质敲击声 / 柔和柜门锁扣咔嗒声（在用户手势时初始化，通过顶部栏开关静音/取消静音），并包含离线高 DPI 3D PNG 快照下载和干净的 @media print / 离线 Canvas 2D 毫米制造规格表导出。

## 变量
- [BRAND] — 家具工作室品牌（默认：“Nordframe”）。虚构的建筑家具品牌名
- [SYSTEM_NAME] — 模块化搁架系列名称（默认：“System 01 Wall”）。产品系列标题，显示在顶部栏和规格表中
- [LEAD_TIME] — 生产交付周期文案（默认：“Ships in 12 business days”）。实时价格报价旁的交付周期说明
- [CITY] — 设计工作室所在城市（默认：“Copenhagen”）。制作规格表上的工作室城市署名
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-modular-shelving-configurator（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
