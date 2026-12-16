> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Christmas Market Gift Atelier

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个惊艳夺目的、Titan 级 **Three.js 3D 等距欧洲圣诞集市广场 & 实体 3D 奢华礼盒包装/拆盒工坊**（'[PLAZA_NAME]'），专为 [RECIPIENT_NAME] 打造、由 [SENDER_NAME] 送出，内藏 '[GIFT_INSIDE]'。风格为故事书般的旧城节日暖意（`#120D0C` 烤栗子冬夜、`#211715` 热红酒红木面板、`#9E212B` 香料热红酒绯红、`#E5B65C` 暖灯笼琥珀金、`#234B3A` 阿尔卑斯冷杉绿、`#FBF5EA` 暖雪与亚麻吊牌象牙白），工程化打造一个 20+ 模块的 Three.js 双阶段杰作：(1) **模式 1 · 熙攘的等距 3D 欧洲圣诞集市广场**（默认落地主视觉视图！）——覆雪的鹅卵石广场，四周环绕 **6 个暖光木制摊位**（`Mulled Cocoa`、`Wooden Toymaker`、`Spiced Bakery`、`Star Lanterns`、`Glass Ornaments`，以及发光的 **`Gift Atelier` 旗舰摊位**）、一座带暖色灯泡的旋转 3D 微缩 **节日旋转木马**、一个椭圆形 **冰冻溜冰场**，上面有微小的、平滑滑行的风格化村民、一棵高耸的 **中央点亮广场云杉**、发光的栗子火盆与余烬、纵横交错于广场上空的串灯花环、升腾的烟囱烟雾，以及飘落的雪花；点击任意摊位会显示一张温馨的集市小景卡片并响起节日音效，而点击 `Gift Atelier`（或顶部模式胶囊按钮）会平滑过渡到模式 2！；(2) **模式 2 · 特写 3D 奢华礼盒包装 & 拆盒工坊**——一个华丽的高细节 3D 实体礼盒，居中放置于天鹅绒铺盖的木制包装桌上，可自定义 **3 种盒型轮廓**（`Classic Keepsake`、`Round Hatbox`、`Long Ribbon Case`）、**5 种程序化 Canvas 纹理包装纸**（`Heritage Tartan`、`Midnight Gold Starburst`、`Botanical Pine Toile`、`Mulled Velvet Crimson`、`Nordic Snowflake Knit`）、**5 种缎面丝绸缎带颜色**，配雕塑感 3D 双环蝴蝶结、**4 种节日顶饰**（`Pine & Holly Sprig`、`Cinnamon & Star Anise`、`Crimson Wax Seal`、`Golden Jingle Bell`），以及一张实时 canvas 渲染的 **手写纸质礼品吊牌**（`To [RECIPIENT_NAME] · From [SENDER_NAME]`）；(3) **触感交互式 3D 解缎带 & 弹盖拆盒**——点击/拖拽 **`Untie Ribbon & Unbox`**，观看 3D 丝绸蝴蝶结环松开并滑落、盒盖平滑抬起并向后倾斜、一束璀璨的金色纸屑与闪光喷泉从盒中迸发，以及一张发光的节日礼品卡揭示 `[GIFT_INSIDE]` 与来自 `[SENDER_NAME]` 的私人留言（带 `Re-Wrap Gift` 按钮！）；(4) **程序化 Web Audio 集市颂歌 & 拟音**——欢快的欧洲钟琴 + 温暖簧风琴和声颂歌（3 首可选广场旋律）、细微的无人群嘈杂火盆暖意噼啪声、丝绸缎带窸窣声，以及节日拆盒号角声；以及 (5) **可分享的 `#gift=` 已包装礼盒 URL + 3D 揭晓 WebM & 可打印礼品吊牌 PNG 导出**——将所选的确切包装纸、缎带、顶饰、盒型和礼品信编码进 `#gift=`（直接打开即进入 Gift Atelier 模式中已包装好的 3D 礼盒，准备好让收礼者拆开！），导出 **2x 高 DPI 可打印礼品吊牌 & 包装预览 PNG**，或录制一段 **15 秒集市到拆盒的 3D `.webm` 影片**，配合同步颂歌！

