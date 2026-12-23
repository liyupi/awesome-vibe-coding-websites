> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 交响音乐厅声学体验馆

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 '[HALL_NAME]' 构建一座璀璨而极具乐感的 **Three.js 3D 葡萄园式交响音乐厅与多声部声学工作室**，呈现由 '[CONDUCTOR_NAME]' 执棒、'[ORCHESTRA_NAME]' 演绎的 '[PROGRAM_WORK]'。配色礼赞金色音乐厅原木与丝绒的恢弘温润质感（`#120D0A` 醇厚胡桃木暗影、`#211711` 温润桃花心木 HUD、`#D9A15B` 蜜色桦木声学反声板与管风琴音管、`#8F1D2C` 华贵绯红丝绒阶梯座席、`#FFE7B8` 温暖谱架白炽微光、`#5EEAD4` 克制可切换的 3D 声波轮廓青光）。采用 24 个以上模块化 TypeScript 文件架构：(1) **宏伟葡萄园式交响音乐厅 3D 建筑**——环绕阶梯弧形包厢与绯红丝绒座椅、空中悬浮的雕塑感蜜色桦木声学云状反声板、横贯后墙的巍峨鎏金管风琴音管阵列、枫木管弦乐舞台与指挥台、散发暖光的乐谱架台灯，以及风格化发光几何编排的**弦乐组**、**木管组**、**铜管组**与**定音鼓/竖琴组**；(2) **实时多声部 Web Audio 交响合成器**——内置 3 段可选原创古典乐章（`d 小调柔板`、`活泼快板`、`田园夜曲`），配备真实和声声部（温暖失谐锯齿波/滤波弦乐、空灵单簧管/长笛木管、饱满铜管渐强、共鸣定音定音鼓）与实时**座席声学滤波器**，在 `指挥台视角` → `前排池座` → `皇家包厢` 间切换时动态调整直达声/混响干湿比与 EQ 曲线；(3) **交互式四声部分轨混音台与 3D 声波可视化**——在 3D 舞台或底部混音台点击任意乐器声部即可独奏/静音，对应舞台灯光随之亮起，同时半透明 3D 声波光环向桦木声学顶棚层层扩散；(4) **5 组音乐厅座席机位 + 速度调节（`70–140 BPM`）+ 声学射线开关**；(5) **15 秒音乐厅演出影片 `.webm` 与 2x 节目单海报 PNG 导出**！

- 目标受众：古典乐迷、音频工程师、建筑声学设计师与创意开发者。
- 核心目标：首屏即刻绽放金色葡萄园式音乐厅原木穹顶、管风琴阵列、温暖舞台灯光与跃动的管弦乐脉冲氛围。
- 视觉与语气：宏大欧陆爱乐厅温润格调：雕塑感蜜色原木、深邃丝绒绯红、温暖谱架灯晕与丰润共鸣和声。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，并将 `three` 拆分为独立的 vendor chunk。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/cormorant-garamond`（600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 组织 24 个以上模块化文件，分布在 `src/hall/`（`vineyardHall.ts` 弧形原木包厢、绯红丝绒阶梯座席与暖光照明、`acousticCanopy.ts` 悬浮雕塑感桦木反声板与后墙金色管风琴立面、`orchestraStage.ts` 枫木舞台、指挥台、发光乐谱架与 4 组可交互乐器声部、`soundwaves3D.ts` 半透明声波光环与反射射线、`hallEngine.ts` Three.js 引擎控制器，限制 `pixelRatio <= 1.5`，集成 OrbitControls 与 5 组座席机位）、`src/audio/`（`symphonyAudio.ts` 3 乐章 4 声部古典合成器 + 按座席距离缩放的合成厅堂脉冲混响 + MediaStreamDestination）、`src/exporters/`（`exportConcert.ts` 15 秒 WebM 与 2x 节目单海报 PNG 导出）以及 `src/components/`（`HallHeader.tsx`、`HallViewport.tsx`、`OrchestraMixerDock.tsx`、`ProgramModal.tsx`）。
  - 打开后立即进入 `大厅全景主视角`，俯瞰华灯璀璨的金色管风琴、雕塑感桦木声学云板、绯红丝绒阶梯座席与流光呼吸般的管弦乐舞台。
  - 当 WebGL2 不可用时提供插画级 Canvas2D 降级视图；零控制台报错、零公历年份、不使用 `<a href='./'>` 链接。

## 变量
- [HALL_NAME] — 音乐厅名称（默认值："奥蕾莉亚音乐厅"）。虚构的交响音乐厅
- [ORCHESTRA_NAME] — 乐团名称（默认值："奥蕾莉亚爱乐乐团"）。虚构的驻厅交响乐团
- [PROGRAM_WORK] — 演出曲目名称（默认值："d 小调夜曲与柔板"）。音乐会曲目标题
- [CONDUCTOR_NAME] — 指挥家署名（默认值："指挥：克拉拉·莫罗"）。虚构的指挥家姓名
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-symphony-concert-hall-acoustics（默认值：yes；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步改写所有标题、段落、标签与画面文案，保持相近篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-symphony-concert-hall-acoustics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
