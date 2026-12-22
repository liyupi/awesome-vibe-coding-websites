> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圣诞手铃合唱团工作室

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
打造一座极具触感与共鸣感的 **Three.js 3D 可演奏圣诞黄铜手铃合唱团与颂歌音序器工作室**（「[CHOIR_NAME]」），呈现一场由 [SENDER_NAME] 献给 [RECIPIENT_NAME] 的节日音乐会，并附节目单寄语「[PROGRAM_NOTE]」。整体视觉致敬烛光摇曳的巴洛克冬日音乐学院（`#12070A` 音乐厅酒红暗影、`#210D12` 天鹅绒谱架面板、`#7E1122` 深绯红软垫合唱桌布、`#ECC25E` 镜面抛光铸造黄铜手铃、`#FFF2CC` 摇曳长蜡烛火光与声波金辉、`#1E4D3B` 冬青松枝桌旗），架构 24 个以上模块化 TypeScript 文件：(1) **烛光天鹅绒桌上的 15 支精准比例 3D 铸铜英式手铃**——车削成型的金属 PBR 黄铜手铃跨越整整 2 个八度（`C4` 至 `C6`，左侧体型更大、音色更低沉，右侧更小巧、音色更清亮！），配备黑色环形皮质提手、黄铜铃舌、悬停/演奏时轻柔浮现的雕刻音名徽章，四周点缀摇曳的蜂蜡长烛、冬青枝叶与温暖音乐厅焦外光斑；(2) **富有表现力的提铃—挥击—鸣响 3D 物理动态与扩散金色声波涟漪**——点击任意 3D 手铃或按下映射键盘按键（`A–L`、`W–P`）即可将手铃从软垫天鹅绒上平稳提起，甩出利落的腕部挥击弧线，释放随音高动态调整色相与半径的发光**金色声学环形波 + 星火微粒**，并支持真实的`手按止音`（按下空格键即可将鸣响中的手铃压回天鹅绒台面止音！）；(3) **物理建模模态黄铜手铃合成器**——丰润的 Web Audio 加法/FM 模态钟声引擎，模拟真实青铜泛音比例（`0.5` 低沉嗡鸣、`1.0` 基频、`1.2` 小三度泛音、`2.0` 标称音、`3.0` 闪烁高泛音），搭配细腻的敲击瞬态、与 3D 桌面位置一一对应的左右立体声声像，以及温暖的教堂卷积/反馈混响；(4) **5 首自动演奏节日颂歌 + 交互式钢琴卷帘颂歌音序器**——点击`演奏颂歌`即可欣赏全部 15 支 3D 手铃在 5 首原创节日颂歌编曲中凌空起舞、立体和声，也可展开精致的 **16 步钢琴卷帘作曲器** 编写并循环播放你自己的原创手铃颂歌（支持 `BPM`、`音乐厅混响`、`灯光氛围`：`烛光晚宴`、`教堂深蓝`、`金色平安夜`）；以及 (5) **可分享音乐 `#gift=` 献礼链接、2 倍率浮雕音乐会节目单 PNG 与 20 秒音画同步演奏 `.webm` 导出**！

- 目标受众：音乐爱好者、家庭用户、节日合唱团粉丝、交互音频玩家，以及希望送出一份可亲手演奏的圣诞音乐礼物的赠礼者。
- 目标：让点击单支闪耀的 3D 黄铜手铃的手感与音色极其丰润动人，同时让观看 15 支手铃齐舞演奏颂歌的体验如梦似幻，促使用户立刻上手演奏并分享。
- 语气与氛围：温暖烛光音乐会共鸣：镜面般璀璨的铸造黄铜、厚实绯红天鹅绒、闪烁的青铜泛音与典雅精致的演奏会礼仪感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/playfair-display (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录架构 24 个以上模块化 TypeScript 文件：src/choir/（bellScale.ts 包含 C4–C6 共 15 个定音音高、真实手铃半径、高度、键盘绑定与 5 首节日颂歌乐谱；bellGeometry.ts 精细车削黄铜手铃轮廓、皮质环柄与铃舌；recitalHallStage.ts 软垫绯红天鹅绒合唱长桌、冬青松枝桌旗、摇曳蜂蜡长烛与温暖大厅光斑；acousticRings.ts 敲击手铃时扩散的 3D 金色声波冲击环与微光粒子；choirEngine.ts Three.js 主控引擎，限制 pixelRatio <= 1.5，支持 OrbitControls、射线拾取敲击、提铃—挥击—止音弹簧运动学与 3 个大厅机位）、src/audio/（handbellSynth.ts 模态青铜泛音 Web Audio 合成器，支持桌面立体声声像、大厅混响、止音包络及 MediaStreamDestination）、src/store/（choirStore.ts 支持自定义钢琴卷帘乐段与 #gift= URL 编解码）、src/exporters/（exportRecital.ts 导出 20 秒音画同步演奏 WebM 与 2 倍率浮雕节目单 PNG）以及 src/components/（RecitalHeader.tsx、BellStageViewport.tsx、CarolAndPianoRollDock.tsx、ProgramGiftModal.tsx、ExportModal.tsx）。
  - 首屏直接以高角度指挥席主视角呈现闪耀的 15 铃烛光绯红长桌，伴随柔和烛火摇曳、轻盈音名提示，以及醒目的金色「演奏颂歌」与「点击手铃或按 A–L 键演奏」引导提示。
  - 当 WebGL2 不可用时提供丰富且可交互演奏的 Canvas2D 15 铃降级方案，确保零控制台报错、零公历年份、零 <a href='./'> 链接。

## 变量
- [CHOIR_NAME] — 手铃合唱团名称（默认值："冬日铃韵合唱团"）。虚构节日手铃合奏团名称
- [RECIPIENT_NAME] — 音乐会受赠人姓名（默认值："林清浅"）。印于浮雕音乐会节目单上
- [SENDER_NAME] — 赠礼人署名（默认值："苏禾与周屿"）。落款于音乐礼物献辞处
- [PROGRAM_NOTE] — 音乐会节目单寄语（默认值："愿清澈悠扬的铜铃和声，为你的冬日注满安宁与欢喜。"）。展示于浮雕节目单卡片上的祝福语
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-christmas-handbell-choir-studio（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-christmas-handbell-choir-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
