> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 交互式日式枯山水禅意庭院

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容值，其余所有结构、样式与交互细节保持不变。

## 简介
面向 [BRAND] 打造的冥想级触感 Three.js 3D 日式枯山水砂石禅意庭院工作室，呈现 [GARDEN_NAME]。访客可直接在动态高度图砂砾床面上实时耙刻多齿波纹与绕石同心涟漪，摆放并旋转程序化生成的风化玄武岩、丝绒苔藓岛与雪见石灯笼，切换四季昼夜氛围，开启纯 Web Audio 程序化竹制鹿威敲击与耙砂声景，并离线导出 2x 高清和纸装裱 PNG 禅意明信片。

- 目标受众：设计师、创意技术开发者、正念冥想爱好者以及建筑美学推崇者，寻求一处静谧、富有触感的 3D 交互禅意空间与视觉明信片工坊。
- 核心目标：交付一款开屏即玩、物理质感逼真的 3D 耙砂与置石冥想工作室，兼具流畅 60fps 高度图实时形变、雕塑感斜射光影、舒缓程序化声学体验与清晰离线 2x PNG 明信片创作能力。
- 视觉与文案语气：沉静、克制、侘寂匠心触感——温润手工和纸、炭化桧木与墨石对比、低调苔绿与朱砂落款印章点缀、充裕宁静留白。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/shippori-mincho (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态子路径部署清晰可靠且不包含 source map。
  - 在 `src/main.tsx` 中引入自托管 OFL 字体 `@fontsource/shippori-mincho`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在 `tailwind.config.js` 中分别映射为 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部界面文案、默认俳句诗行、备选明信片诗句、氛围预设、耙具参数、庭院造景物件规格及品牌变量统一集中于单一文件 `src/content.ts`。
  - 配置 Three.js `WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' })`，设置 `outputColorSpace = THREE.SRGBColorSpace`、`toneMapping = THREE.ACESFilmicToneMapping`、`toneMappingExposure = 1.05` 与 `PCFSoftShadowMap`。严禁使用 `HalfFloatType`、`PMREMGenerator`、`RoomEnvironment` 或外部 HDRI 文件，确保无头 Chromium 与各类桌面/移动浏览器稳定渲染明亮通透画面且无黑屏 WebGL 故障。
  - 将实时 3D 架构清晰拆分为：`src/three/sandEngine.ts`（覆盖 12.0m x 8.8m 的 240x180 高密度动态 `Float32Array` 高度图砂面、实时指针/触控沿切向多齿正弦雕刻与两侧砂脊守恒堆高、同心绕石涟漪生成器、高斯平砂板抹平、局部脏矩形解析有限差分法线更新、顶点色沟壑微环境光遮蔽着色、撤销/重做高度图快照、程序化预耙仪式感纹样预设，以及 3D 木质砂耙光标模型）、`src/three/gardenObjects.ts`（程序化多层噪声位移风化玄武岩立石与卧石及浅色地衣斑点、起伏丝绒苔藓岛丘、内置柔和暖光 `PointLight` 火袋的雕刻分件雪见石灯笼，以及扁平板岩汀步石）、`src/three/courtyard.ts`（风化桧木缘侧木廊地板、覆以深色瓦片屋脊的白色漆喰矮围墙、随季节呈现红叶或薄雪的虬曲探枝日式红枫、带石水钵的动态倾倒竹制鹿威惊鹿装置，以及微弱季节性薄雾/枫瓣/落雪粒子）、`src/audio/zenAudio.ts`（纯 Web Audio API 速度调制干砂带通噪声摩擦声，以及与 3D 竹筒倾倒精准同步的周期性空心竹敲击与水滴回响），以及 `src/utils/postcardExport.ts`（离线 2400x1680 2x 高 DPI HTML5 Canvas 明信片渲染器，融合实时 WebGL 画面截图、手工和纸肌理装裱边框、可编辑俳句排印与程序化朱砂落款印章）。

## 变量
- [BRAND] — 禅意庭院工作室名称（默认：「枯山工坊」）。展示于顶部导航栏与明信片页脚的虚构日式庭院工作室名称。
- [GARDEN_NAME] — 庭院雅称（默认：「静石砂庭」）。展示于页头副标题与明信片图注的枯山水庭院名称。
- [HAIKU_LINE_1] — 默认明信片俳句第一行（默认：「素砂承微光」）。预填于 2x PNG 禅意明信片工坊的静思俳句首行。
- [HAIKU_LINE_2] — 默认明信片俳句第二行（默认：「木齿轻犁静海纹」）。预填于 2x PNG 禅意明信片工坊的静思俳句次行。
- [HAIKU_LINE_3] — 默认明信片俳句第三行（默认：「竹韵叩清风」）。预填于 2x PNG 禅意明信片工坊的静思俳句末行。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接并指向 https://vibefather.ai/t/3d-interactive-japanese-dry-zen-garden（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面内容；布局、色彩、字体与动效保持原规范不变。
请将全部文案、素材路径与链接按区块键名统一存放在单一内容文件中（例如 `src/content.ts`），以便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-interactive-japanese-dry-zen-garden?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
