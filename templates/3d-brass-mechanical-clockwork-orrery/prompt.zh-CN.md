> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 黄铜机械钟表太阳系仪

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [STUDIO_NAME] 打造一座繁复精微、博物馆珍藏级的 3D 黄铜机械钟表太阳系仪，呈现「[ORRERY_TITLE]」（「[GEAR_SPEC]」，「[DIAL_TAG]」）。将这座传世黄铜天文仪置景于烛影摇曳的桃花心木天文陈列柜中（`#0B0A09` 黑曜石陈列暗柜背景、温润复古黄铜 `#D4A853`、炽热金辉太阳核心 `#FBBF24`、深邃桃花心木 `#3B1E14`、青金石蓝 `#2563EB` 点缀）：(1) **精密程序化啮合黄铜齿轮系与八角桃花心木底座** —— 车削八角形桃花心木镶铜底座，顶部镶嵌高 DPI 蚀刻 **`CanvasTexture` 黄铜黄道罗盘与 360° 黄经刻度环**，中央立起层叠同心套筒，内置 **24 枚真正精准啮合的程序化渐开线齿形黄铜直齿轮与伞齿轮**（含轮辐、倒角轮缘、烤蓝钢销轴、外露滴答作响的锚式擒纵轮，以及侧面旋转的**象牙手柄黄铜摇柄**！）。配备丝滑的 **`齿轮系爆炸分解滑块（0%–100%）`**，沿垂直方向逐层拉升每一级同心黄铜齿轮与套筒，并显现清晰的机械引导线！；(2) **弯曲黄铜悬臂上的 6 颗雕琢宝石行星 + 绕转月球副齿轮** —— 中央磨砂鎏金白炽太阳球体散发温暖点光源，照亮优雅弯曲的雕花黄铜悬臂，托举六大行星：`水星`（抛光黑曜石）、`金星`（奶白雪花石膏）、`地球`（大理石纹青金石，配带独立副齿轮旋臂驱动银质`月球`绕转！）、`火星`（赤红玛瑙）、`木星`（条纹金碧玉，旁绕 2 枚微型卫星针）以及 `土星`（条纹虎眼石，环绕精雕镂空黄铜星环！）—— 所有天体严格与各自驱动黄铜齿轮同步运转！；(3) **开普勒真实天文齿比 vs 展演平衡速率 + 联珠定位器** —— 一键切换`真实开普勒轨道齿比`与`展演均衡节奏`，正向或反向丝滑拖动**公转周数 / 手摇柄进度条**，点击`一键六星联珠`（将六大行星齐聚 0° 黄经一线！）、`日月朔望`，或点击任意行星检视其精确齿轮齿数比（如 `88:24`）、轨道角速度与实时黄经度数（`0°–360°`）；(4) **3 款博物馆金属饰面与 5 组制表机位** —— 金属饰面（`佛罗伦萨复古黄铜`、`拉丝镀铑银灰`、`氧化青铜与红铜`）与机位（`珍宝馆主视角`、`齿轮啮合微距`、`俯视黄道刻度盘`、`地月副齿轮特写`、`20 秒制表影院环绕`）；(5) **温润机械钟表与天体八音盒 Web Audio 音效** —— 柔和有韵律的黄铜擒纵轮滴答声、随手摇速度实时变化的细腻青铜齿轮共鸣声，以及每当行星跨越联珠线时奏响的空灵高音黄铜八音盒泛音（带静音开关）；以及 (6) **真正的离线导出功能** —— 20 秒制表太阳系仪影院 `.webm` 视频（齿轮微距啮合 → 爆炸分解 → 联珠巡礼 + 钟表乐声！）、3D `.obj` 黄铜太阳系仪网格以及 2 倍博物馆海报 `.png` 导出。

- 目标受众：高级制表与钟表机械爱好者、天文科普教育者、蒸汽朋克与古董器械设计迷、3D 艺术家与收藏家。
- 核心目标：打造一座博物馆珍宝级的 3D 机械黄铜太阳系仪，兼具令人着迷的可见啮合齿轮、温润宝石行星、爆炸分解机械美学与细腻钟表声学。
- 整体调性：十八世纪皇家天文台工艺：流光溢彩的车削黄铜、蚀刻黄道刻度、庄重温暖的烛光幽影。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36+ 个模块化 TypeScript 文件，分布在 src/orrery/（mechanics.ts 精确行星齿轮系齿数、传动比、开普勒 vs 展演角速度、黄经坐标与联珠求解器；finishes.ts 复古黄铜 / 镀铑银 / 氧化青铜 PBR 材质配置；state.ts 手摇相位、转速、爆炸百分比与选中行星状态）、src/scene/（gearBuilder.ts 程序化渐开线齿形 ExtrudeGeometry 轮辐黄铜直齿轮与伞齿轮，配烤蓝钢销轴；plinthAndDial.ts 车削八角桃花心木底座 + 高 DPI 蚀刻 360° 黄道黄铜 CanvasTexture 刻度盘 + 侧面旋转象牙柄黄铜手摇柄；planetsAndArms.ts 中央发光太阳灯、弯曲黄铜悬臂、程序化大理石纹宝石 CanvasTexture PBR 球体、地月副齿轮与土星镂空环；orreryEngine.ts Three.js 温暖博物馆布光、0–100% 齿轮系爆炸分解、5 组机位、20 秒制表导演运镜样条与 preserveDrawingBuffer）、src/audio/（clockworkAudio.ts 程序化擒纵滴答、随转速映射的黄铜齿轮转动声与联珠八音盒钟声，接通 MediaStreamDestination）、src/exporters/（objExporter.ts + webmOrreryFilm.ts），以及 src/components/（TopBar.tsx、OrreryViewport.tsx、EphemerisTable.tsx、ClockworkInspector.tsx、CrankTimeline.tsx、ExportModal.tsx）。
  - 首屏默认定格在温暖博物馆珍宝室 3/4 主视角：炽金太阳洒下戏剧性暖光高光，映照 24 枚啮合齿纹黄铜齿轮、蚀刻 360° 黄道圆盘、雕花桃花心木底座、青金石地月副齿轮以及镂空土星环！
  - 在 1440x900、1920x1080 与 390x844 移动端下运行完备的 Playwright 验证，覆盖开普勒 vs 展演速率切换、手摇柄拖动、一键六星联珠、0–100% 齿轮系爆炸分解、全部 3 种金属饰面、点击行星检视、5 组机位以及 OBJ/PNG/WebM 导出弹窗，确保零控制台错误与零 WebGL 报错。

## 变量
- [STUDIO_NAME] — 钟表仪工作室品牌（默认：「星仪坊」）。虚构的机械天文仪器工坊名称
- [ORRERY_TITLE] — 默认太阳系仪型号（默认：「大型黄铜太阳系仪 · VII 型」）。仪器铭牌标题
- [GEAR_SPEC] — 齿轮系规格徽章（默认：「24 枚啮合黄铜齿轮 · 开普勒齿比」）。机械复杂度标签
- [DIAL_TAG] — 黄道盘徽章（默认：「黄经 0°–360° · 齿轮爆炸分解」）。特色能力徽章
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-brass-mechanical-clockwork-orrery（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-brass-mechanical-clockwork-orrery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
