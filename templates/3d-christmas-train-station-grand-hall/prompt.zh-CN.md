> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Christmas Train Station Grand Hall

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个令人惊叹、具有建筑纪念碑感的 **Three.js 3D 布杂艺术（Beaux-Arts）圣诞铁路大厅与机械翻页牌工作室**（'[STATION_NAME]'），将其宏伟的出发牌翻转为 '[BOARD_GREETING]'（`[DEST_LABEL]`），来自 [SENDER_NAME]。调色板捕捉阳光照耀的暖色石灰岩、天穹青金拱顶，以及闪耀的铁路黄铜（`#14110E` 暖色建筑黑曜石、`#221C16` 黄铜饰边车站 HUD、`#DEC9A4` 暖色博蒂奇诺石灰岩与阳光大理石、`#194D54` 拱顶天穹星座天花板青蓝、`#E8BD5B` 四面黄铜钟与金色星座星辰、`#A61E2B` 阳台花环蝴蝶结与登车 CTA、`#FFF3D6` 体积感冬日阳光光束），架构 24+ 个模块化 TypeScript 文件：(1) **纪念碑式布杂艺术大厅建筑与体积阳光光束** —— 高耸的拱形筒形穹顶绘有程序化 Canvas2D 青金天文星图，3 扇巨大拱形高侧窗倾泻出倾斜的半透明金色 **体积阳光光束**，伴随飘浮的阳光尘埃掠过反光大理石地砖，石灰岩栏杆阳台披挂点亮松枝花环与深红天鹅绒蝴蝶结，巨型闪耀大厅圣诞云杉，以及缓步行走的逆光通勤者剪影；(2) **标志性四面黄铜中央钟与实时咔嗒机械翻页出发牌** —— 圆形黄铜与大理石信息亭，顶部是传奇的四面发光蛋白石玻璃黄铜钟；外加一块宽幅、锐利清晰的 **3D 机械翻页出发牌**（通过清晰高分辨率翻页瓦片 Canvas2D 纹理动态渲染！）显示 5 条风景冬日特快线路，并在你点击 `Flip Greeting Board!` 或编辑 `[BOARD_GREETING]` / `[DEST_LABEL]` 时逐字母翻转第 1 行，1:1 同步于超满足的程序化 **Web Audio 翻页机械咔嗒-咔嗒-咔嗒** 拟音！；(3) **4 个建筑相机与 3 种大厅灯光氛围** —— `Grand Concourse Hero`、`Split-Flap Board Macro`、`4-Faced Brass Clock Orbit` 和 `Balcony Sunbeam Vista`；切换 `Golden Morning`（默认阳光尘埃光束！）、`Blue Hour Dusk` 和 `Midnight Starlight`；(4) **暖色大厅混响、翻页噼啪声、车站钟声与三角钢琴音频**；以及 (5) **可分享的 `#gift=` 车站抵达链接（抵达时自动翻转翻页牌！！）、2x 复古金箔登车票 PNG 与 20s 大厅 `.webm` 影片导出**！

- 受众：建筑爱好者、旅行者、怀旧爱好者，以及想要一个宏大、无可错认的标志性节日归家场景的赠礼者。
- 目标：呈现令人敬畏的建筑尺度——阳光斜照在四面黄铜钟与巨型圣诞树上，随后是翻页牌翻转到挚爱之人名字时那不可抗拒的机械咔嗒声。
- 基调：宏伟的布杂艺术永恒感：阳光照耀的暖色洞石、拱顶天穹青金、闪耀的铁路黄铜、清脆的机械咔嗒声，以及充满情感的归家。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/station/ 下架构 24+ 个模块化 TypeScript 文件（concourseArch.ts 布杂艺术（Beaux-Arts）石灰岩墙面、拱形高侧窗、天青色-金色穹顶天花板纹理、带点亮松枝花环的阳台与反光大理石地面，sunbeamsAndTree.ts 倾斜的体积光阳光光束、漂浮的阳光尘埃微粒、巨大的点亮大厅圣诞云杉与漫步通勤者剪影，brassCentralClock.ts 圆形大理石信息台与闪亮的 4 面发光蛋白石玻璃黄铜时钟，splitFlapBoard.ts 真正的逐字符动画翻牌画布渲染器，用于 6 行，包括可实时编辑的 `[BOARD_GREETING]` 与 `[DEST_LABEL]`，stationEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、4 个摄像机与 20s 自动导演 reel），src/audio/（stationAudio.ts Web Audio 快速翻牌瓦片咔嗒拟音、回响的黄铜车站钟声、柔和混响的大厅三角钢琴与微妙的大厅环境音 + MediaStreamDestination），src/store/（stationStore.ts 带 #gift= 编码/解码），src/exporters/（exportStation.ts 20s 大厅影片 WebM + 2x 复古登机牌 PNG），以及 src/components/（StationHeader.tsx、ConcourseViewport.tsx、ConcourseDock.tsx、BoardCustomizerDrawer.tsx、ExportModal.tsx）。
  - 立即在 'Golden Morning' 下的 'Grand Concourse Hero' 中打开，框住阳光照射的拱形天穹大厅、4 面黄铜时钟、巨大的点亮云杉，以及可见的发光翻牌板。
  - 当 WebGL2 不可用时，包含丰富的 Canvas2D 插画布杂艺术车站与可工作的翻牌回退方案，零控制台错误、零日历年份，以及零个 <a href='./'> 链接。

## 变量
- [STATION_NAME] — 宏伟终点站名称（默认值："Grand Winter Terminal"）。虚构的布杂艺术风格（Beaux-Arts）火车站大厅
- [BOARD_GREETING] — 翻牌式主视觉文案（默认值："MERRY CHRISTMAS MAYA"）。以大写形式翻转到翻牌显示屏第 1 行的消息
- [SENDER_NAME] — 登机牌签名（默认值："Elena & Noah"）。签在纪念版节日登机牌上
- [DEST_LABEL] — 特快线路副标题（默认值："NORTHSTAR EXPRESS · TRACK 25"）。印在第 2 行和登机牌上的副标题
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-christmas-train-station-grand-hall（默认值：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-christmas-train-station-grand-hall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
