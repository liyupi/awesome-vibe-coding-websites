> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圣诞市集礼物工坊

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建一款惊艳震撼、旗舰级的 **Three.js 3D 等轴测欧洲圣诞市集广场与实体 3D 奢华礼物包装/拆箱工坊**（「[PLAZA_NAME]」），由 [SENDER_NAME] 为 [RECIPIENT_NAME] 精心准备，礼盒中藏着「[GIFT_INSIDE]」。整体以童话老城节庆暖调雕琢（`#120D0C` 烤栗冬夜、`#211715` 热红酒桃花心木面板、`#9E212B` 香料热红酒绯红、`#E5B65C` 暖灯笼琥珀金、`#234B3A` 阿尔卑斯冷杉绿、`#FBF5EA` 暖雪与亚麻礼签象牙白），打造由 20+ 模块构成的 Three.js 双舞台杰作：(1) **模式 1 · 热闹的 3D 等轴测欧洲圣诞市集广场**（默认首屏着陆视图！）——覆着薄雪的鹅卵石广场四周环绕 **6 座暖光木屋摊位**（`热可可摊`、`木制玩具匠`、`香料烘焙坊`、`星光灯笼铺`、`玻璃饰品屋`，以及熠熠生辉的 **`礼物工坊`旗舰亭**）、一座带暖光灯泡缓缓旋转的 3D 微缩**节日旋转木马**、一片椭圆形**冰冻滑冰场**配轻盈滑行的风格化小村民、一棵耸立广场中央的**点亮冷杉圣诞树**、冒着火星微光的烤栗火盆、纵横广场上空的串灯花环、袅袅升腾的烟囱炊烟与漫天飘落的雪花；点击任意摊位即可弹出温馨市集风情卡片并奏响节日音效，点击 `礼物工坊`（或顶部模式切换胶囊）则平顺过渡至模式 2！(2) **模式 2 · 近景 3D 奢华礼物包装与拆箱工坊**——覆有天鹅绒的木质包装桌中央陈列一座高精细度 3D 实体礼盒，可自由定制 **3 种礼盒造型**（`经典纪念方盒`、`圆形帽盒`、`长形丝带礼盒`）、**5 款程序化 Canvas 纹理包装纸**（`传统苏格兰格纹`、`午夜金星芒`、`植物松枝铜版画`、`热红酒天鹅绒绯红`、`北欧雪花针织纹`）、**5 种缎面真丝丝带配色**搭配立体雕塑感 3D 双环蝴蝶结、**4 款节庆盒顶装饰**（`松枝冬青簇`、`肉桂八角香料`、`绯红火漆印章`、`金色铃铛`），以及一张实时 Canvas 渲染的**手写纸质礼物吊牌**（`致 [RECIPIENT_NAME] · 来自 [SENDER_NAME]`）；(3) **富有触感的 3D 交互解丝带与开盖拆箱体验**——点击/拖拽 **`解开丝带拆开礼物`**，实时观赏 3D 丝绸蝴蝶结双环松脱滑落、盒盖平顺抬起后翻、璀璨金色纸屑与星芒喷泉自盒中涌出，并展开散发暖光的节日礼卡揭晓 `[GIFT_INSIDE]` 与 `[SENDER_NAME]` 的真挚寄语（附 `重新包装礼物` 按钮！）；(4) **程序化 Web Audio 市集颂歌与拟音**——欢快的欧洲钟琴 + 温暖簧片手风琴和声颂歌（3 首可选广场旋律）、柔和无噪杂的火盆噼啪暖意、丝带摩挲声与欢庆拆箱乐段；(5) **可分享 `#gift=` 已包装礼盒链接 + 3D 拆箱 WebM 视频与可打印礼签 PNG 导出**——将选定的包装纸、丝带、盒顶装饰、盒型与贺卡正文完整编码进 `#gift=`（打开链接后直达礼物工坊模式中已包好的 3D 礼盒，等待收礼人亲手解开！），支持导出 **2x 高清可打印礼签与包装预览 PNG**，或录制带同步颂歌的 **15 秒市集至拆箱 3D `.webm` 短片**！

