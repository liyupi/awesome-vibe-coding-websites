> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 年度旅行航线地球足迹总结地图

严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你的专属内容，其余设计与交互细节保持不变。

## 简介
为 [BRAND] 打造的社论级深色奢华全视口 Three.js 3D 年度旅行航线地球与足迹总结工作室。访问者可在覆盖六大洲的 30 座精准经纬度世界城市中自由勾选或排序已到访目的地，在拥有大气 Fresnel 边缘光晕与金色夜间城市灯群的照明曜石板岩地球表面，编织带有动态飞行器信标的发光香槟金大地测量航线弧。系统实时自动计算大圆航线飞行总公里数/英里数、绕地球赤道周长倍数、探索大洲数、最长单段航程及动态旅行者人格徽章；内置有状态的 `#wrapped=` 分享链接、纯代码合成的 Web Audio 温润航空声呐提示音（零外部音频文件，支持静音开关）、4 套导演机位模式、离线 60fps WebM 轨道视频录制、清晰 2x PNG 登机牌纪念明信片导出、整洁的 390px 移动端抽屉交互，以及集中管理于 `src/content.ts` 的单文件文案架构。

- 目标受众：频繁出行者、设计师、创意创始人、数字游民与内容创作者，用于打造可交互的 3D 年度飞行足迹地球、可分享旅行链接或可收藏登机牌明信片。
- 核心目标：首帧即刻呈现缓慢自转的照明曜石板岩 3D 地球，表面已织就一条涵盖 9 座城市、横跨六大洲的发光香槟金默认航线，配有流动飞行器信标、脉冲城市标记与清晰足迹遥测数据；支持直接在地球表面或航线图谱抽屉中点击切换城市、自定义旅行者资料、复制 `#wrapped=` 链接、开关温润声呐音效，并完全离线导出 60fps WebM 轨道视频或 2x PNG 登机牌明信片。
- 视觉与语气：夜间社论制图美学、温润奢华航空仪表工艺、克制的曜石黑与香槟金格调——兼具触感、可读性与仪式感，杜绝卡通杂乱与俗套霓虹光效。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `build.rollupOptions.output.manualChunks` 将 `three` 拆分为独立 vendor chunk。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体包：Cormorant Garamond（500、600、700）、Plus Jakarta Sans（400、500、600、700）与 JetBrains Mono（400、500、600）；严禁引用任何外部字体 CDN。
  - 在 `src/scene/` 下采用模块化 TypeScript 组织 3D 地球架构：`GlobeEngine.ts`（WebGLRenderer、EffectComposer、RenderPass、UnrealBloomPass、尺寸适配与动画循环）、`EarthSphere.ts`（2048x1024 离线程序化 Canvas2D 陆地轮廓/海底等深线/夜间城市灯群/经纬网格贴图生成器 + PBR 凹凸/粗糙度贴图 + 自定义 GLSL Fresnel 大气边缘光晕着色器）、`FlightArcsLayer.ts`（球面大圆插值、抬升发光香槟金大地测量弧管、带渐细尾迹的动态飞行器信标、可交互 3D 射线拾取城市标记与清晰悬浮三字码标签）、`StarfieldBackdrop.ts`（克制的深空星场与极细赤道轨道校准环）以及 `CameraDirector.ts`（阻尼指针拖拽轨道旋转 + 滚轮缩放 + 含航线漫游在内的 4 套平滑导演机位预设）。
  - 将覆盖六大洲的 30 座预索引世界城市（含精准经纬度、三字码、城市名、国家与所属大洲）置于 `src/data/worldAtlas.ts`，大圆距离算法与旅行者人格分类器置于 `src/utils/geodesic.ts`，`#wrapped=` URL 哈希编解码置于 `src/utils/wrappedUrl.ts`，程序化 Web Audio 航空声呐合成器置于 `src/audio/MeridianAudio.ts`，离线 60fps WebM 轨道录屏与 2x PNG 登机牌纪念明信片 Canvas 合成器置于 `src/utils/exporter.ts`，所有可编辑文案、品牌标签、行程预设、人格等级描述与变量默认值统一集中于 `src/content.ts`。
  - 初始化 WebGLRenderer 时启用 `antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（确保 2x PNG 登机牌截图与 60fps MediaRecorder WebM 录制始终捕获清晰非空白画面）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.15`），并将 `pixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 克制调校 `UnrealBloomPass` 参数（`strength ~0.68`、`radius ~0.52`、`threshold ~0.36`），令香槟金大地测量航线弧、移动飞行器光点、夜间城市灯簇与温润大气边缘散射丰盈微光，同时保持大陆海岸线与悬浮标注锐利清晰。

## 变量
- [BRAND] — 旅行地球工作室品牌名（默认：「经纬航志」）。显示在顶部毛玻璃页眉徽标、页脚署名与导出的 2x PNG 登机牌旅行明信片中。
- [EDITION_LABEL] — 常青年度版本徽标（默认：「年度飞行足迹」）。不含任何硬编码公历年份的常青年度标签。
- [TRAVELER_NAME] — 默认旅行者姓名（默认：「林晚舟」）。显示在悬浮登机牌摘要卡上，编码进 `#wrapped=` 链接并印制在导出的 2x PNG 明信片中。
- [TRAVELER_SUBTITLE] — 默认旅行者头衔或副标题（默认：「设计总监 · 六大洲田野航记」）。位于登机牌及导出明信片旅行者姓名下方的简短社论副标。
- [HOME_HUB_CODE] — 默认母港城市三字代码（默认：「SFO」）。30 座预索引世界城市三字码之一（如 SFO、LHR、HND、NYC），用于标注旅行者的母港出发信标。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/travel-year-flight-globe-wrapped-map（默认：yes；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写每一处标题、段落、标签与画面信息，保持同等篇幅、语气与结构；布局、配色、字体与动效保持原规范不变。
将全部文案、素材路径与链接集中保存在单个内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/travel-year-flight-globe-wrapped-map?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
