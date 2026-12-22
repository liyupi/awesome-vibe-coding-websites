> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 极地特快雪国列车礼物

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建一座令人叹为观止的殿堂级 **Three.js 3D 平安夜极地蒸汽列车雪国微缩沙盘与金色车票礼赠体验**（「[RAIL_NAME]」），由 [SENDER_NAME] 专程签发给 [RECIPIENT_NAME]，满载「[TICKET_GIFT]」驶向冬夜奇境。整体宛如一座博物馆级流光黄铜胡桃木节日铁道模型台（`#080E18` 深午夜云杉夜空、`#121A28` 深色铁道黄铜 HUD 面板、`#C62828` 漆面绯红蒸汽机车、`#E2B75B` 抛光机车黄铜与金色车票金箔、`#FFF4DC` 暖钨丝车厢灯窗、`#8CF5C6` 北极光翠辉、`#F2F6FA` 新雪积雪），以 20+ 模块化 Three.js 与 Web Audio 架构打造电影级奇观：（1）**样条曲线驱动的 3D 黄铜绯红蒸汽列车**——精雕细琢的程序化 3D 蒸汽机车（锅炉、黄铜蒸汽穹顶、排障器、炽热驾驶室炉膛、联动旋转辐条车轮与曲柄连杆、刺破风雪的体积光头灯光锥、烟囱源源不断升腾的白色蒸汽粒子），沿高架椭圆/环形 3D 样条轨道丝滑疾驰并呈现逼真转向架切线倾角，身后牵引 2 节暖灯木质客车厢与 1 节尾部**露天礼盒平板车**，满载一只系着绯红金边缎带的巨型 3D 礼盒；（2）**童话雪覆阿尔卑斯微缩沙盘**——车削红木圆形底座镶嵌黄铜铭牌（`[RAIL_NAME] · 致 [RECIPIENT_NAME]`），沙盘之上矗立弧形石拱高架桥、5 座覆雪半木构小屋（透出温暖窗光与袅袅炊烟）、密布覆霜冷杉树林、倒映星光的冰封滑冰池、村庄广场中央闪烁彩灯的高耸圣诞树、夜空中流动的极光丝带着色器以及 600+ 随风飞舞的 3D 雪花；（3）**4 组丝滑机位与实时黄铜机车控制台**——顺滑切换 `沙盘全景`、`机车驾驶室第一视角（Cab POV）`（置身车头光束之后亲历雪轨疾驰！）、`低角度轨旁追拍` 与 `星光俯瞰`；实时操控 `油门推杆`（`0–100%`）、触感十足的 `拉响蒸汽汽笛`（喷出高耸可见白汽柱 + 浑厚双音和声黄铜汽笛！）、`敲响黄铜车铃`、`风雪强度` 以及 3 种夜空氛围（`极光午夜`、`银月晴夜`、`平安夜金暮`）；（4）**互动 3D 礼盒车厢拆箱与金色登车票**——点击平板车上的 3D 礼盒（或底部 `开启礼盒车厢` 按钮），列车随即缓缓减速进站，缎带蝴蝶结解开、盒盖在金色星芒中弹启，展开一张带压纹齿孔的**金色登车票与冬日信笺**（承载 `[TICKET_GIFT]`、收礼人、送礼人与真挚祝福），并支持点击交互式检票打孔！（5）**程序化蒸汽/汽笛/雪橇铃音频、`#gift=` 分享链接与 20 秒电影级 WebM / 金色车票 PNG 导出**——随车速同步律动的 Web Audio 蒸汽节奏声、双音黄铜汽笛和弦、清脆车铃与温馨八音盒伴奏；支持 `#gift=` 分享链接编码、2x 高清金色车票与沙盘明信片 PNG，以及真正的 20 秒多机位**节日特快 `.webm` 电影级影片导出器**！

- 目标受众：家庭、怀旧影迷、送礼人以及任何渴望拥有冬日经典电影般震撼 3D 互动圣诞体验的访客。
- 建设目标：在第一帧即唤起电影级鸡皮疙瘩般的感动——闪耀绯红蒸汽机车在极光之下驶过雪色石桥——并与畅快的驾驶室第一视角探索及金色车票赠礼融为一体。
- 风格基调：电影感冬日奇境——深邃阿尔卑斯靛蓝夜色中透出暖钨丝车厢灯火、抛光黄铜光泽、晶莹雪粒微光与真挚怀旧暖意。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/fraunces (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 按 20+ 模块化 TypeScript 文件组织架构：src/world/（trackSpline.ts 负责平滑闭合 CatmullRom 铁道样条曲线、木枕、钢轨与石拱高架桥；locomotiveBuilder.ts 负责精细黄铜绯红蒸汽机车及旋转车轮/连杆/头灯光锥/蒸汽发射器；coachesAndGiftCar.ts 负责 2 节暖灯客车厢与可点击 3D 丝带礼盒平板车及解带掀盖动画；alpineVillage.ts 负责带 Canvas 黄铜铭牌的红木底座、木构雪屋、闪烁巨型圣诞树、霜松、冰湖与极光天穹着色器；snowParticles.ts 负责 3D 飘雪与开箱星芒迸发；expressEngine.ts 负责 Three.js 主控、OrbitControls、含驾驶室第一视角在内的 4 组平滑机位、射线投射点击礼盒车厢以及 20 秒自动电影导演模式）、src/audio/（trainAudio.ts 负责车速同步程序化 Web Audio 蒸汽韵律、双音黄铜汽笛、车铃、温馨钟琴及 MediaStreamDestination）、src/store/（expressStore.ts 负责 #gift= URL 编解码）、src/exporters/（exportExpress.ts 负责 20 秒电影 WebM 与 2x 金色车票 PNG 导出），以及 src/components/（ExpressHeader.tsx、ExpressCanvas.tsx、BrassThrottleDeck.tsx、GoldenTicketModal.tsx、GiftCustomizerDrawer.tsx、ExportModal.tsx）。
  - 页面打开即刻置身「极光午夜」天穹下的「沙盘全景」视角：绯红机车喷吐白汽驰过石拱桥与流光巨型圣诞树，温暖头灯光束照亮皑皑新雪，并配有克制不遮挡画面的「点击礼盒车厢拆礼」轻提示胶囊。
  - 当 WebGL2 不可用时提供优雅的 Canvas2D 插画降级方案；保持零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：切换全部 4 组机位（含驾驶室第一视角）、操作油门/汽笛/车铃控件、切换夜空氛围、点击礼盒车厢开启金色车票、定制 #gift= 链接及打开导出弹窗。

## 变量
- [RAIL_NAME] — 节日特快线路名称（默认：「北极星铁道」）。虚构冬日铁路线路名称
- [RECIPIENT_NAME] — 持票人姓名（默认：「诺亚」）。印于金色车票与红木黄铜铭牌上的收礼人姓名
- [SENDER_NAME] — 送礼人姓名（默认：「艾玛与爸爸」）。签署节日特快专列的送礼人署名
- [TICKET_GIFT] — 金色车票礼遇内容（默认：「金色车票 · 暖冬山林秘境之旅」）。藏于列车礼盒车厢中的专属礼物体验
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-polar-express-snow-train-gift（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-polar-express-snow-train-gift?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
