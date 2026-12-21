> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Christmas Carousel Winter Fair

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个明亮、充满欢乐的 **Three.js 3D 维多利亚式音乐圣诞旋转木马与冬季游乐场工作室**（'[FAIR_NAME]'），向 [RIDER_NAME] 发放一张金色乘坐票，来自 [SENDER_NAME]，心愿为 '[TICKET_WISH]'。配色唤起温暖璀璨的冬季游乐场怀旧氛围（`#080B16` 冬季游乐场暮色、`#191322` 天鹅绒售票亭 HUD、`#B91C2E` 扇贝形顶棚绯红、`#F6EBD4` 奶油色帐篷面板与彩绘骏马、`#F3C45A` 追逐爱迪生灯泡与扭绞黄铜立柱、`#1F5E45` 节日常青花环、`#EBF4FF` 清新广场积雪），架构 24+ 个模块化 TypeScript 文件：(1) **华丽双层维多利亚旋转木马亭与 160+ 追逐爱迪生灯泡** —— 八角镀金檐口饰带，配有温暖发光的节日饰带面板；扇贝形绯红与奶油色尖顶屋顶，顶端饰有发光的金色星形尖饰；镜面切面中心柱反射温暖童话灯光；车削橡木平台甲板；以及 160+ 个实例化爱迪生灯泡，由 4 种实时追逐模式驱动（`Marquee Chase`、`Twinkle`、`Golden Wave`、`Steady Warm`）；(2) **12 只雕塑动画驯鹿、腾跃骏马与天鹅绒雪橇** —— 可辨识的铰接式程序化 3D 木马（拱起的颈部、飘逸的鬃毛、彩绘镀金马鞍）、系着绯红丝带的带角节日驯鹿，以及 2 辆双座绯红雪橇战车，沿垂直黄铜立柱以错开的谐波正弦波平滑上下浮动；(3) **雪中游乐场广场与 4 个魔法相机（包括 `Reindeer Rider POV`！）** —— 周围环绕覆霜松树、一间温馨发光的金色售票亭、发光灯笼，以及 700+ 片飘落的雪花；在 `Fairground Hero Orbit`、**`Reindeer Rider POV`**（骑乘在一只上下浮动的镀金驯鹿正后方，眺望旋转的雪中游乐场！）、`Canopy Marquee Close-Up` 和 `Starlight Overhead` 之间平滑切换；(4) **实时游乐场操作员控制台与程序化卡利俄佩管风琴音频** —— 调节 `Spin Speed`（`0–2x`）、`Light Chase`、`Snowfall`、`Melody`（`Winter Waltz`、`Reindeer Polka`、`Starlight Lullaby`），以温暖正宗的 **Web Audio 蒸汽卡利俄佩管风琴音管、黄铜钟琴与雪橇铃** 合成；以及 (5) **穿孔金色乘坐票（`#gift=`）、2x 票券 PNG 与 20 秒游乐场 `.webm` 影片导出**！

- 受众：家庭、怀旧爱好者、主题艺术粉丝，以及渴望纯粹欢乐与温暖金色光辉的节日礼物赠送者。
- 目标：激发瞬间的童真惊奇——看着 160 个温暖灯泡在飘雪中绕旋转的绯红与金色旋转木马追逐，然后直接跳上一只上下浮动的驯鹿乘坐。
- 基调：欢乐的复古游乐场温暖：发光的爱迪生灯泡金色、漆面绯红天鹅绒、欢快的卡利俄佩管风琴华尔兹，以及旋转的暮色雪花。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/fair/ 下架构 24+ 个模块化 TypeScript 文件（pavilionBuilder.ts 扇贝形绯红奶油色屋顶、镀金饰带檐口、镜像中央立柱、橡木转盘与黄铜轨道，edisonBulbs.ts 160+ 个实例化发光跑马灯灯泡，含 4 种动画追逐算法，carouselSteeds.ts 雕塑式程序化 3D 腾跃马匹、带鹿角的驯鹿与天鹅绒雪橇战车安装在黄铜杆上，带交错谐波上下浮动，winterPlaza.ts 雪地游乐场地、结霜的云杉、售票亭、温暖灯笼与 700+ 雪花，carouselEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、4 个相机，包括实时移动的 Reindeer Rider POV 与 20s 自动导演 reel）、src/audio/（calliopeAudio.ts Web Audio 蒸汽卡利俄珀管风琴，带轻柔颤音、钟琴与雪橇铃演奏 3 首原创节日旋律 + MediaStreamDestination）、src/store/（fairStore.ts 含 #gift= 编码/解码）、src/exporters/（exportFairFilm.ts 20s Fairground WebM + 2x Perforated Golden Ride Ticket PNG）以及 src/components/（FairHeader.tsx、CarouselViewport.tsx、OperatorDock.tsx、RideTicketModal.tsx、ExportModal.tsx）。
  - 立即以 'Fairground Hero Orbit' 打开，旋转木马欢快旋转，160 个 Edison 灯泡在雪地广场上追逐温暖金色，并有一个醒目的 'Hop On · Reindeer POV' 按钮。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下全面验证所有 4 个相机（包括 Reindeer Rider POV）、所有 4 种灯光追逐模式、旋转速度、Golden Ride Ticket 自定义与 #gift= URL 以及导出模态框。

## 变量
- [FAIR_NAME] — 冬季游乐场标题（默认：“Grand Winter Fair”）。虚构的历史假日游乐场
- [RIDER_NAME] — 金票骑乘者（默认：“Sophie”）。印在 Golden Ride Ticket 上的宾客姓名
- [SENDER_NAME] — 赠票人签名（默认：“Dad & Mom”）。签在纪念旋转木马票上
- [TICKET_WISH] — 金票祝福语（默认：“May every season spin with wonder, laughter, and warm lights.”）。印在带孔 Golden Ride Ticket 上
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-christmas-carousel-winter-fair（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-christmas-carousel-winter-fair?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
