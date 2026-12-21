> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Christmas Toy Factory Assembly

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个迷人且充满机械魅力的 **Three.js 3D 圣诞老人玩具工坊与互动传送带装配线**（'[WORKSHOP_TITLE]'），为 [RECIPIENT_NAME] 制作一个特别的金色标签礼盒，由 [SENDER_NAME] 署名，并附上发货备注 '[TOY_NOTE]'。风格如同温暖的皮克斯遇上复古钟表机械的节日工坊（`#110D10` 温暖木料工厂暮色、`#1E1719` 黄铜螺栓控制台、`#C82632` 工坊珐琅绯红、`#1C6B4B` 玩具漆云杉绿、`#EAB950` 旋转头顶滑轮与火漆印章金、`#38BDF8` 霜冻天窗月光、`#F7F1E5` 工艺标签奶油色），架构 24+ 个模块化 TypeScript 文件：(1) **等距机械工坊大厅与蜿蜒黄铜橡木传送带** — 温暖木板地面、支撑旋转皮带驱动头顶黄铜滑轮轴的木梁、窗外积雪的磨砂冬窗，以及一条高架的环形/L 形带肋传送带，配有动画旋转钢辊与实时计数器显示（`Toys Dispatched: 4,218+`）；(2) **5 个雕塑感 3D 玩具蓝图与 4 个同步机械工位** — 程序化微型 3D `Steam Train`、`Nutcracker`、`Rocking Horse`、`Starlight Robot` 和 `Cozy Bear` 沿传送带经过：工位 1 `Craft Chute`（将原始雕刻木制玩具落到辊筒上）、工位 2 `Color Spray Arch`（喷出彩色雾气粒子并将玩具染成所选颜料！）、工位 3 `Satin Ribbon Wrapper`（机械钳臂将包装好的节日礼盒 + 蝴蝶结降到玩具上方！），以及工位 4 `Golden Wax-Stamp Press & Sleigh Chute`（垂直气动黄铜活塞伴随金色火花爆发向下冲压，然后将完成的礼物沿滑槽滑入圣诞老人的雪橇板条箱！）；(3) **4 个工坊相机，包括 `Follow Custom Crate Cam`** — `Workshop Isometric Hero`、`Spray & Wrap Station Close-Up`、**`Follow Custom Crate Cam`**（追踪你个性化的金色标签礼盒穿过每一个机械工位！），以及 `Overhead Pulley View`；(4) **触感操作杆与自定义礼物派送（`#gift=`）** — 选择 `Toy Blueprint`、`Paint Color`、`Wrap Pattern`、`Belt Speed (0.5x–2x)`，然后点击 **`Craft & Dispatch for [RECIPIENT_NAME]!`**，立即在流水线上生成一个发光的金色标签特别订单，并复制一个 `#gift=` 链接（收件人观看他们自己的礼物被建造、包装、盖章并揭晓！！）；以及 (5) **程序化工坊马林巴、齿轮咔嗒声与气动冲压音频 + 20 秒工厂参观 `.webm` 与官方北极派送标签 PNG 导出**！

- 受众：家庭、孩子、爱玩的团队、机械玩具爱好者，以及喜欢迷人动态鲁布·戈德堡世界的节日礼物赠送者。
- 目标：传递纯粹的触感机械乐趣——观看微型 3D 玩具在熙熙攘攘的木制传送线上被上色、包装、盖章并派送，而朋友的姓名就印在板条箱上。
- 基调：俏皮的绘本工程学：温暖的工坊木料、闪亮旋转的黄铜滑轮、清脆的珐琅玩具色彩、欢快的马林巴节奏，以及发自内心的喜悦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/factory/ 下架构 24+ 个模块化 TypeScript 文件（workshopHall.ts 木材工厂车间、霜冻月光窗户、旋转的头顶黄铜滑轮轴与等候雪橇箱，conveyorSystem.ts 高架橡木与黄铜传送轨道，带旋转滚轮与平滑物品路径进度 [0..1]，toyBlueprints.ts 5 个可识别的程序化 3D 玩具——Steam Train、Nutcracker、Rocking Horse、Starlight Robot 与 Cozy Bear——外加带金色收件人标签的包装丝带礼盒，assemblyStations.ts 动画 Craft Chute、带彩色雾气粒子的 Spray Paint Arch、Ribbon Wrapper 机械臂与带火花爆发的 Pneumatic Golden Wax-Stamp Press，factoryEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、4 个相机，包括实时 Follow Custom Crate Cam 与 20s 巡览模式）、src/audio/（factoryAudio.ts Web Audio 节奏性传送带滴答声、搪瓷喷涂嘶嘶声、机械包装机嗡嗡声、气动蜡封冲压闷响、雪橇发运铃声与俏皮工坊马林巴主题 + MediaStreamDestination）、src/store/（factoryStore.ts 带 #gift= 编码/解码）、src/exporters/（exportFactory.ts 20s Factory Tour WebM + 2x Official North Pole Dispatch Manifest PNG）以及 src/components/（FactoryHeader.tsx、WorkshopViewport.tsx、OperatorBenchDock.tsx、CustomCrateModal.tsx、ExportModal.tsx）。
  - 立即以 'Workshop Isometric Hero' 打开，玩具沿传送带主动移动，穿过 spray arch、ribbon wrapper 和 pneumatic wax-stamp press，实时发运计数器跳动，并有一个醒目的绯红-金色 'Craft Gift for [RECIPIENT_NAME]' 操作。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 回退方案，零控制台错误、零日历年、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：切换玩具蓝图与喷漆颜色，在 Follow Crate Cam 中触发 Custom Gift Crate Dispatch，验证全部 4 个相机与传送带速度，测试 #gift= 分享状态，并验证 PNG/WebM 导出模态框。

## 变量
- [WORKSHOP_TITLE] — 玩具工坊标题（默认：“Workshop No. 4”）。虚构的北极玩具装配车间
- [RECIPIENT_NAME] — 特别订单收件人（默认：“Oliver”）。名字会印在定制的 Golden-Tag 礼品箱上
- [SENDER_NAME] — 首席精灵／寄件人姓名（默认：“Aunt Clara & Santa's Crew”）。签署在官方派送标签上
- [TOY_NOTE] — 派送标签留言（默认：“Built by hand, wrapped in gold, cleared for Christmas Eve sleigh.”）。留言会印在派送证书上
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-christmas-toy-factory-assembly（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-christmas-toy-factory-assembly?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
