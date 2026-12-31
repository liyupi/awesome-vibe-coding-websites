> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 复古咖啡赛车电动摩托定制工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程细节保持不变。

## 简介
为 `[BRAND]` 打造一座博物馆级全视口 Three.js 3D 极简复古咖啡赛车（Cafe Racer）电动摩托车定制与动力总成透视工作室，核心展车为旗舰车型 `[MODEL_CODE]`。整车的每一个 3D 车架钢管、倒置前叉、辐条轮毂、LED 环形大灯、手工雕塑皮质鞍座以及电池至电机内部动力组件，均完全通过 Three.js 程序化建模生成，并配合物理调校 PBR 灯光、实时材质定制、SVG 扭矩-转速测功机曲线、城市/高速续航模拟器、细腻的程序化 Web Audio 电动涡轮声浪，以及本地离线高分辨率配置清单 PNG 导出与打印 PDF 功能。

- 受众：高端定制电动摩托车收藏家、工业设计师、汽车可视化工程师，以及需要打造旗舰级交互式 3D 产品配置器的创意工作室创始人。
- 目标：让访客可以从任意角度细致赏析定制电动咖啡赛车，平滑淡入 X 光动力总成透视模式，自由定制涂装、鞍座缝线、胎纹与高性能电池包并实时查看遥测与油门模拟效果，最终在浏览器本地一键导出博物馆级明细配置单。
- 语气：建筑感、精密数控切削、克制的欧洲工业奢华风格——冷静精准的工程遥测与暗房画廊光影质感并重，杜绝浮夸营销陈词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，并做合理的生产分包，确保 `dist/` 体积远低于 20 MB 且在任意静态子路径下均可正常加载。
  - 将所有品牌文案、车型编号、漆面色板、皮革缝线预设、胎纹规格、电池包参数、测功机曲线数据、续航物理参数、相机预设、3D 热点标注与工坊地址集中维护在单一文件 `src/content.ts` 中。
  - 所有字体仅通过 `src/main.tsx` 导入自托管包 `@fontsource/syne`（字重 600、700、800）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600）——严禁任何远程 Google Fonts 外链。
  - 初始化 Three.js `WebGLRenderer` 时启用 `{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }`，像素比限制为 `Math.min(window.devicePixelRatio, 2)`，使用 `THREE.ACESFilmicToneMapping`（`toneMappingExposure = 1.18`）、`THREE.SRGBColorSpace` 与 `PCFSoftShadowMap`。
  - 严禁使用依赖 `HalfFloatType` / `FloatType` 渲染目标的 `PMREMGenerator`、外部 `.hdr`/`.exr` 环境贴图，或容易在无头 Chromium / SwiftShader 下导致 WebGL 黑屏的脆弱后处理泛光管线。相反，使用 8 位 `UnsignedByte` 程序化 `CanvasTexture` 影棚柔光箱环境（`THREE.EquirectangularReflectionMapping`）搭配多点校准灯光（暖钨丝主 `SpotLight` 投影、冷青灰轮廓 `DirectionalLight`、顶部影棚柔光补光、细腻 `HemisphereLight` 以及动力舱内部点光源）实现博物馆级金属与漆面反射。
  - 所有表面细节贴图（金属漆微闪粗糙度贴图、拉丝 CNC 坯料铝纹理、缝线鞍座皮革凹凸贴图、可切换的咖啡直纹 / 赛道光头 / 攀爬两用胎纹凹凸贴图，以及旋转展台刻度纹）全部在离屏 HTML Canvas 上实时绘制为 `THREE.CanvasTexture`——零外部纹理下载。
  - 在 `src/audio/turbineSynth.ts` 中使用纯原生 `AudioContext` 振荡器、带通/低通滤波器、细微振幅调制与柔和立体声增益包络构建模块化 Web Audio 引擎（严格仅在用户首次手势后解锁，默认静音，待用户开启声浪开关后再响应油门交互）。
  - 同时提供本地高分辨率 HTML Canvas 配置清单 PNG 导出器（抓取实时 `renderer.domElement` 画面并合成清晰排版、漆面色块、迷你扭矩曲线与分项总价）以及专用 `@media print` 规格表打印样式。

## 变量
- `[BRAND]` — 定制工坊品牌名（默认：「曜动工坊」）。展示于顶栏、品牌徽章与配置单中的虚构电动摩托定制工坊名称。
- `[MODEL_CODE]` — 旗舰车型代号（默认：「VM-01 街霸版」）。用于主展车与配置单抬头的简短底盘型号标识。
- `[TAGLINE]` — 工坊副标题（默认：「整块航空铝坯手工切削打造的电动咖啡赛车。」）。展示于工作室标识与配置单中的单行简介。
- `[ATELIER_CITY]` — 工坊所在地（默认：「苏黎世工业设计区」）。印制于配置清单与页脚规格栏的虚构工坊片区名称。
- `[CURRENCY]` — 计价货币代码（默认：「USD」）。用于配置器分项报价的三位货币代码（USD、EUR、GBP 等）。
- `[CREDIT]` — 在页脚保留一行小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-cafe-racer-electric-moto-studio（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。当你更换变量值时，请同步改写所有标题、段落、标签与细节以匹配新设定——保持相同的篇幅、语气与结构；布局、色彩、字体与动效规范保持不变。
请将全部文案、路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-cafe-racer-electric-moto-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