- 受众：送礼者、家庭、精品品牌，以及既想探索神奇雪景欧洲广场、又想拥有一个可包装并送出的华丽 3D 实体礼盒的节日爱好者。
- 目标：在等距集市主视觉中呈现令人瞠目的故事书般暖意，并在包装、解缎带和分享个性化 3D 圣诞礼物时带来触感愉悦。
- 基调：温暖的欧洲故事书传承：发光的琥珀色集市摊位、热红酒绯红天鹅绒、清冽的雪花闪光，以及真挚的赠礼喜悦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（500、600、700）、@fontsource/dm-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/plaza/ 下构建 20+ 个模块化 TypeScript 文件（marketPlazaBuilder.ts 鹅卵石广场、6 个带尖顶雪顶和悬挂招牌的发光木制市集摊位、旋转发光旋转木马、带滑行村民人物的椭圆形溜冰场、巨型闪烁广场树、头顶彩灯串与余烬火盆，wrappingTextures.ts 5 种程序化无缝高 DPI Canvas2D 奢华包装纸纹理——Tartan（格纹）、Gold Starburst（金色星芒）、Botanical Pine（植物松枝）、Velvet Crimson（丝绒绯红）、Nordic Knit（北欧针织）——外加手写亚麻礼品标签纹理，giftBoxBuilder.ts 3 种可定制 3D 礼盒几何体，带独立铰链/提拉式盒盖、缎带束带、动画解开的 3D 双环蝴蝶结、4 种顶部装饰与庆祝彩纸喷泉，marketController.ts Three.js 双阶段控制器，在等距市集广场（Isometric Market Plaza）与特写礼品包装台（Close-Up Gift Wrapping Bench）之间无缝切换，带 OrbitControls、射线检测摊位与蝴蝶结点击、飘落雪花），src/audio/（marketAudio.ts 程序化 Web Audio 欧洲手风琴/钟琴颂歌 + 火盆噼啪声 + 丝绸缎带沙沙声 + 拆封提示音 + MediaStreamDestination），src/store/（marketStore.ts 带 #gift= URL 编码/解码），src/exporters/（exportMarket.ts 15s 3D Reveal WebM + 2x Printable Gift Tag PNG），以及 src/components/（MarketHeader.tsx、DualStageCanvas.tsx、StallVignetteToast.tsx、GiftAtelierPanel.tsx、UnboxedGiftModal.tsx、ExportModal.tsx）。
  - 默认以 'Isometric Market Plaza' 模式打开（发光摊位、旋转旋转木马、滑冰者、中央树、彩灯串、轻柔雪花），并在页眉/停靠栏中直接放置醒目的金色 'Wrap & Send 3D Gift ->' 模式切换器（当打开 #gift= URL 时，则直接以 'Gift Atelier · Ready to Untie!' 打开！）。
  - 当 WebGL2 不可用时，包含优雅的 Canvas2D 回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下彻底验证，覆盖探索市集摊位、无缝切换到 Gift Atelier 模式、更改盒形/包装纸/缎带/顶部装饰、解开 3D 蝴蝶结并拆盒、重新包装、复制 #gift= URL 以及导出弹窗。

## 变量
- [PLAZA_NAME] — 圣诞集市广场名称（默认：“MarktLicht”）。虚构的欧洲冬季集市场地名
- [RECIPIENT_NAME] — 礼签收礼人（默认：“Elena”）。手写在 3D 礼签上的收礼人
- [SENDER_NAME] — 礼签送礼人（默认：“Lukas & Mia”）。手写在 3D 礼签上的送礼人
- [GIFT_INSIDE] — 盒子里的惊喜（默认：“Winter Concert Tickets for Two”）。收礼人解开 3D 盒子时揭晓的礼物
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-christmas-market-gift-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-christmas-market-gift-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
