> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Christmas Champagne Gala Invite

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个炫目迷人的、融合 Gatsby 与冬季高级定制风格的 **Three.js 3D 装饰艺术圣诞夜香槟舞厅与 VIP 晚宴邀请工作室**（'[GALA_NAME]'），迎接尊贵嘉宾 [GUEST_NAME]，主办方为 [HOST_NAME]，着装要求为 '[DRESS_CODE]'。整体风格采用奢华的黑曜石、拉丝黄金与水晶香槟色调（`#08070B` 漆面黑曜石舞厅、`#15121B` 装饰艺术天鹅绒 HUD 卡片、`#E6C26B` 抛光 24K 装饰艺术旭日金、`#FBE9B7` 闪耀香槟琥珀、`#F6F2E9` 象牙白邀请卡纸、`#1D4D3E` 祖母绿常青点缀、`#C83E59` 高级定制玫瑰香槟色调），构建 22+ 个模块化 TypeScript 文件：(1) **装饰艺术黑曜石与黄金顶层舞厅** —— 几何旭日纹黄铜镶嵌大理石地面、高耸的拱形铁制竖框窗户，窗外展现飘雪的午夜天际线与隐约闪烁的远处灯光、宏伟的阶梯式 **旋转水晶节日吊灯** 投射出温暖的金色焦散光、白金色磨砂室内云杉花盆、镀金装饰艺术立柱，以及一台旋转的复古黄铜桌面留声机；(2) **交互式 3D 香槟软木塞弹出与 4 层水晶香槟杯塔** —— 一瓶雕塑般的绿金箔香槟酒瓶静立于由 20 只半透明玻璃香槟杯（`MeshPhysicalMaterial` / 玻璃菲涅尔高光）组成的闪耀 4 层金字塔旁：点击酒瓶或按下 `Pop & Pour Toast!`，让软木塞沿物理弧线向上飞出，伴随金色泡沫雾气迸发，倾斜酒瓶进行动画化的液态黄金倾泻注入，依次注满第 1 至第 4 层，生成 500+ 个闪耀上升的起泡金色气泡 + 缓慢飘落的金箔纸屑，并启用 `Clink Glasses` 微交互！；(3) **4 个迷人相机与舞厅氛围** —— 在 `Ballroom Hero Orbit`、`Coupe Tower Close-Up`、`Chandelier Vista` 和 `Snowy Window Lounge` 之间丝滑过渡，另有 3 种奢华氛围（`Midnight Gold`、`Velvet Emerald`、`Champagne Rose`）和 `Snowfall Outside` 滑块；(4) **程序化 1920 年代节日摇摆留声机与祝酒拟音** —— 丰富的 Web Audio 复古摇摆钢琴伴奏、温暖的行走立式贝斯、轻柔的刷奏吊镲/军鼓、清脆逼真的 **香槟软木塞弹出声（`thwop!`）**、嘶嘶起泡的倾倒声，以及共鸣的水晶玻璃碰杯声！；以及 (5) **浮雕装饰艺术 VIP 晚宴邀请函（`#gift=`）、2x 邀请函 PNG 与 20 秒软木塞弹出祝酒 `.webm` 导出** —— 打开一张 intricately framed 几何装饰艺术金箔 VIP 邀请函（`[GALA_NAME]`、`Cordially Invites [GUEST_NAME]`、`Hosted by [HOST_NAME]`、`[DRESS_CODE]`、交互式蜡金 `Accept with Delight` RSVP 印章！），自定义并复制 `#gift=` 链接，导出可打印的 2x 金箔 VIP 邀请函 PNG，或录制一段 20 秒 60fps 软木塞弹出祝酒 `.webm` 庆祝视频！

- 受众：活动主办方、奢侈品牌、情侣、派对策划师，以及希望送出迷人、高转化率装饰艺术圣诞夜邀请函与庆祝作品的送礼者。
- 目标：呈现即时的"黑领结冬季魔法"——闪耀的水晶香槟杯塔、可触感的软木塞弹出、闪烁的气泡、温暖的摇摆爵士乐，以及一张值得装裱的金箔 VIP 邀请函。
- 基调：迷人的 1920 年代冬季高级定制：深邃漆面黑曜石、几何旭日金、起泡香槟闪耀，以及毫不费力的优雅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cinzel（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cinzel（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/ballroom/ 下架构 22+ 个模块化 TypeScript 文件（artDecoHall.ts 几何放射状地板、高拱形雪景天际线窗户、镀金立柱与磨砂白金圣诞瓮，crystalChandelier.ts 多层旋转水晶吊灯带暖光点，champagneTower.ts 4 层金字塔由 20 个水晶杯组成，带动态琥珀色填充液位 + 镀金香槟瓶 + 物理软木塞发射 + 液体倾倒丝带，galaParticles.ts 500+ 个起泡金色气泡、金箔纸屑与窗外飘雪，phonographBuilder.ts 旋转黄铜喇叭留声机，galaEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、射线检测瓶/杯点击 & 4 个相机视角）、src/audio/（swingGalaAudio.ts 程序化 Web Audio 1920 年代节日摇摆钢琴/贝斯/鼓刷 + 逼真软木塞爆响、气泡倾倒声与水晶杯碰撞声 + MediaStreamDestination）、src/store/（galaStore.ts 带 #gift= 编码/解码）、src/exporters/（exportGala.ts 20 秒 Cork-Pop Toast WebM + 2x Gold-Foil VIP Invitation PNG）以及 src/components/（GalaHeader.tsx、BallroomCanvas.tsx、ToastDock.tsx、ArtDecoInviteModal.tsx、ExportModal.tsx）。
  - 立即在 'Midnight Gold' 下的 'Ballroom Hero Orbit' 中打开，展示闪烁的水晶杯塔在发光吊灯和雪景拱形窗下轻轻盈满金色气泡，并带有清晰诱人的 'Pop & Pour Toast!' 金色胶囊按钮。
  - 当 WebGL2 不可用时，包含丰富的插画式 Art Deco Canvas2D 回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证软木塞爆响/倾倒/碰撞交互、全部 4 个相机、3 种舞厅氛围、VIP Invitation RSVP 与自定义、#gift= 分享状态以及导出模态框。

## 变量
- [GALA_NAME] — 节日盛会标题（默认："Maison Etoile Gala"）。虚构的装饰艺术风格平安夜盛会标题
- [GUEST_NAME] — VIP 受邀嘉宾（默认："Olivia"）。烫金 VIP 邀请函上压印的嘉宾姓名
- [HOST_NAME] — 盛会主办人（默认："Julian & Celine"）。在 VIP 邀请函上签名的主办人
- [DRESS_CODE] — 晚宴着装说明（默认："Black Tie & Champagne Gold"）。印在装饰艺术风格 VIP 邀请卡上
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-christmas-champagne-gala-invite（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-christmas-champagne-gala-invite?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
