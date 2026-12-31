> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制碳纤维公路车工坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持不变。

## 简介
为 [BRAND] 打造的博物馆级 Three.js 3D 定制气动碳纤维公路车配置器与骑行几何拟合工作室。访客可在深邃曜石黑展示转台上 360° 审视全程序化生成的 3D 气动碳纤维公路车，实时自定义车架涂装与裸碳织纹、碳刀轮组框高、电子变速套件、一体气动把组与坐垫，切换流畅的爆炸拆解装配视图，查看精确到克的整车重量分布与风洞气动省瓦曲线，计算专属骑行几何与车架尺码，试听 Web Audio 合成的 54 响棘轮花鼓声浪，并离线导出 2x 高清工坊海报 PNG 或可打印建筑级配置规格单。

- 目标受众：挑剔的公路车骑手、手工定制车架客户、工业设计工作室以及高端单车工坊，用于评估与定制高性能碳纤维整车方案。
- 核心目标：让访客实时配置完整定制碳纤维公路车，即时验证工程克重、风洞气动收益与人身几何拟合数据，并导出可分享的工坊配置规格图。
- 视觉语气：建筑感、精密工程、克制奢华——将意式工坊手工质感与风洞遥测工程美学融为一体，杜绝浮夸营销废话。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript + Three.js
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态构建产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- Setup:
  - 配置 Vite 使用 `base: './'`、`build.sourcemap: false`，并启用 TypeScript 严格模式编译。
  - 配置 Tailwind CSS 自定义字体族（展示标题 `'Syne'`、正文界面 `'Plus Jakarta Sans'`、工程等宽 `'JetBrains Mono'`）及暗黑工坊配色变量。
  - 将全部工坊文案、品牌变量、车架涂装参数、零件目录（含克重、气动省瓦差值与美元售价）、车架尺码几何表（49/52/54/56/58 cm）、镜头预设坐标与灯光氛围配置集中收口至单一 `src/content.ts` 文件，确保替换 [BRAND]、[MODEL_NAME]、[ATELIER_CITY]、[TAGLINE] 与 [BASE_PRICE_USD] 即可全局同步更新页面与导出文件。
  - 使用原生 Three.js 在独立的 `src/scene/BikeStage.ts` 类中构建 3D 场景，挂载至 React 画布容器，结合 `ResizeObserver` 实现自适应缩放、完整 WebGL 资源回收，并引入 `three/examples/jsm/controls/OrbitControls.js`。
  - WebGL 无头浏览器与跨 GPU 稳定性硬规：以 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 `WebGLRenderer`，开启 `ACESFilmicToneMapping`（`toneMappingExposure = 1.18`）与 `SRGBColorSpace`，并将 `pixelRatio` 上限锁定为 `Math.min(window.devicePixelRatio, 2)`。严禁使用带 `HalfFloatType` 的 `PMREMGenerator` / `RoomEnvironment` 浮点渲染目标或外部 `.hdr`/`.exr` 环境贴图（它们在无头 Chromium 与软件 WebGL 下极易引发黑屏）。改用精雕五灯工坊照明矩阵（`HemisphereLight` + 带 `PCFSoftShadowMap` 2048x2048 软阴影的暖色主 `DirectionalLight` + 冷调变色珠光轮廓 `DirectionalLight` + 香槟钛金低位勾边 `SpotLight` + 模拟顶部柔光条的 `PointLight`），配合程序化生成的 512x512 `CanvasTexture` 反照率、凹凸与粗糙度贴图，细腻呈现 1K/UD 碳纤维编织纹、金属拉丝漆面、打孔把带、胎纹与精密加工碟片。
  - 在 `src/audio/freehubAudio.ts` 中编写克制的程序化 Web Audio API 声学引擎：通过带通滤波脉冲序列合成清脆的 54 响棘轮花鼓空转声浪（随真实后轮角速度衰减动态降低咔嗒频率），并在切换配件与镜头视角时触发极轻的机械棘爪触感点击声。严格在用户首次交互后才初始化 `AudioContext`，并在顶部控制栏提供显眼的静音/开启切换按钮。
  - 在 `src/index.css` 中编写专属 `@media print` 打印样式表：隐藏交互式 3D 画布与控制栏 chrome，渲染高对比度建筑级单页整车规格清单，包含高清车图缩略图、逐项配件重量与报价明细表、风洞气动遥测及骑手几何数据。
  - 在项目根目录创建 `ASSETS.md`，清晰记录全部自托管 Fontsource 字体包、Lucide 图标以及 100% 程序化生成的 Three.js / Canvas / Web Audio 资产。

## 变量
- [BRAND] — 车坊名称（默认：「疾影碳工坊」）。虚构的高端定制碳纤维公路车工坊名称
- [MODEL_NAME] — 旗舰车架代号（默认：「逐风 RS-01」）。虚构的气动公路车架型号
- [ATELIER_CITY] — 工坊所在地（默认：「意大利 · 贝加莫」）。展示于工坊规格铭牌的城市与国家
- [TAGLINE] — 工坊副标题（默认：「风洞塑形的手工单体碳纤维公路战车。」）。显示于顶栏与导出海报的简短建筑风格定位语
- [BASE_PRICE_USD] — 基础车架组售价（美元）（默认：「4850」）。未加装硬件套件前的车架组基础数字价格
- [CREDIT] — 在页脚或导出弹窗底部保留一行低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-bespoke-carbon-road-bike-builder（默认：是；删除此行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、正文、标签与文案使其契合新品牌——保持同等篇幅、语气与结构；布局、配色、字体与动效保持原规范不变。
将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据即可换皮而不碰组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-bespoke-carbon-road-bike-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
