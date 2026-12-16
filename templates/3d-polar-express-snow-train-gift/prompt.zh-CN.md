> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Polar Express Snow Train Gift

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个令人惊叹的 Titan 级 **Three.js 3D 平安夜极地蒸汽火车雪景立体模型与 Golden-Ticket 礼物体验**（'[RAIL_NAME]'），由 [SENDER_NAME] 为 [RECIPIENT_NAME] 派送，承载 '[TICKET_GIFT]'。风格如同博物馆级的黄铜与胡桃木发光假日火车桌面（`#080E18` 深午夜云杉天空、`#121A28` 深色铁路黄铜 HUD 面板、`#C62828` 漆面深红机车、`#E2B75B` 抛光机车黄铜与 Golden Ticket 箔、`#FFF4DC` 温暖钨丝车厢车窗、`#8CF5C6` 北方极光辉光、`#F2F6FA` 新积雪堆），设计一个 20+ 模块的 Three.js 与 Web Audio 展示杰作：(1) **样条动画 3D 黄铜与深红蒸汽火车** — 精细的程序化 3D 蒸汽机车（锅炉、黄铜圆顶、排障器、发光的驾驶室火箱、动画辐条车轮与曲柄连杆、穿透雪花的体积前灯锥、从烟囱喷出的滚滚白色蒸汽粒子）沿高架椭圆/8 字形 3D 样条平滑行驶，具有真实的转向架切线倾斜，牵引 2 节暖光木质客车 + 尾部 **开放式礼物平板车**，载着一个巨大的深红与金色丝带系结的 3D 礼物；(2) **魔法白雪覆盖的阿尔卑斯立体模型** — 车削桃花心木圆形底座，镶嵌黄铜铭牌（`[RAIL_NAME] · FOR [RECIPIENT_NAME]`）、弯曲石拱高架桥、5 座雪顶半木结构小屋，带有温暖发光的窗户与烟囱烟雾、茂密的霜冻松树、反光溜冰池塘、高耸的中央村庄圣诞树，闪烁彩色灯光、夜空中的动画极光丝带着色器，以及 600+ 风吹 3D 雪花；(3) **4 个丝滑相机与实时黄铜机车控制台** — 在 `Diorama Hero`、`Locomotive Cab POV`（在前灯后方沿着雪地轨道行驶！）、`Low Trackside Chase` 和 `Overhead Starlight` 之间平滑切换；实时控制 `Throttle`（`0–100%`）、触感 `Pull Steam Whistle`（可见的高蒸汽喷射 + 丰富的双音谐波黄铜汽笛！）、`Ring Brass Bell`、`Snowstorm` 强度，以及 3 种天空氛围（`Aurora Midnight`、`Silver Moon`、`Golden Eve Dusk`）；(4) **交互式 3D 礼物车开箱与 Golden Ticket** — 点击平板车上的 3D 礼物（或 `Open Gift Car` 按钮），让火车在车站缓缓减速，缎带蝴蝶结与盖子伴随金色星爆弹开，展开一张压花打孔的 **Golden Boarding Ticket 与节日信件**（`[TICKET_GIFT]`、收件人、发件人、个人祝福），并带有交互式车票打孔点击！；以及 (5) **程序化蒸汽/汽笛/雪橇铃音频、`#gift=` 分享 URL 与 20 秒影院 WebM / Golden Ticket PNG 导出** — 逼真的速度同步 Web Audio 蒸汽咔嚓声、黄铜汽笛和弦、铃声、节日音乐盒伴奏、`#gift=` 分享链接编码器、2x 高 DPI Golden Ticket 与立体模型明信片 PNG，以及真实的 20 秒多相机 **Holiday Express `.webm` 影片导出器**！

- 受众：家庭、怀旧爱好者、送礼者，以及任何寻求一场令人惊叹的 3D 互动圣诞体验的人，仿佛直接出自冬季影院经典。
- 目标：带来瞬间的电影级鸡皮疙瘩——闪亮的深红机车在发光极光下绕过雪光照亮的桥梁——结合欢乐的驾驶室探索与 Golden Ticket 赠礼。
- 基调：电影般的冬日奇观：温暖钨丝车厢灯光映衬深阿尔卑斯靛蓝、闪亮抛光黄铜、清脆雪花闪耀，以及真挚的怀旧感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/world/ 下架构 20+ 个模块化 TypeScript 文件（trackSpline.ts 闭合平滑 CatmullRom 铁路样条 + 木制枕木 + 钢轨 + 拱形石质高架桥，locomotiveBuilder.ts 精细的黄铜与深红色蒸汽机车，带动态车轮/连杆/前灯/烟雾发射器，coachesAndGiftCar.ts 2 节暖光客车车厢 + 可点击的丝带系扎 3D Gift Car，带动态蝴蝶结解开与盖子弹开动画，alpineVillage.ts 桃花心木底座配帆布黄铜铭牌、木制小屋、闪烁的巨型云杉树、覆霜松树、冰封池塘与极光天穹着色器，snowParticles.ts 3D 风吹雪与礼物拆箱星爆，expressEngine.ts Three.js 控制器，带 OrbitControls、4 个平滑相机机位（包括 Cab POV）、射线检测 Gift Car 点击与 20s 自动电影导演模式），src/audio/（trainAudio.ts 程序化 Web Audio 速度锁定蒸汽喷气声、双音黄铜汽笛、铃声、轻柔节日钟琴 + MediaStreamDestination），src/store/（expressStore.ts 带 #gift= URL 编码/解码），src/exporters/（exportExpress.ts 20s Cinema WebM + 2x Golden Ticket PNG），以及 src/components/（ExpressHeader.tsx、ExpressCanvas.tsx、BrassThrottleDeck.tsx、GoldenTicketModal.tsx、GiftCustomizerDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Diorama Hero' 模式在 'Aurora Midnight' 天空下打开，机车喷着蒸汽驶过拱形石桥与巨型亮灯圣诞树，温暖的前灯光束照在新鲜雪地上，并显示一个清晰且不遮挡视线的 'Click Gift Car to Unwrap' 提示胶囊。
  - 当 WebGL2 不可用时，包含优雅的 Canvas2D 插画式回退方案，零控制台错误、零日历年、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下全面验证全部 4 个相机（包括 Cab POV）、油门/汽笛/铃铛控制、天空氛围、点击 Gift Car 打开 Golden Ticket、自定义 #gift= 链接以及导出模态框。

## 变量
- [RAIL_NAME] — 假日特快线路名称（默认：“Northstar Rail”）。虚构的冬季铁路线路名称
- [RECIPIENT_NAME] — 持票人姓名（默认：“Noah”）。收件人姓名会印在 Golden Ticket 与黄铜基座上
- [SENDER_NAME] — 礼物赠送者姓名（默认：“Emma & Dad”）。在假日派送信上签名的赠送者
- [TICKET_GIFT] — 金票礼物（默认：“Golden Ticket · Cozy Mountain Getaway”）。在列车礼品车厢内揭晓的礼物体验
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-polar-express-snow-train-gift（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-polar-express-snow-train-gift?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
