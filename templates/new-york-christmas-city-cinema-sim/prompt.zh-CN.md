> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 纽约圣诞城市影院模拟

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个惊艳夺目、电影级的 **Three.js 3D 纽约圣诞城市降雪模拟与电影工作室**（'[PLAZA_NAME]'），展示来自 [SENDER_NAME] 的发光招牌 '[MARQUEE_LINE]'，并附上纪念留言 '[CARD_NOTE]'。调色板唤起经典曼哈顿假日电影氛围（`#060B16` 冬季蓝调暮光、`#111B2E` 装饰艺术玻璃 HUD、`#F5C469` 暖色石灰岩与旗舰云杉金、`#E03E36` 红宝石装饰与尾灯光晕、`#F5B700` 黄色出租车反射琥珀色、`#9DD6FF` 泛光灯照亮的溜冰场冰面、`#F2F6FC` 飘雪），架构于 22+ 个模块化 TypeScript 文件之上：(1) **宏伟旗舰广场与下沉式溜冰场**——层叠花岗岩步道、高耸的 30 层分层 3D 圣诞云杉树，配有 1,200+ 个实例化闪烁暖色/金色/红宝石色/祖母绿色童话灯、层叠缎带花环、旋转的多面玻璃水晶树顶星、镀金庭院雕塑焦点、节日常青柱廊拱门，以及一个镜面般反光的下沉式溜冰场，场内有 14 个平滑动画的滑冰剪影沿 8 字形样条滑行，并带有发光的冰刀轨迹闪光；(2) **灯火通明的装饰艺术大道与鲜活交通**——高耸的退台式石灰岩摩天大楼，带有程序化亮窗立面纹理、发光的暖色百货商店节日橱窗、动态纹理化显示 `[MARQUEE_LINE]` 的发光招牌、覆着薄雪的湿润大道沥青路面，承载 10 辆动画黄色出租车 + 一辆节日双层巴士，带有明亮的前灯光锥、红色刹车灯和闪烁的地面反射，外加升腾的白色街道通风口蒸汽缕和 900+ 片风驱动的 3D 雪花；(3) **5 个电影级相机装置与自动导演胶片**——在 `Plaza Hero Orbit`（支持交互式拖拽环绕）、`Cab Dashcam POV`（沿雪夜大道直行掠过巨树！）、`Ice Rink Low Glide`、`Midtown Drone Crane` 和 `Holiday Window Dolly` 之间进行丝滑插值的切换/俯冲，外加一键 `Cinema Auto-Director` 故事板时间线；(4) **氛围与活城市控制**——切换 3 种灯光氛围（`Blue Hour Dusk`、`Midnight Blizzard`、`Golden Frost`），调节 `Snowfall Intensity`、`Traffic & Skater Tempo`、`Tree Sparkle Mode`（`Classic Warm`、`Ruby & Gold`、`Northern Crystal`），并通过实时抽屉和 `#gift=` 分享链接个性化 `[MARQUEE_LINE]` / `[CARD_NOTE]`；(5) **程序化曼哈顿冬季爵士四重奏与 20 秒 60fps `.webm` 城市电影导出**——丰富的 Web Audio 爵士四重奏（行走低音提琴、刷擦军鼓、温暖 Rhodes 冬季和弦、偶尔的弱音铜管华彩、远处的雪橇铃与微妙的大道环境音）干净地路由到一个真正的 20 秒多镜头 **60fps 假日城市电影 `.webm` 导出器**（自动编排 4 个相机镜头，可选微妙黑边！）外加 **2x Midtown Holiday Postcard PNG**！

- 受众：创作者、品牌、节日贺卡发送者，以及寻找难忘的、可个性化并导出为电影的 3D 城市圣诞模拟的城市电影爱好者。
- 目标：带来即时的“天哪，这竟然在 WebGL 中实时运行？！”时刻——标志性的发光树、溜冰场、黄色出租车和实时 3D 飘雪，并轻松导出电影。
- 基调：标志性的冬夜大都市浪漫：温暖的金色窗光映衬深暮靛蓝、湿润的出租车倒影、清脆的雪，以及丝绒般的节日爵士。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/world/ 下架构 22+ 个模块化 TypeScript 文件（citySkyline.ts：Art Deco 退台式塔楼，带程序化亮窗与节日店面 canvas 纹理 + 动态发光跑马灯广告牌；flagshipTree.ts：多层云杉 + 1,200+ 实例化闪烁 LED + 旋转水晶星 + 柱廊拱门；skatingRink.ts：反光冰面广场 + 14 个样条动画滑冰人物与冰痕；avenueTraffic.ts：湿反射大道 + 动画黄色出租车 + 带车头灯光锥与尾灯的节日巴士；atmosphereFx.ts：900+ 3D 风吹雪花 + 上升的街道通风口蒸汽缕 + 金色散景光晕精灵；nycCinemaEngine.ts：Three.js 控制器，pixelRatio <= 1.5、OrbitControls、5 个电影摄影机装置、自动化 20s 4 镜头导演剪辑与微妙的电影构图），src/audio/（manhattanJazzAudio.ts：程序化 Web Audio 冬季爵士四重奏 + 铃铛 + 城市冬风 + MediaStreamDestination），src/store/（cinemaStore.ts，带 #gift= 编码/解码），src/exporters/（exportCityFilm.ts：20s 60fps 同步音频 WebM + 2x Midtown Postcard PNG），以及 src/components/（CinemaHeader.tsx、CityViewport.tsx、DirectorConsole.tsx、MarqueeGiftDrawer.tsx、FilmExportModal.tsx）。
  - 立即以 'Plaza Hero Orbit' 打开，在 'Blue Hour Dusk' 下取景高耸发光的云杉、有滑冰者移动的发光滑冰场、在雪中大道上巡游的闪亮黄色出租车，以及动态 `[MARQUEE_LINE]` 招牌。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 回退方案，零控制台错误、零日历年、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨全部 5 个摄影机、3 种灯光氛围、跑马灯自定义、#gift= 分享状态和 PNG/WebM 导出模态框进行全面验证。

## 变量
- [PLAZA_NAME] — 大都会广场名称（默认：“Midtown Winter Plaza”）。原创虚构的冬季大道广场标题
- [MARQUEE_LINE] — 发光招牌文字（默认：“MERRY CHRISTMAS · MAYA”）。在 3D 大道中渲染的发光招牌信息
- [SENDER_NAME] — 影片寄件人签名（默认：“Elena & Noah”）。签署在节日明信片和影片片尾字幕上
- [CARD_NOTE] — 节日明信片留言（默认：“May your season glow with snowfall, warm lights, and timeless magic.”）。显示在导出的明信片和礼物揭晓上
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接指向 https://vibefather.ai/t/new-york-christmas-city-cinema-sim（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/new-york-christmas-city-cinema-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
