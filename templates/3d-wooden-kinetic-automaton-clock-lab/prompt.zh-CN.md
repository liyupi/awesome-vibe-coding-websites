> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 木质机械自动机时钟实验室

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余设计、布局、动效与工程结构保持不变。

## 简介
为 [BRAND] 构建一座卓越的 Three.js 3D 手工胡桃木与拉丝黄铜机械轮系自动机时钟物理实验室，完整呈现 [CALIBRE_NAME]。整站呈现全视口程序化 3D 镂空木质机械钟，涵盖数学精确啮合的渐开线直齿轮、直进式锚型擒纵轮、配重黄铜摆锤、带动力储存指示的发条盒、同轴分针/时针以及普鲁士蓝珐琅行星月相盘——全部由严格同步的角速度传动比驱动。访客可自由切换「整机装配」「爆炸拆解」与「X 光透视轮系」视图以及「擒纵微距」「月相特写」机位，实时调节摆长、齿轮比预设与仿真倍速，聆听可选的纯代码 Web Audio 温润木质擒纵滴答声，探索实时 2D 渐开线齿形与谐振示波器工作台，并在浏览器本地离线导出高清 PNG 蓝图卡、可打印 PDF 工程规格表与 JSON 校准参数。

- 目标受众：机械工程师、钟表爱好者、工业设计师、动态装置艺术家、STEM 教育者以及热衷精密木质轮系运动学的手作创客。
- 核心目标：在浏览器中打造触感鲜明的暖纸质制表工坊，无需任何后端或外部 3D 资源依赖，即让真实渐开线齿轮几何、直进式擒纵步进物理、木质声学反馈与工程规格导出无缝协作。
- 语气风格：手工制表匠心与严谨机械工程并蓄——温暖的绘图羊皮纸清晰度、精确的齿数/模数/分度圆直径与克制声景，杜绝浮夸噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、build.sourcemap: false 与 build.minify: 'esbuild'，确保静态产物可从任意子路径打开且不含 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)，并在 tailwind.config.js 中映射为 font-display、font-sans 与 font-mono。
  - 将全部品牌变量、机芯叙事、轮系传动比预设、木材/黄铜工艺目录、擒纵结构说明及工坊元数据集中存放于单一的 src/content.ts 文件中。
  - 在 src/scene/involuteGear.ts 中实现真正的渐开线齿轮数学模型：计算分度圆半径 r_p = (m * Z) / 2、基圆半径 r_b = r_p * cos(20deg)、齿顶圆半径 r_a = r_p + m、齿根圆半径 r_d = r_p - 1.25 * m、渐开线齿廓曲线、带镂空轮辐的倒角 ExtrudeGeometry，以及精确啮合中心距 C = m * (Z1 + Z2) / 2 与相位偏移 pi / Z2，确保相邻齿轮严丝合缝咬合而无空隙或穿模。
  - 在 src/scene/clockKinematics.ts 中实现同步钟表物理引擎：摆锤周期 T = 2 * pi * sqrt(L / g)、简谐摆角 theta(t)、每次过零点触发直进式擒纵半齿步进脉冲并按精确传动比上下游级联驱动、发条动力储存衰减以及 59 齿行星月相盘运转。
  - 在 src/scene/ClockScene.ts 中使用 THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true })、THREE.SRGBColorSpace、THREE.ACESFilmicToneMapping（exposure 1.15）与 THREE.PCFSoftShadowMap 渲染 3D 场景。严禁使用带 HalfFloatType 纹理的 PMREMGenerator、外部 HDRI/EXR 文件、EffectComposer 泛光后处理通道或在无头/软件 Chromium 下易黑屏崩溃的 MeshPhysicalMaterial 透射着色器；通过 MeshStandardMaterial、确定性 512x512 CanvasTexture 漫反射/凹凸/粗糙度贴图（src/scene/woodBrassTextures.ts）及精密调校的工坊多灯位（暖色调顶置 DirectionalLight 主光 + 冷色调绘图补光 + 黄铜轮廓 PointLights + HemisphereLight）呈现博物馆级胡桃木纹与放射拉丝黄铜质感。
  - 在 src/audio/clockAudio.ts 中纯代码利用 Web Audio API 合成温润自然的胡桃木与黄铜擒纵滴答脉冲及棘轮上链咔嗒声（零外部音频文件）；默认严格静音，仅在访客主动点击顶栏擒纵音效开关后启用，并将交替的「滴 / 答」音色精确锁相至摆锤过零时刻。
  - 在 src/index.css 中编写专用 @media print 样式表，打印时隐藏界面控件，在 A4 / US Letter 纸张上输出清晰的归档制图级工程规格表。

## 变量
- [BRAND] — 制表工坊品牌名（默认：「木律时坊」）。显示于顶栏、镌刻黄铜铭牌与导出工程图纸中的虚构手工木质机械钟工坊品牌。
- [CALIBRE_NAME] — 自动机时钟机芯代号（默认：「CW-07 子午线机芯」）。贯穿 3D 实验室、运动学蓝图与校准导出的虚构机械机芯型号。
- [WORKSHOP_CITY] — 主力木作制表工坊（默认：「纳沙泰尔木作工坊」）。在工程图签与页脚中展示的虚构手工钟表工作室。
- [POWER_RESERVE] — 发条动力储存规格（默认：「8 日双发条盒」）。展示于首屏遥测与工程档案中的基准双发条动力指标。
- [EDITION_NUMBER] — 工坊限量编号铭牌（默认：「No. 014 / 050」）。镌刻于时钟规格卡与打印图纸上的小批量工坊编号。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-wooden-kinetic-automaton-clock-lab 的小号 "Template by VibeFather" 署名链接（默认保留；删除此行即可移除）。

以下「页面与区块」中的文案均按默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、段落、标签与图示内容；布局、配色、字体与动效保持不变。
请将全部文案、素材路径与链接统一收拢在一个内容文件中（例如 `src/content.ts`），按区块键名组织，便于日后不改组件直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-wooden-kinetic-automaton-clock-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
