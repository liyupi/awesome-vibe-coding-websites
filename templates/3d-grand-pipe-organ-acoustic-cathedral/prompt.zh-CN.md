> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 大管风琴声学大教堂

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [STUDIO_NAME] 构建一座宏伟庄严、共鸣深沉的 3D 大管风琴声学大教堂，以「[ORGAN_TITLE]」（「[ACOUSTIC_TAG]」、「[RECITAL_SPEC]」）为核心主角。营造极具氛围感的石灰岩与橡木音乐厅大教堂阁楼（`#0E0C0B` 肃穆圣殿深色边框、抛光古金黄铜 `#D6A954`、彩绘玻璃蓝宝石 `#3B82F6` 与红宝石 `#E11D48` 光束穿透浮尘缓缓流泻）：(1) **纪念碑式雕塑 3D 管风琴与拱顶建筑** — 阶梯式哥特现代主义橡木琴箱中矗立着 **48 根梯度排列的抛光锡合金与黄铜发声音管**，配有倒角管口（`labium`），每当对应音高发声时便微微发光并升腾细腻的金色声学微光粒子！音管塔下方设有可联动操作的双层乌木象牙手键盘控制台 + 弧形橡木脚踏键盘，在现场弹奏或自动演奏时，每枚独立的 3D 琴键都会产生真实物理下压；(2) **纯正多音栓加法管风琴合成器 + 大教堂卷积混响（Web Audio）** — 拨动 **8 枚实体拉栓音栓**（`主音管 Principal 8'`、`低音木管 Bourdon 16'`、`八度音管 Octave 4'`、`长笛音管 Flute 4'`、`小号簧管 Trumpet 8' Reed`、`天籁颤音管 Voix Celeste Detuned`、`混合四列辉光 Mixture IV Shimmer`、`极低音踏板 Sub-Bass 32' Pedal`），微调 **增音箱百叶表情踏板（`0%–100%` 低通明亮度）**、**颤音器 Vibrato** 及通过程序化立体声脉冲响应 `ConvolverNode` 合成的 **大教堂厅堂混响衰减（`1.2s 室内乐厅 → 6.5s 宏伟中殿`）** —— 并附带实时谐波泛音 FFT 频谱可视化！；(3) **可弹奏实时琴台 + 4 首原创巴洛克与浪漫派音乐会前奏曲** — 支持通过电脑键盘（`A–L`、`W–P`）或点击 3D/2D 手键盘复音演奏，或点击播放 4 首原创多声部演奏曲（`D 小调托卡塔练习曲`、`C 大调庄严圣咏`、`晚祷柔板`、`圣殿号角`），欣赏手键盘、脚踏板与高耸铜管在恢弘和声中同步点亮；(4) **3 种氛围光影模式**（`金色彩窗午后`、`烛光晚祷暮色`、`晨曦石灰岩清辉`）与 4 组机位（`中殿全景主视角`、`琴台键盘特写`、`黄铜音管塔微距`、`20s 音乐会电影环绕`）；以及 (5) **真实离线导出** — 20s 大教堂管风琴演奏 `.webm` 视频（镜头巡游 + 音管/琴键联动 + 完整大教堂 Web Audio 音轨！）与 2x 建筑级静帧 `.png` 导出。

- 目标受众：音乐人、古典与管风琴爱好者、声音设计师、建筑可视化艺术家与交互网页发烧友。
- 核心目标：打造一座首帧即宛若日光洒落欧洲音乐厅、弹奏时音色恢弘震撼的视听一体化 3D 大教堂管风琴。
- 整体调性：庄严肃穆的建筑宏伟感：高耸拱顶石柱、熠熠生辉的抛光黄铜音管、温润共鸣的雕花橡木。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 28–36 个以上模块化 TypeScript 文件，分布在 src/organ/（ranks.ts 含 8 套真实音栓谐波轮廓与配栓预设、scores.ts 含 4 首原创多声部巴洛克/浪漫派音乐会前奏曲及手键盘+脚踏板音符事件、organState.ts 实时激活音符/拉栓/表情踏板与混响状态）、src/scene/（cathedralHall.ts 石灰岩拱券、玫瑰窗彩绘玻璃辉光与带浮尘的体积斜射光束、pipeFacade.ts 48 根梯度抛光锡与黄铜音管含倒角管口与响应发光声学粒子发射器、consoleDeck.ts 雕花橡木琴台与双层可下压 3D 手键盘及脚踏板、organEngine.ts Three.js 60fps 光照、射线点击弹奏、20s 音乐会相机样条与 preserveDrawingBuffer）、src/audio/（cathedralSynth.ts 复音多音栓加法 Web Audio 管风琴合成器 + 程序化立体声 ConvolverNode 教堂混响 + AnalyserNode FFT + MediaStreamDestination）、src/exporters/（webmRecital.ts）及 src/components/（TopBar.tsx、CathedralViewport.tsx、StopRegistrationDrawer.tsx、ManualKeyboardBar.tsx、ExportModal.tsx）。
  - 首屏默认定格在令人难忘的日光中殿主视角，金色与彩窗光束斜切掠过 48 根闪耀的黄铜与锡制音管以及雕花橡木琴台，数根低音与高音立面音管正处于和弦共鸣的柔和微光之中！
  - 在 1440x900、1920x1080 与 390x844 移动端运行全面 Playwright 验证，测试全部 8 枚拉栓音栓、配栓预设、点击琴键、播放全部 4 首音乐会前奏曲、切换 3 种光影模式与 4 组机位以及导出弹窗，确保零控制台或 WebGL 报错。

## 变量
- [STUDIO_NAME] — 管风琴工坊品牌名（默认：「洪音圣殿」）。虚构声学乐器品牌
- [ORGAN_TITLE] — 默认管风琴型号（默认：「第九号作品 · 四层手键盘大管风琴」）。乐器标题
- [ACOUSTIC_TAG] — 声学规格徽标（默认：「8 组音栓 · 4.8s 教堂混响」）。声音引擎徽标
- [RECITAL_SPEC] — 演奏能力标签（默认：「可弹奏琴键 + 4 首音乐会前奏曲」）。交互能力徽标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-grand-pipe-organ-acoustic-cathedral 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-grand-pipe-organ-acoustic-cathedral?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
