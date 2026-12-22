> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 数学折纸折叠工作室

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [STUDIO_NAME] 打造一座触感细腻、数学严谨的 3D 数学折纸折叠工作室，默认开启「[MODEL_TITLE]」（「[MATH_TAG]」，「[EXPORT_SPEC]」）。将工作室置景于阳光柔和的桧木桌面与温润档案石制图台之上（`#F5F2EB` 暖日式纸艺工作室浅色界面、朱红山折线 `#DC2626`、靛蓝谷折线 `#2563EB`、深松烟墨 `#18181B` 排版）：(1) **6 款真正的层级式刚体折叠 3D 折纸模型** —— 由利落的多边形折面网格构建，具备区分正反面的双面纸张材质（通过精细微法向分离或自定义双面着色彻底杜绝 Z-fighting 闪烁！），围绕真实数学折痕轴线平滑铰接旋转：`01：可展三浦折叠密铺`（精确的川崎-前川刚体折叠解析数学公式，将 6×6 平行四边形网格从平纸丝滑压缩/展开为紧凑折包！）、`02：经典千纸鹤（折鹤）`（多步骤鸟型基础折叠序列，到达 100% 时双翼轻盈扇动！）、`03：绽放几何莲花`（同心放射状花瓣折叠开合）、`04：水雷手风琴穹顶`（曲面同向/异向曲率刚体密铺）、`05：建筑折板拱壳`（折板空间结构壳体）以及 `06：经典折纸帆船`；(2) **实时同步的 2D 山折/谷折折痕图（`SVG/Canvas`）** —— 优雅停靠于侧栏或悬浮叠层，以清晰红色虚线标示山折（`M`）、蓝色点划线标示谷折（`V`），随用户拖动`折叠进度（0% → 100%）`或逐步演练`步骤 1 → 步骤 N` 实时高亮当前动作折痕，并附简明几何指导与实时指标（`平折性校验：前川定理 M−V = ±2 ✓`、`折面数量`、`展开面积比 %`、`二面角 °`）！；(3) **8 种手工质感程序化纸张饰面（高 DPI 纤维 `CanvasTexture` + 凹凸/粗糙度贴图）** —— `朱砂鎏金箔`、`靛蓝友禅和纸`、`原浆楮皮纤维纸`、`瑞士钴蓝配象牙白`、`抹茶草木星点纸`、`拉丝红铜箔`、`制图蓝图方格纸` 与 `虹彩珍珠纸` —— 支持独立设置背面颜色与柔和折痕发光线框开关；(4) **程序化纸艺拟音（Web Audio）** —— 逼真清脆的滤波噪声纸张弯折沙沙声与骨刀压痕滑过声，按折叠速度动态调制（带静音开关）；(5) **18 秒展开至成型的影院导演模式与 4 组机位**（`日光案头主视角`、`俯视平面折痕对齐`、`低角度纸纤维微距`、`18 秒折纸成片运镜`）；以及 (6) **真正的多格式导出** —— 18 秒折纸成型影院 `.webm` 视频（含纸艺拟音！）、**可打印 2D 山折/谷折折痕图 `.svg`**（打印出来即可亲手折叠！）、**3D `.obj` 折叠雕塑网格**与 2 倍工作室静帧 `.png` 导出。

- 目标受众：折纸艺术家、数学家、计算设计师、航空航天与机器人工程师、教育工作者以及纸艺手工爱好者。
- 核心目标：打造一座沐浴日光、富有触感的 3D 折纸实验室，让访客拖动 0%→100% 即可见证真实和纸折面轻松铰接成型为精密雕塑，并与可打印的山折/谷折展开图 1:1 实时同步。
- 整体调性：京都手作和纸工坊邂逅苏黎世计算几何实验室：日光桧木案台、纤维感手工和纸、锋利精准的山谷折制图线。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36+ 个模块化 TypeScript 文件，分布在 src/origami/（models.ts 含 6 款带解析运动学的真正数学刚体折纸模型——三浦折叠精确二面角公式、千纸鹤多步铰链树与拍翼、莲花放射花瓣、水雷手风琴密铺、折板拱壳、帆船——每款同时导出任意进度 t∈[0,1] 下的 3D 顶点/折面状态，以及精确 2D 山折/谷折折痕图与步骤标注！；papers.ts 8 款日式和纸/金箔/牛皮纸正反面程序化 CanvasTexture 纤维与凹凸生成器；foldMath.ts 展开面积比、折面/折痕计数与前川/川崎定理遥测）、src/scene/（paperMesh.ts 零 Z-fighting 闪烁的洁净双面折面 BufferGeometry，带柔和发光折痕线叠加与细腻纸张微透光；studioDesk.ts 日光桧木制图垫与柔和窗光投影；origamiEngine.ts Three.js 60fps 主循环、4 组机位、18 秒折展导演运镜与 preserveDrawingBuffer）、src/audio/（paperAudio.ts 速度调制滤波纸张摩擦声与骨刀压折拟音，接通 MediaStreamDestination）、src/exporters/（svgCreaseExporter.ts 可打印山折/谷折 .svg 生成器、objExporter.ts 3D 折叠 .obj 网格导出器、webmOrigamiFilm.ts），以及 src/components/（TopBar.tsx、OrigamiViewport.tsx、CreaseDiagram2D.tsx、CraftInspector.tsx、FoldTimeline.tsx、ExportModal.tsx）。
  - 首屏默认呈现在温暖日光桌面 3/4 主视角下：朱砂鎏金箔三浦折叠密铺（或经典千纸鹤）正停留在 68% 半成型雕塑状态，柔光斜掠过纤维感十足的和纸折面，同时右侧面板清晰闪耀着红蓝双色 2D 山折/谷折折痕图！
  - 在 1440x900、1920x1080 与 390x844 移动端下运行完备的 Playwright 验证，覆盖全部 6 款折纸模型、拖动折叠进度 0%→100%、逐步切换编号步骤、全部 8 款和纸材质、折痕线框开关、18 秒成片播放以及可打印 SVG / OBJ / WebM 导出弹窗，确保零控制台错误与零 WebGL 报错。

## 变量
- [STUDIO_NAME] — 折纸工作室品牌（默认：「折理纸工」）。虚构的纸艺工作室名称
- [MODEL_TITLE] — 默认折纸雕塑（默认：「三浦折叠密铺 · 48 折面」）。初始加载的纸艺雕塑
- [MATH_TAG] — 运动学徽章（默认：「刚体折叠运动学 · 2D↔3D 折痕」）。数学特性标签
- [EXPORT_SPEC] — 导出格式徽章（默认：「可打印折痕 SVG · OBJ · WebM」）。支持导出格式说明
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-mathematical-origami-folding-studio（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-mathematical-origami-folding-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
