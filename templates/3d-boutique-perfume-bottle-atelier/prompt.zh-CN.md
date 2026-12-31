> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 高定香水瓶定制工坊

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与技术规范保持不变。

## 简介
面向位于 [CITY] 的高定香氛屋 [BRAND] 打造的交互式 3D 水晶香水瓶定制与专属调香工坊。内置基于 Three.js 纯程序化构建的多切面水晶香水瓶，支持动态液面弯月面波动、可切换雕塑感瓶盖、直接实时映射在 3D 瓶身铭牌上的烫金浮雕镌刻、带留香与扩散雷达图的「前调 / 中调 / 后调」植萃香调金字塔调配器、Web Audio API 合成的雾化喷头拟音、离线 2x 高清 PNG 典藏配方卡导出，以及奢华礼盒定制结账抽屉。

- 目标受众：高定香氛藏家、私人定制礼赠买手、独立精品香水品牌以及追求触感空间电商标杆的数字设计工作室。
- 核心目标：让访客在纯前端离线环境中自由塑形、镌刻定制、试喷体验并预订专属水晶香水瓶，同时一键导出可供分享收藏的 2x 高分辨率配方典藏卡片。
- 气质与语调：克制、富有触感、兼具建筑秩序感的高定香氛杂志美学——散发温润的沙龙光晕与精湛工艺精度，杜绝浮夸营销口号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无任何外部 API。
- 环境配置：
  - 配置 `vite.config.ts`：`base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分至独立 vendor chunk，确保生产构建体积整洁且加载迅捷。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：`@fontsource/cormorant-garamond` (400, 500, 600, 400-italic)、`@fontsource/dm-sans` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (400, 500)。严禁任何 CDN 字体链接。
  - 将全部可编辑品牌信息、默认变量、精选香型预设、植萃香料库、瓶身切面定义、瓶盖材质预设、铭牌风格、礼盒包装选项及工艺档案文案集中维护在单一文件 `src/content.ts` 中。
  - 使用 `THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' })` 初始化 Three.js，设置 `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`、`THREE.ACESFilmicToneMapping`、曝光度 `1.15` 与 `THREE.SRGBColorSpace`。
  - 严禁使用 `PMREMGenerator`、`HalfFloatType` 渲染目标、`RoomEnvironment`、外部 HDRI 链接或 `EffectComposer` 后处理通道（这些方案在软件 WebGL 或无头 Chromium 下易触发黑屏崩溃）。应改为在离屏画布生成程序化 512x256 `CanvasTexture` 摄影棚柔光箱环境贴图（设置 `THREE.EquirectangularReflectionMapping` 与 `THREE.SRGBColorSpace`），并搭配校准后的五灯摄影棚布光体系（`HemisphereLight`、暖调主光 `DirectionalLight`、香槟金轮廓光 `SpotLight`、琥珀/玫瑰调液面透光背光 `PointLight` 及底座暖调反射补光 `PointLight`）。
  - 严禁使用 `MeshPhysicalMaterial` 的 `transmission > 0` 渲染目标折射通道。改为通过双层物理玻璃架构在所有 GPU 及无头 Chromium 上稳定呈现博物馆级厚重切割水晶质感（外层 `FrontSide` 壳体设 `opacity: 0.28`、`roughness: 0.05`、`metalness: 0.08`、`clearcoat: 1.0`、`clearcoatRoughness: 0.03`、`envMapIntensity: 2.2`、`depthWrite: false` + 内层 `BackSide` 水晶壁厚壳体设 `opacity: 0.16` + 加厚实心水晶底托 + 锐利倒角镜面高光棱线）。
  - 将 Web Audio API 拟音合成严格封装在独立的 `src/audio/atelierFoley.ts` 模块中，仅在用户首次交互手势后懒加载创建 `AudioContext`，并严格服从全局静音开关。

## 变量
- [BRAND] — 香氛品牌名（默认：「索莱娜香氛屋」）。展示于顶栏、瓶身铭牌落款、配方典藏卡及礼盒抽屉的虚构高定香水屋品牌字标。
- [CITY] — 工坊所在城市（默认：「巴黎」）。镌刻于瓶身标签及沙龙页脚的发源地城市。
- [SIGNATURE_SCENT] — 默认定制香氛名称（默认：「冬至七号 · SOLSTICE 07」）。实时渲染至 3D 烫金铭牌中央的默认香氛作品名。
- [MONOGRAM] — 默认 3D 镌刻姓氏缩写（默认：「MS」）。压印于 3D 瓶身铭牌顶部的 1 至 3 位大写字母徽章。
- [DEDICATION] — 默认镌刻题词（默认：「致克莱拉 · 私人沙龙珍藏」）。显示于 3D 瓶身铭牌底部的个人定制题词。
- [BASE_PRICE] — 100ml 基础定价（美元）（默认：「265」）。未叠加容量、浓度或胡桃木礼盒加价前的 100 ml 浓香精基础美元价格数字。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-boutique-perfume-bottle-atelier（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你修改变量值时，请按相同长度、语调和结构同步改写全部标题、段落、标签与文案；布局、配色、字体与动效规范保持不变。
请将全部页面文案、路径与链接统一收敛到单一内容文件（例如 `src/content.ts`），按区块键名组织，便于后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-boutique-perfume-bottle-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
