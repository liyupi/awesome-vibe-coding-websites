> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化旅居房车工坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持不变。

## 简介
为 [BRAND] 打造的超高精度 Three.js 3D 定制越野探险旅居房车内饰与升顶剖面配置工作室。置于沐浴自然暖光的暖纸建筑制图室舞台中，访客可 360° 审视完全由代码程序化构建的 3D 探险房车，实时切换车身剖面透视、电动升顶帐篷、双开后尾门与卡座变床动画；随心定制北欧白桦、烟熏胡桃与哑光鼠尾草木饰面橱柜、户外车漆、织物软包、电磁厨台、压缩机冰箱、车顶太阳能瓦数与磷酸铁锂电池组；实时演算离网电力续航天数与总重荷载余量，伴随克制的 Web Audio 木抽屉与铜锁扣拟真声效，并支持离线导出 2x 暖纸工坊海报 PNG 或可打印建筑级规格清单。

- 目标受众：越野长途旅居玩家、高端定制房车客户、微居空间建筑师以及模块化离网旅居车改装工坊。
- 核心目标：让买家在可视化 3D 空间中自由搭配木材饰面、睡卧布局、厨卫模块与离网风光储电系统，实时验证离网续航天数、合规载重余量与透明分项报价，并一键导出完整工程规格单。
- 视觉语气：温润建筑木作质感、扎实户外工程素养、北欧制图室般克制精密——真诚耐看、细节丰盈，杜绝浮夸网红房车口号。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript + Three.js
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态构建产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- Setup:
  - 配置 Vite 使用 `base: './'`、`build.sourcemap: false`，并启用 TypeScript 严格模式编译。
  - 配置 Tailwind CSS 自定义字体族（展示衬线 `'Fraunces'`、正文界面 `'Plus Jakarta Sans'`、工程等宽 `'JetBrains Mono'`）与暖纸建筑配色变量。
  - 将全部工坊文案、品牌变量、木饰面参数、外观车漆、布艺色卡、布局方案、厨台/冰箱/舒适模块（含千克重量与美元报价）、太阳能阵列档位（200W/400W/600W）、锂电池组档位（2.4/4.8/7.2 kWh）、日常电器功耗默认值以及镜头预设坐标集中收口在单一 `src/content.ts` 文件，替换 [BRAND]、[MODEL_NAME]、[WORKSHOP_CITY]、[TAGLINE] 与 [BASE_VAN_USD] 即可全局刷新界面与导出文件。
  - 使用原生 Three.js 在独立的 `src/scene/CamperStage.ts` 类中构建 3D 场景，挂载至 React 画布容器，结合 `ResizeObserver` 实现响应缩放与完整 WebGL 资源回收，并引入 `three/examples/jsm/controls/OrbitControls.js`。
  - WebGL 无头浏览器与跨 GPU 稳定性硬规：以 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 `WebGLRenderer`，开启 `ACESFilmicToneMapping`（`toneMappingExposure = 1.08`）与 `SRGBColorSpace`，并将 `pixelRatio` 上限锁定为 `Math.min(window.devicePixelRatio, 2)`。严禁使用带 `HalfFloatType` 的 `PMREMGenerator` / `RoomEnvironment` 浮点渲染目标或外部 `.hdr`/`.exr`/`.glb` 文件（在无头 Chromium 或软件 WebGL 下存在黑屏风险）。改用明朗的建筑自然光照明系统（`HemisphereLight` 天空光 `#FFF9ED` / 暖石地面反光 `#D8CDBB` + 带 `PCFSoftShadowMap` 2048x2048 软阴影的日光 `DirectionalLight` 投射至暖纸建筑展台 + 柔和冷补 `DirectionalLight` + 车舱内部暖色 `PointLights` `#FFB66B`，在开启「舱内暖灯」或「营地暮色」时温柔照亮实木橱柜），并配合程序化生成的 512x512 `CanvasTexture` PBR 反照率、凹凸与粗糙度贴图，真实呈现北欧白桦木纹、烟熏胡桃实木、哑光鼠尾草建筑饰面板、编织亚麻坐垫、防水木纹地板、防撕裂升顶帐篷帆布、带银色汇流条的蓝色单晶硅太阳能电池格栅与全地形胎纹。
  - 在 `src/audio/cabinFoley.ts` 中实现克制的 Web Audio API 触感音效合成器：合成低沉温润的木抽屉闭合闷响、后尾门清脆黄铜锁扣声、升顶账篷展开/收起时的轻柔气动撑杆声，以及舱内灯光继电器微弱嗒声。严格在用户首次交互后才初始化 `AudioContext`，并在顶部显眼位置提供静音/开启按钮。
  - 在 `src/index.css` 中编写专属 `@media print` 打印样式表：隐藏交互式 3D 画布与界面控制栏，排版为高清晰单页暖建筑风格 A4/Letter 规格档案，包含捕获的 3D 渲染图、木作与机电分项 BOM、太阳能与锂电续航摘要及总重荷载表。
  - 在项目根目录创建 `ASSETS.md`，记录所有自托管 Fontsource 字体包、Lucide 图标及 100% 程序化生成的 Three.js / Canvas / Web Audio 资产。

## 变量
- [BRAND] — 工坊名称（默认：「荒野木作坊」）。虚构的高端定制旅居房车改装工坊名称
- [MODEL_NAME] — 探险车系代号（默认：「林线 170」）。虚构的模块化旅居房车系列型号
- [WORKSHOP_CITY] — 工坊所在地（默认：「俄勒冈 · 本德」）。印制于工坊制图标题栏的城市与地区
- [TAGLINE] — 工坊副标题（默认：「为数周离网荒野穿越手工榫造的模块化实木旅居舱。」）。展示于顶栏与导出海报的建筑风定位语
- [BASE_VAN_USD] — 基础探险底盘与车壳价格（美元）（默认：「64500」）。加装模块化内饰与离网系统前的数字基准价
- [CREDIT] — 在页脚或导出弹窗底部保留一行低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-modular-camper-van-build-studio（默认：是；删除此行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、正文、标签与文案使其契合新品牌——保持同等篇幅、语气与结构；布局、配色、字体与动效保持原规范不变。
将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据即可换皮而不碰组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-camper-van-build-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
