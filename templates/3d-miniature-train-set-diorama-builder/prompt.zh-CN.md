> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 微缩火车模型立体场景构建器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND_NAME] 打造一个令人无法抗拒的魔法般、博物馆桌面风格的 3D 微缩火车模型立体场景建造器，开场展示 '[SET_TITLE]'（'[LOCO_SPEC]'、'[VIEW_TAG]'）。在倒角深胡桃木展示桌内框出一个精心雕琢的 HO 比例阿尔卑斯模型铁路立体场景（`#141210` 温暖的收藏家工坊背景、黄铜铭牌点缀 `#D4A455`、机车绯红 `#C83E32`、松林祖母绿 `#3D6B52`、发光木屋琥珀 `#FBBF24`）：(1) **3 种可切换的闭合样条阿尔卑斯轨道布局**（`Alpine Figure-8 Trestle`、`Twin-Loop Mountain Pass`、`Lakeside Switchback`），采用真实双钢轨、风化木枕木、碎石道砟路基、拱形石质山体隧道洞口、横跨波光粼粼动态阿尔卑斯河流的高耸多排木栈桥，以及闪烁的轨旁信号灯 + 动态铁路道口栏杆！；(2) **铰接式蒸汽机车与 3 节复古车厢，具备真实机械运动学** —— 精细的程序化深祖母绿/绯红/黄铜 2-6-0 蒸汽机车，包含圆柱形锅炉、黄铜蒸汽穹顶、排障器、旋转辐条驱动轮、**动态往复式侧连杆**、发光的火箱余烬、穿透暮色/雪景的体积感**锥形前灯光束**、**有节奏的白色烟囱喷烟云团**（其喷烟节奏与车轮速度精确匹配），牵引煤水车及 3 节平滑铰接的转向架客车/观光车厢，温暖点亮的内窗在每个样条曲线上优雅倾斜！；(3) **交互式点击建造立体场景景观面板（50 步撤销/重做）** —— 点击桌面网格上任意开放地形槽位，放置、旋转或替换手工微缩景观件（`Alpine Half-Timber Chalet`、`Stone Village Bell Tower`、`Rotating Wooden Windmill`、`Lakeside Station Canopy`、`Dense Pine Forest Cluster`、`Timber Lumber Mill`、`Grazing Meadow & Barn`、`Campfire Clearing`），配有迷人的弹簧式落入弹跳动画！；(4) **4 种迷人的桌面光照与天气氛围**（`Morning Alpine Mist`、`Golden Autumn Afternoon`、`Blue-Hour Illuminated Village`、`Starlit Snowy Winter Night`，含轻柔飘落的雪花粒子、积雪覆盖的屋顶/松树，以及每座木屋和火车车厢上温馨的金色发光窗户！）；(5) **4 种沉浸式摄像机与触感黄铜调速器** —— `Tabletop Collector Orbit`、**`Locomotive Cab POV`**（坐在前踏板上一路冲过石质隧道、飞越木栈桥！）、`Bridge Trackside Low-Angle` 和 `20s Cinema Miniature Film`，搭配触感旋转式黄铜变压器速度拨盘（`Reverse ← Stop → Slow Steam → Express`）、即时 **`Sound Brass Whistle`** 拉绳按钮和 **`Toggle Crossing Gate`**；(6) **温馨的程序化铁路拟音（Web Audio）** —— 有节奏的、与速度同步的蒸汽 `chug-chug-chug` 喷烟声、逼真的轨道接缝 `clickety-clack` 声、浑厚的多管黄铜蒸汽汽笛声（`Tooooot-toot!`）、轨旁道口铃声，以及柔和的八音盒/阿尔卑斯微风背景音（带静音开关）；以及 (7) **真实离线导出** —— 20 秒微缩铁路影院 `.webm` 影片（4 镜头环绕 + 过桥 + 出隧道 + 完整蒸汽与汽笛音频！）、2x 桌面收藏家 `.png`，以及立体场景布局 `.json` 保存/加载。

- 受众：温馨游戏爱好者、模型铁路收藏家、3D 立体场景爱好者、创意技术专家和氛围视频制作者。
- 目标：交付一个暖心、无限迷人的 3D 桌面阿尔卑斯蒸汽铁路沙盒，让用户塑造村庄、拉响黄铜汽笛、跳入驾驶室视角穿越木栈桥，并导出魔法般的 20 秒微缩 WebM 影片。
- 基调：手工瑞士模型铁路传家宝：倒角胡桃木框架、发光的微缩木屋窗户、触感黄铜速度变压器。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/railway/ 下架构 28–36+ 个清晰分离的 TypeScript 模块（layouts.ts：3 条闭合 Catmull-Rom 3D 高山样条轨道定义，含桥梁、山体隧道洞口与交叉坐标；sceneryCatalog.ts：8 个可点击的微缩高山建筑/磨坊/森林；dioramaStore.ts：可编辑瓦片放置网格 + 50 步撤销/重做 + 火车油门/情绪状态）、src/scene/（tabletopBase.ts：带黄铜铭牌的倒角深胡桃木展示盒、雕塑式层叠高山丘陵、动态溪流与雪/草季节材质混合；trackBuilder.ts：双钢轨、木枕木、碎石道砟、木栈桥桥墩、石砌隧道洞口与闪烁道口闸门；locomotive.ts：精细的 2-6-0 蒸汽机车，含旋转辐条车轮、往复黄铜连杆、前照灯光束、烟囱蒸汽粒子发射器与 3 节带铰接的发光客车车厢；sceneryPieces.ts：手工打造的高山木屋（窗户亮灯）、旋转木制风车、湖畔车站、钟楼与松树林；weatherParticles.ts：高山降雪与烟囱木烟；railwayEngine.ts：Three.js 60fps 循环、Cab POV / Trackside / Orbit / 20s Film 相机、瓦片点击射线检测器与 preserveDrawingBuffer）、src/audio/（steamAudio.ts：速度同步的蒸汽喷气合成器、黄铜多音蒸汽汽笛、铁轨咔嗒声与道口铃，使用 MediaStreamDestination）、src/exporters/（webmDioramaFilm.ts + layoutJson.ts）以及 src/components/（TopBar.tsx、DioramaViewport.tsx、SceneryDock.tsx、BrassController.tsx、FilmTimeline.tsx、ExportModal.tsx）。
  - 以故事书般华丽的 Blue-Hour / Golden-Dusk 3/4 收藏级构图打开预合成画面：倒角胡桃木高山桌面，深红与黄铜色蒸汽机车喷着白烟，驶过波光粼粼河流上方高耸的木栈桥，四周环绕着发光的高山木屋、旋转木制风车与松树山脊！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试全部 3 条轨道布局、点击桌面槽位放置/交换景物与撤销/重做、全部 4 种光照/降雪情绪、全部 4 种相机视图（包括 Cab POV！）、Brass Speed 旋钮、Whistle 按钮、20s Cinema Film 播放以及 Export 模态框，且控制台或 WebGL 零错误。

## 变量
- [BRAND_NAME] — 模型铁路品牌（默认："GipfelBahn"）。虚构的阿尔卑斯模型铁路名称
- [SET_TITLE] — 默认立体模型套装（默认："Alpine Trestle · HO Tabletop Set"）。初始加载的微缩模型套装
- [LOCO_SPEC] — 机车徽章（默认："Steam 2-6-0 · 3 Vintage Coaches"）。机车车辆规格
- [VIEW_TAG] — 功能亮点徽章（默认："Diorama Builder · Cab POV · 20s Film"）。交互能力标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-miniature-train-set-diorama-builder（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-miniature-train-set-diorama-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
