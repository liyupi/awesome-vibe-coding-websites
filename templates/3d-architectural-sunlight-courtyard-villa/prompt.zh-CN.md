> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 建筑日照庭院别墅工作室

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互保持不变。

## 简介
为 [BRAND] 构建一座画廊级 3D 建筑日照采光、阴影研究与材质选样网页工作室，核心展示项目为 [PROJECT_TITLE]。页面核心是一座基于 Three.js 实时程序化构建的现代主义庭院别墅，搭载真实物理太阳轨迹与方向光阴影引擎，可按太阳时（05:30 至 20:30）、冬至/春分秋分/夏至节气以及场地纬度实时驱动光影变化。用户可实时切换建筑外立面与庭院材质饰面，自由环绕观察或平滑切换 5 组策展级建筑机位，并与交互式 2D SVG 建筑平面图及日影仪太阳罗盘双向联动；支持切换温暖的室内夜间照明，并直接在浏览器本地导出清晰的高 DPI 2x PNG 日照研究图纸。

- 目标受众：建筑师、住宅建筑设计事务所、建筑可视化专家、室内材质选样师，以及注重空间光影品质的潜在业主。
- 核心目标：首屏即呈现一座博物馆级实时交互 3D 日照分析仪，直观展现空间尺度与光影控制力，同时配备考究的建筑画册式规格说明与纯本地高分辨率研究图板导出能力。
- 语气风格：克制、建筑感、专著级、精准且从容——如同精印建筑事务所作品集，杜绝营销浮夸词藻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态部署在任意子路径下正常工作且不输出 sourcemap。
  - 在 Tailwind 主题中配置色板：暖纸白 (#F5F0E6)、羊皮纸白 (#FBF8F2)、建筑炭墨 (#1B1917)、风化石灰 (#6B645B)、赤陶日照赭 (#C45B2C)、庭院青岩蓝 (#234C56) 与拉丝建筑古铜 (#A38560)。
  - 直接在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），严禁外链第三方字体 CDN。
  - 将全部工作室文案、变量默认值、材质饰面清单、日照研究预设、机位标注与剖面注释集中收敛至单一 `src/content.ts` 模块。
  - 将 3D 引擎清晰拆分为 `src/scene/solar.ts`（物理太阳高度角/方位角星历计算）、`src/scene/materials.ts`（程序化 CanvasTexture PBR 反照率/凹凸/粗糙度贴图生成器）、`src/scene/courtyardVilla.ts`（高精度建筑几何体、格栅廊架、镜面水池、室内陈设与日影仪太阳弧线）以及 `src/scene/exportSheet.ts`（本地离线 2x PNG 建筑研究图板合成器）。
  - WebGL 稳定性核心要求：使用 `{ antialias: true, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 `THREE.WebGLRenderer`，开启 `ACESFilmicToneMapping`（曝光 1.08）、`SRGBColorSpace` 与 `PCFSoftShadowMap`。严禁使用 `PMREMGenerator`、`HalfFloatType` 渲染目标、`RoomEnvironment`、`EffectComposer` 后处理或外部 HDRI 文件，确保无头浏览器与移动端 WebGL 稳定渲染、零黑屏崩溃。
  - 采用自定义程序化 GLSL 天穹（位于 BackSide 球体上的 `THREE.ShaderMaterial`），通过太阳高度角与方位角 uniform 实时驱动天顶色、地平线散射与太阳圆盘；配合投射阴影的 `DirectionalLight`（2048x2048 阴影贴图、紧凑视锥体 `[-16, 16, 16, -16]`、`shadow.bias = -0.0004`、`shadow.normalBias = 0.025`）、随天色联动的 `HemisphereLight` 以及柔和的对向补光 `DirectionalLight`，令背光清水混凝土立面保持温润层次而非死黑。
  - 仅当 Canvas WebGL 上下文创建真实返回 null 时展示简洁的降级提示，并妥善处理 `ResizeObserver` 与组件卸载时的资源释放，防止 GPU 内存泄漏。

## 变量
- [BRAND] — 建筑事务所名称（默认值：「素岚庭院建筑事务所」）。展示于顶部图录栏、导出的 2x 研究图板与页脚版权栏的虚构建筑事务所名。
- [PROJECT_TITLE] — 住宅研究项目名（默认值：「溪径庭院住宅」）。当前在日照工作室中分析的建筑住宅名称。
- [STUDIO_CITY] — 事务所所在城市（默认值：「杭州 · 苏州」）。显示在编辑式规格说明页眉与页脚版权栏的执业城市。
- [SITE_COORDINATES] — 场地纬度与地貌（默认值：「北纬 30.3° · 丘陵石阶缓坡」）。显示于顶部图录栏与日照研究图板的场地坐标说明。
- [DEFAULT_SOLAR_NOTE] — 日照研究主旨（默认值：「被动式格栅遮阳与镜面水庭光影研究」）。概括核心采光与遮阳策略的建筑研究主题句。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-architectural-courtyard-villa（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签与配图；布局、配色、字体与动效保持原规范不变。
将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续无需改动组件即可整体替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-architectural-sunlight-courtyard-villa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
