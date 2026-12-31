> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 屋顶锦鲤水庭设计师

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、结构与交互细节均保持不变。

## 简介
为 [BRAND]（[CITY]）打造一座博物馆级、可实时交互的 Three.js 3D 屋顶建筑锦鲤水庭配置与工程规格工作室。核心视觉锚点是一座全视口实时 WebGL 屋顶庭院场景，包含程序化阶梯玄武岩水池、带水雾飞沫的动态叠石跌水堰、榫卯结构拱形木桥、随波起伏的带缺口睡莲叶与荷花、悬垂于池面之上的雕塑感日本红枫树冠、雕花石灯笼，以及十二尾游动流畅的程序化多节段 3D 锦鲤（红白 Kohaku、大正三色 Taisho Sanke 与黄金山吹 Yamabuki Ogon），它们会在用户点击水面时优雅游向涟漪处聚群。半透明暖和纸质感的 HUD 面板支持访客实时切换池体石材、木桥木材、光照时段（晨雾 Morning Mist、午后暖阳 Golden Noon、灯影暮色 Lantern Dusk），并调节跌水流量、锦鲤数量与池深，同时实时计算生物过滤水体清澈度、溶氧量、水体循环周期与屋顶结构静载。内置纯代码合成的 Web Audio API 跌水与陶滴环境声景，并配备清晰可见的静音开关，同时提供 2x PNG 快照导出、适合打印的工程规格书，以及位于 3D 舞台下方的静谧日式建筑编辑档案。所有可编辑文案、材质参数、工程计算常量与锦鲤品系资料均集中存放在单个 `src/content.ts` 文件中，替换 [BRAND]、[CITY]、[TAGLINE]、[PRIMARY_CTA] 与 [STUDIO_EMAIL] 即可无痕换皮全站。

- 受众：建筑景观业主、顶层豪宅与精品酒店开发商、私宅静谧庭院建筑师，以及计划定制屋顶水景生态的设计型屋主。
- 目标：让潜在客户在 3D 场景中交互探索石木材质、光影氛围、活体锦鲤动态与屋顶水力工程参数，并即时导出高清视觉快照或可打印的建筑报价规格书。
- 语气：沉静、建筑感、富有触感且具深度工程说服力——如同京都景观建筑专著与精密水力仪器的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态资源在任意子路径静态 CDN 托管下均可正常加载。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/cormorant-garamond/500.css`、600.css、700.css；`@fontsource/plus-jakarta-sans/400.css`、500.css、600.css、700.css；`@fontsource/jetbrains-mono/400.css`、500.css、600.css），并在 `tailwind.config.js` 中绑定 `display`、`sans` 与 `mono` 字体家族 token。
  - 将全部可编辑工作室文案、变量、材质色板、锦鲤品系档案、工程计算参数及定制报价表集中维护在单个 `src/content.ts` 模块内。
  - 在 `src/three/` 下清晰拆分程序化 Three.js 引擎：`textures.ts` 负责程序化 CanvasTexture PBR 色彩/凹凸/粗糙度贴图与锦鲤鳞片纹理；`koiSystem.ts` 负责 12 尾多节段铰接游动锦鲤的群体行为与点击目标吸引；`waterSystem.ts` 负责支持最多 8 道扩散点击涟漪的自定义 GLSL 半透明波纹水面、跌水堰流动着色器与水雾粒子；`gardenGeometry.ts` 负责屋顶露台、阶梯石池、拱形木桥、日本红枫、竹屏风、睡莲叶、荷花与雪见灯笼；`PondScene.ts` 负责生命周期、OrbitControls、平滑镜头预设插值、光照时段过渡以及完整的缩放与资源销毁。
  - 使用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 `WebGLRenderer`，开启 `ACESFilmicToneMapping` 与 `PCFSoftShadowMap`（1024x1024 紧凑正交阴影视锥）。严禁使用 `PMREMGenerator`、`RoomEnvironment`、`HalfFloatType` 渲染目标或 `EffectComposer` 后处理通道，以确保在无头 Chromium SwiftShader 下稳定清晰渲染且绝不黑屏。
  - 使用纯 Web Audio API 构建 `src/audio/waterAudio.ts`（受跌水流量调制的滤波粉红/布朗噪声瀑布水声，叠加点击水面时的柔和共振正弦泛音水滴声），严格仅在用户首次手势交互后启动，并始终提供清晰可见的静音/开启开关。
  - 在 `src/utils/exportSnapshot.ts` 中实现离线 2x PNG 快照导出：将实时 WebGL 画布合成到离屏高 DPI 2D Canvas 上，四周配以整洁的和纸建筑图签栏，展示 [BRAND]、当前所选石材/木材/光照配置及实时生物过滤指标；同时编写干净的 `@media print` 样式表以支持建筑报价单 PDF 打印导出。

## 变量
- [BRAND] — 工作室名称（默认：「水泉池庭工作室」）。展示于页眉、3D 快照建筑图签栏及工程规格书中的虚构建筑水景事务所名称。
- [CITY] — 工作室所在城市（默认：「京都 · 波特兰」）。展示于页眉与规格书页脚的运营城市。
- [TAGLINE] — 工作室定位语（默认：「专为静谧而造的屋顶建筑锦鲤生态水庭」）。位于品牌标识下方及导出档案中的凝练副标题。
- [PRIMARY_CTA] — 主操作按钮文案（默认：「导出工程规格书」）。主规格导出行动号召按钮的文本标签。
- [STUDIO_EMAIL] — 定制联系邮箱（默认：`atelier@suisenpond.example`）。展示于定制咨询抽屉与可打印规格书中的虚构联系邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接指向 https://vibefather.ai/t/3d-rooftop-koi-water-garden-designer（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）并按区块键名组织，以便日后无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-rooftop-koi-water-garden-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
