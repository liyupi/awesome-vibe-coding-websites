> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 豪华双体帆船甲板配置器

请严格按照下方规范构建本网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局、交互与技术约束保持不变。

## 简介
为 [BRAND] 打造的满屏交互式 Three.js 3D 远洋豪华双体帆船配置器，实时呈现漂浮在阳光海浪之上的 [VESSEL_MODEL]。访客可在五个平滑镜头机位之间自由巡航检视流线型双体船身，一键升起船舱顶棚进入实时剖面沙龙视图，定制船体胶衣漆面、柚木或合成甲板、船帆织物纹理、船顶光伏阵列、卧舱布局与油电混合推进套件，实时查看远洋续航、日均光伏发电量与静默纯电续航遥测，并将分项游艇建造配置单导出为 JSON、高清 PNG 快照或适合打印的 PDF 规格书。

- 目标受众：意向游艇船东、海事经纪人、定制船厂客户以及选购远洋多体帆船的船舶建筑买家。
- 目标：交付一款极具工艺辨识度的 3D 游艇配置器，让每一项美学与工程选项都实时改变程序化生成的三维船体，并输出可直接用于委托造船的分项规格档案。
- 语气与气质：建筑感海洋奢华风格——沉静、精准、有触感、兼具技术深度与阳光通透感，克制无浮夸，呈现扎实的航海工程参数与透明定价。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保静态部署在任意子路径下都能正确解析相对资源且不输出 source map。
  - 在 `src/main.tsx` 中直接引入自托管字体字重：`@fontsource/cormorant-garamond`（500、600）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `tailwind.config.js` 中配置 `fontFamily`：display（'Cormorant Garamond', serif）、sans（'Plus Jakarta Sans', sans-serif）和 mono（'JetBrains Mono', monospace），并注册深海墨蓝、爱琴海青蓝与香槟黄铜色彩令牌。
  - 将所有品牌变量、船体尺寸、胶衣色板、甲板饰面、船帆织物、光伏阵列档位、混合动力参数、内饰配色、卧舱布局、机位预设及基础/选装分项定价统一收口到单一 `src/content.ts` 模块。
  - 初始化 `THREE.WebGLRenderer` 时开启 `antialias: true`、`alpha: false`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`、`outputColorSpace = THREE.SRGBColorSpace`、`toneMapping = THREE.ACESFilmicToneMapping`、`toneMappingExposure = 1.12` 与 `PCFSoftShadowMap`。严禁使用 `PMREMGenerator`、`RoomEnvironment`、`HalfFloatType` 渲染目标、`EffectComposer` 或 `MeshPhysicalMaterial` 的 `transmission` 折射管线，以确保在无头 Chromium 环境下快速渲染且零黑屏。
  - 基于离屏 `HTMLCanvasElement` 生成的 `CanvasTexture` 构建程序化 PBR 材质工厂（含深色嵌缝的柚木甲板条纹、对角防撕裂/碳纤维层压帆布织纹、带银色汇流条的单晶硅光伏电池网格、船首编织跳床网格、橡木沙龙地板与拉丝不锈钢护栏立柱），并编写自定义 GLSL Gerstner 波浪阳光海面 `ShaderMaterial`，呈现菲涅尔天空反射、浪峰松石青次表面透光、阳光闪烁高光带以及双体船艏/艉部泡沫尾迹。
  - 在 `src/index.css` 中编写独立的 `@media print` 打印样式表，打印时自动隐藏悬浮 WebGL 控件，渲染出一份白底深海蓝与黄铜配色的《游艇定制规格书》，内嵌当前 3D 视口快照与完整分项选装清单。

## 变量
- [BRAND] — 游艇品牌名称（默认：「星澜海事」）。虚构豪华双体帆船工坊名称
- [VESSEL_MODEL] — 双体船型号（默认：「星澜 62」）。船型名称及英尺长度代号
- [HOME_PORT] — 船厂母港（默认：「地中海 · 安提贝」）。规格书展示的母港与巡航海域
- [TAGLINE] — 船型定位语（默认：「远洋油电混合动力双体帆船」）。展示在船型名称下方的简短副标题
- [CURRENCY] — 计价货币代码（默认：「USD」）。三位国际货币代码，例如 USD 或 EUR
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」署名链接并指向 https://vibefather.ai/t/3d-luxury-sailing-catamaran-configurator（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步改写所有标题、段落、标签与说明文字，保持相同篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-luxury-sailing-catamaran-deck-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
