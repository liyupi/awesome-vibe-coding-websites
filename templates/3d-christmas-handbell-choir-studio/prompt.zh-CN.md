> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Christmas Handbell Choir Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个极具触感与共鸣感的 **Three.js 3D 可演奏圣诞黄铜手铃合唱团与颂歌音序器工作室**（'[CHOIR_NAME]'），为 [RECIPIENT_NAME] 献上一场节日演奏会，由 [SENDER_NAME] 呈献，节目单备注为 '[PROGRAM_NOTE]'。风格仿照烛光摇曳的巴洛克冬季温室（`#12070A` 演奏厅酒红阴影、`#210D12` 天鹅绒谱架面板、`#7E1122` 深绯红软垫合唱桌布、`#ECC25E` 镜面抛光铸黄铜手铃、`#FFF2CC` 闪烁细蜡烛光与声学冲击波金色、`#1E4D3B` 冬青与松枝桌旗），架构 24+ 个模块化 TypeScript 文件：(1) **烛光天鹅绒桌上的 15 只精确缩放 3D 铸黄铜英式手铃**——车床旋制的金属 PBR 黄铜铃铛横跨 2 个完整八度（`C4` 至 `C6`，左侧物理尺寸更大、音色更深沉，右侧更小、更明亮！），配有黑色环状皮革手柄、黄铜铃舌、在悬停/演奏时微妙悬浮的雕刻音符徽章，两侧点缀闪烁蜂蜡细蜡烛、冬青枝与温暖音乐会散景；(2) **富有表现力的提-摆-鸣 3D 物理与扩散金色声波涟漪**——点击任意 3D 铃铛或按下映射键盘按键（`A–L`、`W–P`）即可将铃铛从软垫天鹅绒上平滑提起，快速甩腕划出弧线，生成按音高调校色相/半径的扩散发光**金色声学环波 + 火花微粒**，并支持真正的 `Hand Damp`（按 Space 将鸣响的铃铛止音放回天鹅绒上！）；(3) **物理建模模态黄铜铃合成器**——丰润的 Web Audio 加法/FM 模态铃引擎，建模真实青铜分音比率（`0.5` 嗡鸣、`1.0` 基频、`1.2` 小三度 tierce、`2.0` 标称、`3.0`  shimmer），细微敲击瞬态，与 3D 桌面匹配的左右立体声声像，以及温暖的大教堂卷积/反馈混响；(4) **5 首自动演奏节日颂歌 + 交互式钢琴卷帘颂歌音序器**——按 `Perform Carol` 观看全部 15 只 3D 铃铛在 5 首原创节日颂歌编曲中魔法般升起并在 3D 和声中舞动，或切换打开简洁的 **16 步钢琴卷帘作曲器**，编写并循环你自己的原创手铃颂歌（`BPM`、`Hall Reverb`、`Lighting Mood`：`Candlelight`、`Cathedral Blue`、`Golden Eve`）；以及 (5) **可分享的音乐 `#gift=` 献词链接、2x 浮雕演奏会节目单 PNG 与 20 秒同步音频演奏会 `.webm` 导出**！

- 受众：音乐爱好者、家庭、节日合唱团粉丝、交互音频爱好者，以及想要赠送可演奏音乐圣诞体验的送礼者。
- 目标：让点击一只闪闪发光的 3D 黄铜铃铛的触感与声音如此华丽丰润——并让观看全部 15 只铃铛随颂歌起舞如此迷人——以至于用户立刻演奏并分享它。
- 基调：温暖烛光音乐会共鸣：镜面明亮的铸黄铜、奢华绯红天鹅绒、闪烁青铜泛音，以及精致的演奏会优雅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/playfair-display（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/playfair-display（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/choir/ 中架构 24+ 个模块化 TypeScript 文件（bellScale.ts：15 个调音音高 C4-C6，包含物理铃铛半径、高度、键盘绑定和 5 个节日颂歌音符图表；bellGeometry.ts：精细的车削黄铜手铃轮廓、皮革环手柄和铃舌；recitalHallStage.ts：软垫深红色天鹅绒合唱桌、冬青松枝桌旗、闪烁蜂蜡锥形蜡烛和温暖大厅散景；acousticRings.ts：敲击铃铛时扩展的金色 3D 声波冲击波和闪烁粒子；choirEngine.ts：Three.js 控制器，pixelRatio <= 1.5、OrbitControls、射线检测铃铛敲击、抬升-轻弹-阻尼弹簧运动学和 3 个大厅摄像机），src/audio/（handbellSynth.ts：模态青铜泛音 Web Audio 合成器，带立体声桌面声像、大厅混响和阻尼包络 + MediaStreamDestination），src/store/（choirStore.ts：自定义钢琴卷帘模式和 #gift= URL 编解码器），src/exporters/（exportRecital.ts：20s 同步音频演奏 WebM + 2x 浮雕演奏节目单 PNG），以及 src/components/（RecitalHeader.tsx、BellStageViewport.tsx、CarolAndPianoRollDock.tsx、ProgramGiftModal.tsx、ExportModal.tsx）。
  - 从高架指挥家英雄视角立即打开闪烁的 15 铃烛光深红色桌面，带有轻柔的烛光闪烁、微妙的音符提示，以及醒目的金色 'Perform Carol' 和 'Click Bells or Press A–L' 邀请。
  - 当 WebGL2 不可用时，包含一个丰富的可玩 Canvas2D 15 铃回退方案，零控制台错误、零日历年、零 <a href='./'> 链接。

## 变量
- [CHOIR_NAME] — 手铃合唱团名称（默认：“Winter Ringers Choir”）。虚构的节日手铃乐团
- [RECIPIENT_NAME] — 音乐会受赠人姓名（默认：“Clara”）。印在浮雕演奏会节目单上
- [SENDER_NAME] — 演奏会赠礼人签名（默认：“Nora & Sam”）。签署在音乐礼物赠言上
- [PROGRAM_NOTE] — 音乐会节目单赠言（默认：“May clear brass harmonies fill your winter with peace and joy.”）。显示在浮雕节目单卡片上的留言
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-christmas-handbell-choir-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-christmas-handbell-choir-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