- 目标受众：送礼人、家庭用户、精品品牌以及节日爱好者——既想漫步探索充满魔力的雪夜欧洲广场，又想亲手包装并寄出一份华美的 3D 实体圣诞礼物。
- 目标：在等轴测市集首屏呈现令人惊叹的童话暖意，同时在包装、解开与分享个性化 3D 圣诞礼物的全过程中赋予真实触感喜悦。
- 调性：温暖的童话欧洲传统美学：暖琥珀发光市集木摊、热红酒绯红丝绒、清冽雪花星芒与发自心底的赠礼欢欣。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/fraunces (500, 600, 700)、@fontsource/dm-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在多个目录中构建 20+ 模块化 TypeScript 文件：src/plaza/（marketPlazaBuilder.ts 鹅卵石广场、6 座覆雪斜顶挂牌暖光木摊、旋转发光木马、带滑行村民的椭圆冰场、巨型闪烁广场树、架空串灯与火盆；wrappingTextures.ts 5 款无缝高清程序化 Canvas2D 奢华包装纸纹理——苏格兰格纹、金星芒、松枝铜版画、绯红丝绒、北欧针织——以及手写亚麻礼签纹理；giftBoxBuilder.ts 3 种可定制 3D 礼盒几何体，带独立铰接/抬升盒盖、缎带束带、动画解结 3D 双环蝴蝶结、4 款顶饰与欢庆纸屑喷泉；marketController.ts Three.js 双舞台控制器，在等轴测市集广场与近景礼物包装台之间平滑过渡，集成 OrbitControls、射线拾取摊位与蝴蝶结点击以及飘雪粒子）、src/audio/（marketAudio.ts 程序化 Web Audio 欧洲手风琴/钟琴颂歌 + 火盆噼啪声 + 丝带摩挲声 + 拆箱钟鸣 + MediaStreamDestination）、src/store/（marketStore.ts 含 #gift= URL 编解码）、src/exporters/（exportMarket.ts 15s 3D 拆箱 WebM + 2x 可打印礼签 PNG），以及 src/components/（MarketHeader.tsx、DualStageCanvas.tsx、StallVignetteToast.tsx、GiftAtelierPanel.tsx、UnboxedGiftModal.tsx、ExportModal.tsx）。
  - 默认以「等轴测市集广场」模式打开（暖光摊位、旋转木马、滑冰者、中央圣诞树、串灯、柔雪），并在顶栏/底栏显著位置提供金色「包装并寄出 3D 礼物 ->」模式切换器（而当通过 #gift= 链接进入时，直接打开「礼物工坊 · 等待拆封！」视图）。
  - 当 WebGL2 不可用时提供优雅的 Canvas2D 降级回退；零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下全面验证：探索市集摊位、无缝切换至礼物工坊、更换盒型/包装纸/丝带/顶饰、解开 3D 蝴蝶结并拆箱、重新包装、复制 #gift= 链接及导出弹窗。

## 变量
- [PLAZA_NAME] — 圣诞市集广场名称（默认值：「星灯冬集」）。虚构欧洲冬日市集广场名称
- [RECIPIENT_NAME] — 礼签收礼人姓名（默认值：「艾琳娜」）。手写于 3D 礼签上的收礼人姓名
- [SENDER_NAME] — 礼签赠礼人姓名（默认值：「卢卡斯与米娅」）。手写于 3D 礼签上的赠礼人姓名
- [GIFT_INSIDE] — 礼盒内的惊喜礼物（默认值：「冬日音乐会双人席门票」）。收礼人解开 3D 礼盒后揭晓的礼物内容
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/3d-christmas-market-gift-atelier（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-christmas-market-gift-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
