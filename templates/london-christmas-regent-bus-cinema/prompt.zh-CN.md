> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# London Christmas Regent Bus Cinema

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个令人惊叹、电影级的 **Three.js 3D 伦敦圣诞大道与双层巴士模拟工作室**（'[ROUTE_TITLE]'）， featuring 发光巴士 LED 头牌 '[BUS_DESTINATION]'，来自 [SENDER_NAME]，并附纪念便签 '[TICKET_NOTE]'。调色板唤起光亮的伦敦西区假日影院感（`#070B14` 泰晤士暮色海军蓝、`#131B2B` 传统石板灰 HUD、`#D21F2B` 标志性伦敦绯红双层巴士与电话亭、`#F7D174` 明亮扫掠的金色天使之翼光篷、`#FFF3D1` 温暖店面与上层车窗辉光、`#8CC8FF` 湿沥青雨雪镜面光泽），架构 24+ 个模块化 TypeScript 文件：(1) **弯曲乔治亚石灰岩大道与 7 座纪念性金色天使之翼光篷** — 宏伟的弯曲新古典主义立面，配有程序化照明的百货商店圣诞橱窗、拱形上窗扇、磨砂屋顶檐口、标志性发光红色英式电话亭、黑色铁制路灯柱，以及 7 座扫掠对称的 **发光金色天使之翼与星光头顶光篷**，由数百个实例化暖色 LED 灯泡构成，横跨整条雪覆大道！；(2) **主角动画红色双层圣诞巴士与亮黑出租车** — 精细的两层雕塑感红色伦敦巴士沿弯曲湿反射沥青平滑滑行，上下层内饰温暖照明、剪影乘客、常青保险杠花环、实时动态 Canvas2D 发光 LED 头牌（`[BUS_DESTINATION]`）、明亮体积前灯、双红色尾灯，伴随 6 辆动画黑色伦敦出租车，透过 900+ 片飘落 3D 雪花投射闪烁街道倒影；(3) **5 套电影级摄像机装置与自动化 20 秒导演剪辑** — 在 `Angel Canopy Hero Orbit`、`Upper-Deck Front-Row POV`（正坐在顶层前窗玻璃处，直接从高耸的金色天使光篷下方滑行！！）、`Sidewalk Bus Tracking`、`Red Phone-Box Street View` 和 `West-End Aerial Crane` 之间丝滑过渡；(4) **实时售票员与氛围控制** — 切换 3 种伦敦冬季氛围（`Twilight Rain-Snow`、`Frosty Midnight`、`Golden Boxing Dusk`），调节 `Bus Speed`、`Snowfall`、`Canopy Shimmer`，按下 `Ring Bus Bell`（正宗双响！），并将 `[BUS_DESTINATION]` / `[SENDER_NAME]` / `[TICKET_NOTE]` 实时自定义到 `#gift=` 分享链接中；以及 (5) **程序化大本钟钟声与伦敦冬季爵士音频 + 20 秒 60fps `.webm` 影片与复古红色巴士票 PNG 导出**！

- 受众：旅行爱好者、假日影片创作者、奢侈品牌，以及想要一个 unmistakable 伦敦圣诞视觉展示品的礼物赠送者。
- 目标：在第一帧就带来瞬间鸡皮疙瘩——扫掠的金色天使之翼悬浮在滑行于雪伦敦灯光中的红色双层巴士上方，外加一段难忘的上层 POV 乘车体验。
- 基调：标志性英国冬季影院感：发光金色天使光篷、漆面伦敦绯红、湿沥青夜间倒影，以及温暖的威斯敏斯特钟声。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/london/ 下架构 24+ 个模块化 TypeScript 文件（avenueSpline.ts 扫掠式弯曲湿反射乔治亚风格道路与人行道，georgianFacades.ts 新古典主义石灰岩建筑，带程序化暖色百货商店节日橱窗与红色电话亭，angelCanopies.ts 7 道发光扫掠式金色天使之翼头顶 LED 光拱，doubleDeckerBus.ts 精细的红色双层圣诞巴士，带发光内饰、动态 `[BUS_DESTINATION]` LED 头牌、保险杠花环与车头灯 + 动画黑色伦敦出租车，londonWeather.ts 900+ 飘落 3D 雪花与湿焦散地面反射，londonEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、5 个电影级相机，包括 Upper-Deck Front-Row POV 与自动化 20s 多镜头导演剪辑），src/audio/（londonWinterAudio.ts 程序化 Web Audio 威斯敏斯特大本钟钟声、温暖爵士铜管/钢琴、双响售票员铃与轻柔街道落雪 + MediaStreamDestination），src/store/（londonStore.ts 带 #gift= 编码/解码），src/exporters/（exportLondonFilm.ts 20s 60fps Cinema WebM + 2x Vintage London Bus Ticket PNG），以及 src/components/（LondonHeader.tsx、LondonViewport.tsx、RouteDirectorDock.tsx、DestinationGiftDrawer.tsx、ExportModal.tsx）。
  - 立即在 'Twilight Rain-Snow' 下的 'Angel Canopy Hero Orbit' 中打开，展示弯曲于红色双层圣诞巴士上方的发光金色天使之翼光拱、闪烁的湿路反射，以及发光的 `[BUS_DESTINATION]` LED。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下，对所有 5 个相机（尤其是 Upper-Deck POV）、光照氛围、巴士铃、自定义 LED 头牌、#gift= 分享链接和导出弹窗进行全面验证。

## 变量
- [ROUTE_TITLE] — 伦敦假日线路（默认值："West End Line 25"）。虚构的伦敦冬季巴士线路
- [BUS_DESTINATION] — 发光 LED 头牌（默认值："MERRY CHRISTMAS · CHARLOTTE"）。3D 红色双层巴士上发光的终点站文字
- [SENDER_NAME] — 车票寄送人签名（默认值："Oliver & Emma"）。签在复古伦敦假日巴士车票上
- [TICKET_NOTE] — 假日车票留言（默认值："Golden angel lights, snowy streets, and bright winter nights."）。印在纪念版红色巴士车票上
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/london-christmas-regent-bus-cinema（默认值：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/london-christmas-regent-bus-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
