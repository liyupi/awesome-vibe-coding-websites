> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化置物架配置器

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
一款面向 [BRAND] 的参数化 Three.js 3D 模块化置物架与定制家具配置器，主打由 [CITY] 工作室匠心打造的 [SYSTEM_NAME] 系列（[LEAD_TIME]）。场景置身于沐浴日光的温暖北欧建筑灰泥室内空间，点缀陶土赤红、深森岩灰与拉丝黄铜五金；用户可自由调节精确宽度（120–360 cm）、高度（90–240 cm）、进深（30–48 cm）、立柱格数（3–6 列）以及层板节奏预设（建筑均分网格、黑胶唱片档案、不对称艺廊、低矮边柜），3D 置物架系统随之实时平滑重建。用户还可在 3D 画面中直接点击任意储物格，循环切换「开放格 → 铰链柜门 → 双抽屉」（支持开启「门板/抽屉开合演示」预览开关），切换 5 款程序化 PBR 木纹与哑光粉末喷涂饰面，开关毫米级尺寸标注叠层与精致软装道具（精装画册、粗陶花器、黑胶唱片），实时审阅结构承重评级与分项报价，并支持离线导出 3D 工作室 PNG 快照或可打印的 2D 毫米级生产制作规格单。

- 目标受众：DTC 定制家具品牌、室内建筑师、木作工坊以及打造高转化 3D 商品配置器的电商开发者。
- 核心目标：呈现一款美术馆级、真正参数化的 3D 家具配置器，兼具温润手作触感、即时透明的买家报价以及切实可用的离线规格单与 PNG 导出。
- 整体调性：温暖北欧建筑极简主义——沉静克制、触感温润、精密榫卯工艺、诚实材质表达、零视觉噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对资源路径在任意子路径下稳定加载。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 配置 `WebGLRenderer` 开启 `antialias: true`、`preserveDrawingBuffer: true`、`PCFSoftShadowMap`、`ACESFilmicToneMapping`，并在 WebGL 不可用时提供清晰的 Canvas2D 正立面降级视图——保持零控制台报错。
  - 在 `src/materials.ts` 中程序化生成 Canvas PBR 木纹与细腻哑光粉末喷涂材质贴图（带清晰多层板切边纹理的北欧桦木多层板、烟熏胡桃木、哑光陶土赤红、森绿鼠尾草粉末喷涂、暖调拉丝铝）。
  - 在 `src/content.ts` 中集中维护品牌变量、饰面材质定义、层板节奏预设、单价计算公式、结构承重工程规则与默认软装陈列布局。
  - 在 `src/audio.ts` 中通过 Web Audio API 合成细腻可选的轻木敲击与柜门卡扣轻响（仅在用户交互后初始化，由顶栏开关控制静音/开启），并同时支持离线高 DPI 3D PNG 快照下载以及整洁的 `@media print` / 离线 Canvas 2D 毫米级生产制作规格单导出。

## 变量
- [BRAND] — 家具工作室品牌名（默认：“北构木作”）。虚构的建筑感家具品牌名称
- [SYSTEM_NAME] — 模块化置物架系列名（默认：“一号墙面系统”）。展示于顶栏与规格单上的产品系列名称
- [LEAD_TIME] — 生产交付周期文案（默认：“12 个工作日内发运”）。展示于实时报价旁的工期提示
- [CITY] — 设计工作室所在城市（默认：“哥本哈根”）。展示于制作规格单上的工坊城市署名
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/3d-modular-shelving-configurator（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
