> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 高山木屋桑拿配置器

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、结构与交互细节均保持不变。

## 简介
为 [BRAND]（[CITY]）打造一座博物馆级北欧奢华 Three.js 3D 悬崖全景木结构桑拿小屋配置器与热舒适度模拟器。核心视觉锚点是一座悬挑于高山花岗岩峭壁之上的全视口实时 WebGL 建筑桑拿木屋，呈现程序化碳化雪松与浅白杨 PBR 木材贴图、无框三层中空全景落地窗、配柔和背光灯带的 L 形阶梯木条长凳、发光火山石炉（可在配烟囱的燃木壁炉与建筑级立柱电炉之间实时切换）、持续升腾的动态蒸汽羽流与可交互「浇水起蒸（Cast Löyly Water）」木勺触发、平滑竖直升降的剖切屋顶视图，以及可选配的悬挑雪松冷水浸泡露台。温润触感的桦木纸极简 HUD 面板支持建筑师与屋主实时定制外墙挂板、室内木材树种、桑拿炉功率（kW）、户外高山气温、全景窗朝向与剖切屋顶透视模式，同时驱动实时升温时长、单次耗电量/燃木量与室内热分层计算器。内置可选的纯代码 Web Audio API 燃木噼啪与浇水蒸汽嘶鸣声景（严格手势触发并配备清晰静音开关）、离线 2x 带图签 PNG 渲染图导出、适合打印的建筑报价 PDF 排版，以及位于 3D 舞台下方的北欧热力学工程档案。全部品牌文案、木材规格、物理常量、价格阶梯与常见问题均集中维护在单个 `src/content.ts` 模块中，替换 [BRAND]、[CITY]、[TAGLINE]、[PRIMARY_CTA] 与 [STUDIO_EMAIL] 即可完整同步全站。

- 受众：高山奢宅屋主、精品酒店与疗愈度假村开发商、北欧住宅建筑师，以及正在评估预制木结构桑拿建筑的景观选型师。
- 目标：让访客通过 3D 剖切透视直观检视外墙木作工艺与室内长凳/炉具人体工学，模拟真实零下环境升温热力学，并导出工作室级视觉快照或分项建筑报价单。
- 语气：建筑感、触感细腻、沉静且立足真实物理——融合北欧材质克制美学与可验证的建筑热工学严谨度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保全部静态资源在任意 CDN 子路径下都能正常加载。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/fraunces/400.css`、500.css、600.css；`@fontsource/plus-jakarta-sans/400.css`、500.css、600.css、700.css；`@fontsource/jetbrains-mono/400.css`、500.css、600.css），并在 `tailwind.config.js` 中配置 `display`、`sans` 与 `mono` 字体家族。
  - 将全部可编辑工作室文案、变量默认值、外墙挂板与室内木材目录、桑拿炉方案、热物理常量、价格明细表与常见问题集中存放在单个 `src/content.ts` 模块内。
  - 在 `src/three/` 下清晰组织程序化 Three.js 引擎：`textures.ts` 负责离屏 Canvas2D 合成的 PBR 木板条、无节浅白杨木条、花岗岩崖壁、积雪、拉丝钢、发光火山石与柔和体积蒸汽贴图；`saunaGeometry.ts` 负责悬挑高山崖体、带可见木椽与保温层的立边咬合可升降剖切屋顶、支持三种朝向的无框三层中空全景窗、L 形阶梯木条长凳、木桶与水勺、带炉膛/烟囱/白桦劈柴格的燃木壁炉、不锈钢网笼立柱电炉，以及带涟漪冰川水的可选悬挑雪松冷水泡池露台；`steamSystem.ts` 负责火山石上方持续升腾的蒸汽羽流、交互式浇水起蒸脉冲、烟囱淡木烟与轻盈飘落的高山雪屑；`SaunaScene.ts` 负责生命周期、OrbitControls、平滑镜头预设插值、剖切屋顶升降动画与完整资源销毁。
  - 使用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 `WebGLRenderer`，启用 `ACESFilmicToneMapping` 与 `PCFSoftShadowMap`（1024x1024 紧凑正交阴影视锥）。严禁使用 `PMREMGenerator`、`RoomEnvironment`、`HalfFloatType` 渲染目标或 `EffectComposer` 后处理通道，确保在无头 Chromium SwiftShader 下渲染锐利流畅且零黑屏崩溃。
  - 使用纯 Web Audio API 构建 `src/audio/saunaAudio.ts`（燃木模式下的温润低通白桦炉火噼啪循环、电炉模式下的微弱电热管嗡鸣，以及点击浇水起蒸时的滤波白噪真实蒸汽嘶鸣声），严格在用户首次手势交互后初始化，并始终提供清晰可见的静音/开启切换按钮。
  - 在 `src/utils/exportSnapshot.ts` 中实现离线 2x PNG 快照导出，将实时 WebGL 画布合成到离屏 2D Canvas 上，配以精致的桦木纸建筑图签栏，展示 [BRAND]、当前外墙/内饰/桑拿炉/露台配置及实时升温遥测数据；同时编写洁净的 `@media print` 样式表以支持建筑报价单 PDF 打印导出。

## 变量
- [BRAND] — 工作室名称（默认：「峡湾桑拿工坊」）。显示于页眉、3D 快照建筑图签栏及报价规格书中的虚构北欧建筑桑拿工作室名称。
- [CITY] — 工作室所在城市（默认：「特罗姆瑟 · 苏黎世」）。展示于页眉与建筑页脚的运营城市。
- [TAGLINE] — 工作室定位语（默认：「专为零下静谧环境而造的预制高山木构桑拿」）。用于章节导语与打印规格书中的精炼建筑定位语。
- [PRIMARY_CTA] — 主导出操作按钮（默认：「导出建筑报价单」）。用于导出或打印当前定制桑拿报价的主 CTA 按钮标签。
- [STUDIO_EMAIL] — 工作室规格联系邮箱（默认：`architects@fjorsauna.example`）。自动预填于场地评估咨询弹窗与打印规格书中的虚构工作室邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接指向 https://vibefather.ai/t/3d-alpine-timber-sauna-cabin-configurator（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）并按区块键名组织，以便日后无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-alpine-timber-sauna-cabin-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
