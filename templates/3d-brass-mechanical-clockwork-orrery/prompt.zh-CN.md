> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 黄铜机械发条太阳系仪

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一座极其精巧、博物馆珍藏级的 3D 黄铜机械钟表太阳系仪，展示 '[ORRERY_TITLE]'（'[GEAR_SPEC]'、'[DIAL_TAG]'）。将这件传世黄铜仪器陈列于烛光映照的桃花心木天文柜中（`#0B0A09` 黑曜石博物馆柜体环绕、温暖做旧黄铜 `#D4A853`、发光的金色太阳核心 `#FBBF24`、浓郁桃花心木 `#3B1E14`、青金石蓝 `#2563EB` 点缀）：(1) **精密程序化啮合黄铜齿轮传动系与八角桃花心木底座** —— 车削八角桃花心木与黄铜镶嵌底座，顶部覆以清晰高 DPI 蚀刻的 **`CanvasTexture` 黄铜黄道罗盘与 360° 经度环**，其上冠以中央阶梯式同心套筒，容纳 **24 个真正啮合的程序化渐开线齿黄铜正齿轮与锥齿轮**，带辐条、倒角轮缘、发蓝钢销、外露滴答摆动的锚形擒纵轮，以及一个旋转的侧面 **象牙柄黄铜驱动曲柄**！包含一个丝滑的 **`Exploded Gear-Train Slider (0%–100%)`**，以清晰的机械引导线垂直分离每一层同心黄铜齿轮层与套筒！；(2) **6 颗雕塑宝石行星 + 弯曲黄铜臂上的绕行月球子齿轮** —— 发光的磨砂金白炽太阳球体，向弯曲华丽黄铜悬臂投射温暖点光源，悬臂托举：`Mercury`（抛光黑曜石）、`Venus`（奶油雪花石膏）、`Earth`（大理石纹青金石，带一条动画子齿轮臂环绕银色 `Moon`！）、`Mars`（红色红玉髓）、`Jupiter`（带状金色碧玉，带 2 枚微小绕行月钉）、以及 `Saturn`（带状虎眼石，被一枚雕刻花丝黄铜环环绕！）—— 全部严格与其驱动黄铜齿轮同步运动！；(3) **开普勒天文比例 vs 展览速度 + 会合查找器** —— 切换 `True Keplerian Orbital Ratios` 与 `Balanced Exhibition Cadence`，向前或向后平滑拖动 **Revolutions / Hand-Crank Scrubber**，点击 `Snap Grand Conjunction`（将所有 6 颗行星沿 0° 经度对齐！）、`Earth-Moon Syzygy`，或点击任意行星以查看其精确齿轮齿比（`e.g. 88:24`）、轨道速度与实时黄道经度（`0°–360°`）；(4) **3 种博物馆饰面与 5 种钟表摄影机位** —— 饰面（`Antiqued Florentine Brass`、`Brushed Silvered Rhodium`、`Oxidized Bronze & Copper`）与机位（`Treasury Hero`、`Gear-Train Macro`、`Overhead Ecliptic Dial`、`Earth-Moon Sub-Gear`、`20s Horology Cinema Orbit`）；(5) **温暖钟表与天体音乐盒 Web Audio** —— 柔和节奏的黄铜擒纵滴答声、随曲柄速度缩放的精致青铜齿轮系共振，以及每当行星穿越会合线时鸣响的空灵高音域黄铜音乐盒泛音（带 Mute 开关）；以及 (6) **真实离线导出** —— 20s 钟表太阳系仪电影 `.webm` 影片（微距齿轮啮合 → 爆炸分离 → 会合扫掠 + 钟表鸣响！）、3D `.obj` 黄铜太阳系仪网格、以及 2x 博物馆海报 `.png` 导出。

- 受众：钟表与钟表学爱好者、天文教育者、蒸汽朋克/古董设计爱好者、3D 艺术家与收藏家。
- 目标：交付一座博物馆珍藏级机械 3D 黄铜太阳系仪，具有令人着迷的可见啮合齿轮、发光宝石行星、爆炸齿轮系物理与精致钟表声学。
- 基调：18 世纪皇家天文台工艺：闪亮车削黄铜、蚀刻黄道数字、虔诚温暖的烛光阴影。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/orrery/ 下架构 28–36+ 个模块化 TypeScript 文件（mechanics.ts 精确行星齿轮系齿数、传动比、开普勒与展演角速度、黄经与合相求解器，finishes.ts 仿古黄铜 / 镀银铑 / 氧化青铜 PBR 配置，state.ts 曲柄相位、速度、爆炸 % 与选中行星状态），src/scene/（gearBuilder.ts 程序化渐开线齿 ExtrudeGeometry 辐条黄铜正齿轮与锥齿轮，配发蓝钢销钉，plinthAndDial.ts 车削八角桃花心木底座 + 高 DPI 蚀刻 360° 黄道黄铜 CanvasTexture 表盘 + 旋转侧边象牙柄黄铜手摇曲柄，planetsAndArms.ts 中央发光太阳灯、弯曲黄铜悬臂、程序化大理石纹宝石 CanvasTexture PBR 球体、地月子齿轮与土星金银丝环，orreryEngine.ts Three.js 温暖博物馆灯光、0–100% 爆炸齿轮系分离、5 个相机、20s 钟表导演样条与 preserveDrawingBuffer），src/audio/（clockworkAudio.ts 程序化擒纵滴答、速度映射黄铜齿轮嗡鸣与合相八音盒钟声，配 MediaStreamDestination），src/exporters/（objExporter.ts + webmOrreryFilm.ts），以及 src/components/（TopBar.tsx、OrreryViewport.tsx、EphemerisTable.tsx、ClockworkInspector.tsx、CrankTimeline.tsx、ExportModal.tsx）。
  - 以温暖博物馆珍藏风格的 3/4 英雄视角预合成打开，发光金色太阳在 24 个啮合齿齿轮、蚀刻 360° 黄道盘、雕刻桃花心木底座、青金石地月子齿轮和金银丝土星环上投射戏剧性黄铜高光！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试开普勒与展演速度、手摇曲柄拖动、吸附大合相、0–100% 爆炸齿轮系、全部 3 种金属饰面、点击行星、5 个相机，以及 OBJ/PNG/WebM 导出模态框，且控制台或 WebGL 零错误。

## 变量
- [STUDIO_NAME] — 钟表工作室品牌（默认：“Astronoma”）。虚构的机械仪器工坊
- [ORRERY_TITLE] — 默认太阳系仪型号（默认：“Grand Brass Orrery · Model VII”）。仪器铭文标题
- [GEAR_SPEC] — 齿轮传动规格徽章（默认：“24 Meshing Brass Gears · Keplerian”）。机械复杂度标签
- [DIAL_TAG] — 黄道盘徽章（默认：“Ecliptic 0°–360° · Exploded Train”）。功能徽章
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-brass-mechanical-clockwork-orrery（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-brass-mechanical-clockwork-orrery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
