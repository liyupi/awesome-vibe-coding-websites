> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 阿尔卑斯圣诞缆车影片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个极具诗意、电影级的 **Three.js 3D 欧洲阿尔卑斯圣诞电车城市模拟与电影工作室**（'[LINE_NAME]'），展示来自 [SENDER_NAME] 的、带有发光电车头牌 '[TRAM_SIGN]' 的电车，并附上纪念便签 '[TICKET_WISH]'。配色唤起温暖的瑞士/维也纳雪夜胶片摄影质感（`#0A111D` 阿尔卑斯暮色藏青、`#162233` 传统黄铜 HUD 石板灰、`#C8322B` 漆面传统电车朱红、`#F4EAD5` 奶油色车窗饰边与复古票纸、`#F2C96B` 温暖煤气灯与糕点店琥珀色、`#93E2FF` 间歇性受电弓电火花青蓝、`#EBF4FF` 清新阿尔卑斯屋顶积雪），架构于 22+ 个模块化 TypeScript 文件之上：(1) **精细传统木质圣诞电车与受电弓火花**——多部件程序化 3D 复古欧洲电车，沿闭合弯曲样条轨道平滑滑行，带转向架切线倾斜，朱红色下车身、奶油色上层天窗、散发温暖光芒的车内与乘客剪影、定制的前部常青花环配深红蝴蝶结、显示 `[TRAM_SIGN]` 的动态发光目的地牌、穿透落雪的体积感温暖车头灯光束，以及接触架空接触网的铰接菱形车顶受电弓，伴随逼真的间歇性电蓝白色火花爆发与微小灯光闪烁；(2) **雪中老城鹅卵石大道、运河桥与山墙联排房屋**——带镜面湿雪质感的鹅卵石街道，镶嵌双钢轨，拱形石桥横跨柔和反光的冰封深色运河，捕捉温暖金色灯光倒影，14 栋各具特色的雪顶欧洲山墙联排房屋，配有发光的温暖糕点店/书店橱窗，横跨街道的松枝与灯泡花环，发光的广场钟楼，远处月光下的雪顶阿尔卑斯山峰，撑伞漫步的冬日行人，以及 800+ 片轻柔飘移的 3D 雪花；(3) **5 个诗意电影机位与自动导演模式**——在 `Bridge Sidewalk Hero`（可交互环绕）、`Tram Driver Cab POV`（透过结霜的前部黄铜车窗直视发光轨道与飘雪！）、`Lantern Cafe Window`、`Snowfall Overhead Crane` 和 `Clock-Tower Panorama` 之间丝滑过渡；(4) **触感传统电车控制台与个性化（`#gift=`）**——控制 `Tram Speed`、触感 `Ring Brass Bell`（经典双响！）、`Trigger Pantograph Spark`、`Snowfall` 强度、3 种夜晚氛围（`Twilight Cobbles`、`Midnight Frost`、`Golden Candlelight`），并通过 `#gift=` 分享链接实时自定义 `[TRAM_SIGN]`、`[SENDER_NAME]` 和 `[TICKET_WISH]`；(5) **程序化欧洲冬日音景与 20 秒 60fps `.webm` 影片 + 复古电车票 PNG**——速度同步的 Web Audio 轻柔钢轨咔嗒声、清脆的双击黄铜电车铃、电火花噼啪声、柔和的远处冬日手风琴华尔兹，以及雪夜微风，汇入真实的 20 秒多镜头 **60fps 阿尔卑斯电车 `.webm` 影片导出器**，外加 **2x 穿孔复古节日电车票 PNG**！

- 受众：旅行浪漫主义者、冬日美学爱好者、电影创作者，以及渴望宁静、身临其境的欧洲平安夜场景的节日礼物赠送者。
- 目标：让观者瞬间感到被传送到一座雪中的苏黎世/维也纳桥上，温暖深红的圣诞电车伴着轻柔铃声驶过发光的灯笼窗。
- 基调：私密的欧洲冬日电影感：温暖琥珀色咖啡馆光晕映衬石板蓝雪色、怀旧的黄铜钟声、清脆的湿鹅卵石倒影，以及温柔的惊奇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/world/ 下构建 22+ 个模块化 TypeScript 文件（tramSpline.ts 闭合弯曲鹅卵石大道样条曲线、双钢轨、接触网杆与架空线，heritageTram.ts 朱红与奶油色木质有轨电车、发光的乘客内饰、车头松枝花环、实时 canvas `[TRAM_SIGN]` 头牌、前照灯光束与可动火花发射受电弓，alpineOldTown.ts 拱形石桥、反光深色运河、14 栋带程序化暖色糕点/商店橱窗纹理的山墙雪顶欧式联排房屋、街道花环、钟楼与远处雪峰，winterCrowdAndSnow.ts 漫步的冬季行人、800+ 雪花与青色受电弓火花爆发发射器，tramCinemaEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、5 个相机与自动化 20s 4 镜头电影导演）、src/audio/（alpineTramAudio.ts Web Audio 速度同步铁轨咔嗒声、双响黄铜电车铃、火花噼啪声、柔和冬季手风琴华尔兹与夜风 + MediaStreamDestination）、src/store/（tramStore.ts 含 #gift= 编码/解码）、src/exporters/（exportTramFilm.ts 20s 60fps Cinema WebM + 2x Vintage Perforated Tram Ticket PNG），以及 src/components/（TramHeader.tsx、TramViewport.tsx、ConductorDock.tsx、SignboardGiftDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Twilight Cobbles' 下的 'Bridge Sidewalk Hero' 打开，画面为发光的朱红圣诞电车滑过覆雪的拱形运河桥，下方是发光的街道花环与温暖的联排房屋窗户。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 回退方案，零控制台错误、零日历年、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下，全面验证全部 5 个相机（包括 Tram Driver POV）、电车铃/火花触发、灯光氛围、头牌自定义、#gift= 分享链接和导出模态框。

## 变量
- [LINE_NAME] — 传统有轨电车线路（默认：“Alpenbahn Line 25”）。虚构的欧洲假日电车路线
- [TRAM_SIGN] — 电车目的地头牌（默认：“MERRY CHRISTMAS · CLARA”）。渲染在 3D 电车车顶上的发光目的地文字
- [SENDER_NAME] — 车票寄件人签名（默认：“Lukas & Sophie”）。签在复古假日电车车票上
- [TICKET_WISH] — 复古车票祝词（默认：“Warm lanterns, falling snow, and bright winter journeys.”）。印在纪念电车车票上
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-alpine-christmas-tramway-film（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-alpine-christmas-tramway-film?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
