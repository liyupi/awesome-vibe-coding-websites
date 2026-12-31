> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 奢华模块化组合沙发空间工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容值，其余所有结构、样式与交互细节保持不变。

## 简介
面向位于 [CITY] 的手工模块化沙发设计工坊 [BRAND] 打造的博物馆级 Three.js 3D 建筑感客厅空间配置器。访客可在阳光洒落的洞石美术馆空间内，通过磁吸网格吸附、程序化 PBR 织物材质、实时地面激光尺寸标尺、可调日光角度以及一键 JSON 与可打印 PDF 规格报价单，自由拼装与定制 [COLLECTION_NAME] 系列组合沙发。

- 目标受众：室内建筑师、住宅空间规划师，以及为当代起居空间定制模块化沙发的挑剔业主。
- 核心目标：让客户直接在浏览器内按真实房间比例配置沙发占地尺寸、在真实动态日光下对比触感面料、校核通道净距，并导出分项明细工坊报价单。
- 视觉与文案语气：建筑感、宁静克制、富有触感的意式编排奢华——克制雅致的字体排印、温润石灰岩与陶土材质感、毫米级空间精度、零促销噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保生产包可在任意静态子路径下正常加载且不包含 source map。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cormorant-garamond`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在 `tailwind.config.js` 中分别映射为 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部工坊文案、品牌默认值、货币格式、模块目录参数、面料规格、光影预设、布局预设及报价免责声明集中存放在单一文件 `src/content.ts` 中，确保修改变量即可同步更新全部界面、提示与导出文档。
  - 配置 Three.js `WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' })`，设置 `outputColorSpace = THREE.SRGBColorSpace`、`toneMapping = THREE.ACESFilmicToneMapping`、`toneMappingExposure = 1.08` 与 `PCFSoftShadowMap`。严禁使用 `HalfFloatType`、`PMREMGenerator`、`RoomEnvironment` 或外部 HDRI 文件，确保无头 Chromium 与所有桌面/移动 GPU 均稳定输出明亮通透、无黑屏故障的渲染画面。
  - 将程序化 3D 模块清晰拆分为：`src/three/sofaGeometry.ts`（雕塑感圆角倒角软包靠垫 `BufferGeometry` 生成器、`TubeGeometry` 法式滚边缝线环、腰靠抱枕、贵妃榻折叠针织盖毯、竖槽洞石边几与内凹烟熏橡木底座）、`src/three/materials.ts`（为四款面料、哑光洞石、威尼斯石灰灰泥、烟熏胡桃木、手工编织地毯与拉丝黄铜生成 512x512 无缝程序化 `CanvasTexture` 漫反射、凹凸与粗糙度贴图）、`src/three/roomStudio.ts`（采光建筑 L 型墙面、摆放陶瓷器皿的拱形艺廊壁龛、带斜射百叶日光条纹投影的哑黑青铜格栅落地窗框、洞石地面与可切换编织地毯），以及 `src/three/laserRulers.ts`（地面建筑激光尺寸线、延伸刻度线、通行净距外框以及高 DPI Canvas 精灵尺寸标注）。
  - 在 `src/index.css` 中编写专用 `@media print` 打印样式表，打印时自动隐藏交互式 3D 视口控件与浮动抽屉，清晰呈现高对比度单页 A4/Letter 建筑规格报价单，包含实时捕获的 3D 视口截图、带精确尺寸的动态 SVG 顶视平面图、面料色卡与分项价格清单。

## 变量
- [BRAND] — 家具设计工坊名称（默认：「素筑米兰」）。虚构建筑家具工坊名称，展示于顶部字标、画布角标与规格报价单。
- [COLLECTION_NAME] — 模块化沙发系列名称（默认：「布雷拉模块化系统」）。核心组合沙发产品线名称，展示于工作室副标题与明细报价表头。
- [CITY] — 工坊所在城市（默认：「米兰」）。展示于产地标识与规格说明书。
- [CURRENCY] — 报价货币代码（默认：「USD」）。用于模块卡片、实时总价胶囊及导出 JSON/PDF 报价单的货币符号与格式（USD 或 EUR）。
- [SHOWROOM_ADDRESS] — 展厅街道地址（默认：「布雷拉区索尔费里诺大道 18 号」）。打印于建筑规格报价单页脚的虚构展厅地址。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接并指向 https://vibefather.ai/t/3d-luxury-modular-sectional-sofa-studio（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面内容；布局、色彩、字体与动效保持原规范不变。
请将全部文案、素材路径与链接按区块键名统一存放在单一内容文件中（例如 `src/content.ts`），以便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-luxury-modular-sectional-sofa-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
