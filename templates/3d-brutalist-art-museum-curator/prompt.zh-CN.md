> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 粗野主义美术馆策展空间

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
构建一座沉静冥想、美术馆级别的 **Three.js 3D 清水混凝土建筑美术馆与交互策展工作室**（'[MUSEUM_NAME]'），呈现主题展览 '[EXHIBITION_TITLE]'（'[GALLERY_WING]'，'[CURATOR_CREDIT]'）。配色在整块建筑体量的克制感与温暖自然天光之间取得平衡（`#DCD9D2` 沐光清水混凝土、`#8E8C86` 阴影混凝土凹槽、`#1B1C1E` 曜石结构深灰与 HUD、`#F5C77A` 金色天窗光束、`#C85A32` 陶土画廊点缀色、`#F6F4EF` 亚麻展签白）。采用 24 个以上模块化 TypeScript 文件架构：(1) **整体浇筑清水混凝土展厅建筑**——程序化纹理生成的清水混凝土墙面，带有标志性模板拼缝网格与拉杆对拉螺栓孔洞、极具戏剧张力的斜切顶部混凝土天窗长槽、带柔和水波焦散微光的下沉式室内浅水倒影池、抛光水磨石地面、雕塑感木质展厅长凳以及中央石材基座；(2) **实时太阳轨迹与体积光束**——交互式 `太阳角度` 滑块（`晨光` → `正午` → `黄金时刻` → `蓝调暮色`）实时驱动锐利的 Three.js 方向光投影与穿过混凝土顶槽斜射而下的半透明尘埃体积光束；(3) **实时展览策展工作室**——点击 `策展空间` 可在主展墙上自由切换 6 幅程序化美术馆级现代主义 Canvas2D 画作（配实体金/黑画框与精致墙面展签），更换中央石座雕塑（`洞石拱门`、`曜石方碑`、`拉丝青铜环体`、`折射玻璃棱镜`），并微调轨道射灯色温（`2700K–5600K`）；(4) **5 组建筑摄影机位与空间环境音效**——`天光主厅全景`、`水池低机位`、`雕塑微距`、`主展墙平视`、`混凝土夹层俯瞰`，并内置柔和建筑空间混响 Web Audio 环境音；(5) **20 秒 60fps 建筑光影巡游 `.webm` 视频与 2x 展览海报 PNG 导出**！

- 目标受众：建筑师、画廊策展人、空间设计师，以及展示建筑光影与布展陈列的视觉叙事者。
- 核心目标：在首帧即以实时 3D 呈现令人屏息的建筑摄影大片质感，让具象而温暖的阳光光柱斜切过清水混凝土墙面。
- 视觉与语气：诗意粗野主义静谧感：沉静的混凝土几何体量、戏剧化的斜射天光、澄明水面倒影与瑞士网格展陈排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，并将 `three` 拆分为独立的 vendor chunk。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/cormorant-garamond`（500、600）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 组织 24 个以上模块化文件，分布在 `src/museum/`（`concreteTextures.ts` 程序化 Canvas2D 模板拼缝与螺栓孔混凝土法线/粗糙度/反照率贴图 + 水磨石地面纹理、`galleryArchitecture.ts` 宏伟混凝土展厅、天窗顶槽、倒影水池与木长凳、`artworkGenerator.ts` 6 幅高分辨率程序化现代主义展画 + 画框、`sculptures.ts` 4 件可替换中央雕塑、`lightShafts.ts` 斜射体积天光光束 + 浮尘微粒 + 实时方向光阴影太阳轨迹、`museumEngine.ts` Three.js 引擎控制器，限制 `pixelRatio <= 1.5`，集成 OrbitControls、5 组机位与 20 秒光影巡游镜头）、`src/audio/`（`galleryAcoustics.ts` 轻柔建筑空间共鸣环境底噪与克制钟鸣）、`src/exporters/`（`exportTour.ts` 20 秒 60fps WebM 与 2x 展览海报 PNG 导出）以及 `src/components/`（`MuseumTopBar.tsx`、`GalleryViewport.tsx`、`SunCurateDock.tsx`、`CurateDrawer.tsx`）。
  - 打开后立即定格于 `天光主厅全景` 机位下的黄金午后太阳倾角（斜射金色光束划过带螺栓孔的清水混凝土墙面、倒影水池、装裱现代主义画作与中央洞石拱门）。
  - 当 WebGL2 不可用时提供插画级 Canvas2D 降级视图；零控制台报错、零公历年份、不使用 `<a href='./'>` 链接。

## 变量
- [MUSEUM_NAME] — 美术馆名称（默认值："K 馆"）。虚构的粗野主义清水混凝土美术馆
- [EXHIBITION_TITLE] — 当前展览名称（默认值："光与体量"）。展示于展厅墙面展签与导出海报的标题
- [CURATOR_CREDIT] — 策展人署名（默认值："策展人：佐藤花音"）。虚构的策展人署名
- [GALLERY_WING] — 展厅名称（默认值："西翼天光主厅"）。建筑翼楼或展厅标识
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-brutalist-art-museum-curator（默认值：yes；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步改写所有标题、段落、标签与画面文案，保持相近篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-brutalist-art-museum-curator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
