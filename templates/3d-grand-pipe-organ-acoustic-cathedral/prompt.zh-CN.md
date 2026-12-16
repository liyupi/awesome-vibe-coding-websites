> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Grand Pipe Organ Acoustic Cathedral

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一座宏伟、极具共鸣感的 3D 大管风琴声学大教堂，核心围绕 '[ORGAN_TITLE]'（'[ACOUSTIC_TAG]'、'[RECITAL_SPEC]'）。搭建一座充满氛围感的石灰岩与橡木音乐会大教堂楼座（`#0E0C0B` 肃穆圣所深色镀铬，抛光金铜色 `#D6A954`，彩色玻璃蓝宝石色 `#3B82F6` 与红宝石色 `#E11D48` 光束在阳光照亮的尘埃微粒中缓缓飘移）：(1) **宏伟雕塑感 3D 管风琴与拱顶建筑** —— 分层哥特现代主义橡木管风琴琴箱，容纳 **48 根递变式抛光锡与抛光黄铜发声管**，管口（`labium`）带斜切边缘，每当其音高响起时便微微发光，并散发出细腻上升的金色声学微光粒子！管塔下方设有一台铰接式 2 层手键盘乌木与象牙键盘控制台 + 弧形橡木脚踏板，其单个 3D 琴键在实时演奏或自动演奏会期间会物理下陷；(2) **真实多音栓加法管风琴合成器 + 大教堂卷积混响（Web Audio）** —— 切换 **8 个实体拉钮式管风琴音栓**（`Principal 8'`、`Bourdon 16'`、`Octave 4'`、`Flute 4'`、`Trumpet 8' Reed`、`Voix Celeste Detuned`、`Mixture IV Shimmer`、`Sub-Bass 32' Pedal`），调节 **强弱音匣表情开合（`0%–100%` 低通明亮度）**、**颤音振音**，以及 **大教堂厅堂混响衰减（`1.2s Chamber → 6.5s Grand Nave`）**，通过程序化立体声脉冲响应 `ConvolverNode` 合成 —— 外加一个实时谐波泛音 FFT 频谱可视化器！；(3) **可演奏实时控制台 + 4 首原创巴洛克与浪漫主义音乐会前奏曲** —— 通过电脑键盘（`A–L`、`W–P`）复调演奏，或点击 3D/2D 手键盘琴键，或在 4 首原创多声部演奏会（`D-Minor Toccata Study`、`Grand Chorale in C`、`Vesper Adagio`、`Cathedral Fanfare`）上按播放，观看手键盘琴键、脚踏板和高耸的黄铜音管在庄严和谐中一同亮起；(4) **3 种氛围灯光情绪**（`Golden Stained-Glass Afternoon`、`Candlelit Vesper Evening`、`Morning Limestone Clarity`）与 4 个机位（`Grand Nave Hero`、`Console Keyboards Close-Up`、`Brass Pipe Towers Macro`、`20s Concert Cinema Orbit`）；以及 (5) **真实离线导出** —— 20s 大教堂管风琴演奏会 `.webm` 视频（镜头扫掠 + 动画音管/琴键 + 完整大教堂 Web Audio！）和 2x 建筑静帧 `.png` 导出。

- 受众：音乐家、古典/管风琴爱好者、声音设计师、建筑可视化艺术家，以及互动网页爱好者。
- 目标：交付一座令人惊叹的视听 3D 大教堂管风琴，在第 0 帧看起来就像阳光照耀的欧洲音乐厅，演奏时听起来真正庄严宏伟。
- 基调：肃穆的建筑宏伟感：高耸的拱顶石材、闪耀的抛光黄铜音管、温暖共鸣的橡木。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/organ/ 下架构 28–36+ 个模块化 TypeScript 文件（ranks.ts：8 个真实管风琴音栓谐波配置与音栓组合预设，scores.ts：4 首原创多声部巴洛克/浪漫主义音乐会前奏曲，含手键盘+脚踏键盘音符事件，organState.ts：实时活动音符、音栓拉钮、强弱踏板与混响状态），src/scene/（cathedralHall.ts：拱形石灰岩拱门、玫瑰窗彩色玻璃辉光与倾斜体积光束及漂浮尘埃微粒，pipeFacade.ts：48 根渐变抛光锡与黄铜管，带斜切管口与反应式发光声学微光发射器，consoleDeck.ts：雕花橡木控制台、双可按下 3D 手键盘与脚踏键盘，organEngine.ts：Three.js 60fps 光照、射线投射按键演奏、20s 音乐会相机样条与 preserveDrawingBuffer），src/audio/（cathedralSynth.ts：复音多音栓加法 Web Audio 管风琴合成器 + 程序化立体声 ConvolverNode 大教堂大厅混响 + AnalyserNode FFT + MediaStreamDestination），src/exporters/（webmRecital.ts），以及 src/components/（TopBar.tsx、CathedralViewport.tsx、StopRegistrationDrawer.tsx、ManualKeyboardBar.tsx、ExportModal.tsx）。
  - 以令人难忘的阳光充沛的 Grand Nave Hero 视角预合成打开，金色彩色玻璃阳光斜向切过 48 根闪亮黄铜与锡管风琴管和雕花橡木控制台，数根低音与高音立面管在和弦共鸣中柔和发光！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试全部 8 个音栓拉钮、音栓组合预设、点击键盘按键、演奏全部 4 首音乐会前奏曲、切换 3 种光照氛围与 4 种相机视角，以及导出模态框，且控制台或 WebGL 零错误。

## 变量
- [STUDIO_NAME] — 管风琴工作室品牌（默认："VoxMagna"）。虚构的声学乐器品牌
- [ORGAN_TITLE] — 默认管风琴型号（默认："Opus IX · IV-Manual Grand Organ"）。乐器标题
- [ACOUSTIC_TAG] — 声学规格徽章（默认："8 Pipe Ranks · 4.8s Cathedral Reverb"）。声音引擎徽章
- [RECITAL_SPEC] — 演奏能力标签（默认："Playable Keys + 4 Concert Preludes"）。交互能力徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-grand-pipe-organ-acoustic-cathedral（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-grand-pipe-organ-acoustic-cathedral?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
