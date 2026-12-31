> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 奢华私人公务机客舱定制工作室

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余设计、布局、动效与工程结构保持不变。

## 简介
为 [BRAND] 构建一座博物馆级交互式 Three.js 3D 奢华私人公务机客舱定制工作室与全球直飞航程规划平台，呈现旗舰超远程机型 [MODEL_NAME]。整站将全视口程序化 3D 机身剖面客舱、实时 PBR 材质切换（头层全粒面皮革、对花实木饰面、丝毛手工地毯与拉丝建筑金属）、交互式全景舷窗电致变色调光、节律照明场景（日光巡航、金色落日、午夜星穹）、三套可实时切换的 3D 客舱平面布局、双向联动的 2D 工程蓝图检验器、球面大圆全球航程图、可选 Web Audio 客舱声景以及本地离线 PNG/PDF/JSON 完工规格档案导出有机整合。

- 目标受众：超高净值航空委托人、私人飞机客舱完工设计总监、飞行部顾问、奢华工业设计师以及评估超远程客舱定制方案的技术买家。
- 核心目标：提供零延迟、浏览器原生的触感式 3D 客舱定制工作室，让访客自由配置每一处内饰材质与光影氛围、检视各客舱功能区与全球直飞城市对航程，并在无任何后端依赖的前提下导出分项完工规格档案。
- 语气风格：建筑感、克制的高级定制航空工艺气质——冷静权威的工程精度、真实的航空几何尺寸与材质溯源、深邃黑曜石与香槟金交织的低调奢华，杜绝浮夸营销口号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、build.sourcemap: false 与 build.minify: 'esbuild'，确保静态产物可从任意子路径直接打开且不含任何 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)，并在 tailwind.config.js 中映射为 font-display、font-sans 与 font-mono。
  - 将全部品牌变量、客舱文案、饰面目录、报价增减项、平面分区规格、出发枢纽及城市对航程遥测集中存放于单一的 src/content.ts 文件中，替换变量即可整体更新站点内容。
  - 在独立的纯 Three.js 模块（src/scene/CabinScene.ts、src/scene/proceduralTextures.ts、src/scene/cabinGeometry.ts）中搭建 3D 场景，使用 THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true })、THREE.SRGBColorSpace、THREE.ACESFilmicToneMapping（exposure 1.12）与 THREE.PCFSoftShadowMap。
  - 严禁使用带 HalfFloatType 渲染目标的 PMREMGenerator、外部 HDRI/EXR 文件、EffectComposer 泛光后处理通道或在无头/软件渲染 WebGL 下易黑屏崩溃的 MeshPhysicalMaterial clearcoat/transmission 链路；通过 MeshStandardMaterial、程序化 512x512 CanvasTexture 漫反射/凹凸/粗糙度贴图以及精密调校的多灯位布光系统（HemisphereLight + 穿透椭圆形舷窗投射柔和阴影的室外太阳 DirectionalLight + 温暖的客舱顶棚灯槽 PointLights + 柔和过道轮廓补光）实现博物馆级高光质感。
  - 集成带平滑阻尼的 OrbitControls 控制器，限制极角与方位角以始终稳固构图剖面客舱，支持三次缓动镜头平滑飞跃且在用户拖拽或滚轮时立即移交控制权，并在组件卸载时执行安全的 ResizeObserver 清理与 WebGL 资源释放。
  - 在 src/index.css 中编写专用的 @media print 样式表，打印时自动隐藏交互控件，在 A4 / US Letter 纸张上输出高对比度建筑级完工规格档案。
  - 在 src/audio/cabinAudio.ts 中纯代码利用 Web Audio API 合成克制柔和的客舱白噪轻抚声与拉丝金属旋钮触感咔嗒声（零外部音频文件）；默认静音，仅在用户主动点击顶栏音频开关后初始化 AudioContext。

## 变量
- [BRAND] — 航空客舱定制品牌名（默认：「曜云航空」）。显示于顶栏、3D 铭牌与导出规格书中的虚构高端公务机定制品牌。
- [MODEL_NAME] — 旗舰机型代号（默认：「曜云 V-900 君悦号」）。贯穿 3D 定制器、平面蓝图与航程规划器的虚构超远程公务机型号。
- [MAX_RANGE_NM] — 最大直飞航程（默认：「7,700 海里」）。用于首屏指标与大圆直飞包线计算的基准长航程参数。
- [BASE_PRICE] — 基准整机完工报价（默认：「$68.4M」）。未含高端饰面与布局选配前的基准交付报价。
- [STUDIO_HUB] — 主力完工中心（默认：「日内瓦客舱定制工坊」）。在预约抽屉与页脚中展示的核心内饰工程基地。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-luxury-private-jet-cabin-configurator 的小号 "Template by VibeFather" 署名链接（默认保留；删除此行即可移除）。

以下「页面与区块」中的文案均按默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、段落、标签与图示内容；布局、配色、字体与动效保持不变。
请将全部文案、素材路径与链接统一收拢在一个内容文件中（例如 `src/content.ts`），按区块键名组织，便于日后不改组件直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-luxury-private-jet-cabin-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
