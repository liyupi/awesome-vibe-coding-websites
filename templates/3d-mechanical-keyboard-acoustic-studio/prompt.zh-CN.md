> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 机械键盘声学工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
为 [STUDIO_NAME] 打造一款极具触感、旗舰级的 3D 机械键盘声学工作室，预载“[BUILD_TITLE]”（“[ACOUSTIC_TAG]”、“[LAYOUT_MODES]”）。将客制化键盘陈列于富有杂志质感的极简胡桃木与毛毡工业设计桌面之上（`#111318` 精密工作室界面包裹光线丰润的 Three.js 桌面微距舞台，搭配柔和定向主光、精致编织螺旋航空插头线与锁边声学桌垫）：（1）**4 种真实程序化 3D 键盘配列（`60%`、`65% 带滚花黄铜旋钮`、`75% 独立 F 区`、`TKL 80%`）** — CNC 倒角雕塑上下壳体（`阳极氧化曜石黑`、`喷砂银`、`英伦赛车绿`、`磨砂半透聚碳酸酯`、`润油胡桃木`）、清晰可见的背部喷砂黄铜配重、逐颗建模的带微凹指腹弧面雕塑键帽与锐利程序化 `CanvasTexture` 字符、6 套精选键帽配色方案（`瑞士植物`、`遗忘板岩`、`复古米白 1984`、`朱砂碳纤`、`赛博午夜`、`浅沙浓缩`），外加支持单颗点击点缀换色与发光手工树脂 Esc 个性键帽；（2）**8 层丝滑爆炸装配视图与交互式 Gasket 软弹形变** — 拖动 `爆炸视图 0% → 100%` 逐层分离键帽、轴体（含半透轴盖与彩色轴心）、定位板（`喷砂黄铜 / 拉丝铝 / 哑光 FR4 / 聚碳酸酯 PC`）、Poron 夹心棉、带镀金焊盘与铜箔走线的热插拔 PCB、硅胶 Gasket 垫片条、底壳声学棉与带背部黄铜配重的 CNC 底壳——另附可开关悬浮 **3D 轴体微距剖视窗**，以慢动作直观展示轴心下压、螺旋弹簧压缩与弹片导通触发过程；（3）**实时多层物理 Web Audio 声学合成器** — 借助多层滤波脉冲瞬态与谐振腔带通滤波器，真实同时建模触底（downstroke bottom-out）与回弹撞击上盖（upstroke top-out）瞬态声学（随壳体材质、定位板材质、消音棉层数、PBT 与 ABS 键帽壁厚及手工润滑阻尼动态调谐！），并在空格/回车/Shift 键上呈现大键卫星轴钢丝杂音或厚重闷响，同时模拟桌垫低通吸音效果！内嵌实时 **FFT 频谱图与峰值频率读数（Hz）**，直观印证将黄铜定位板更换为 PC + 消音棉后，共振主峰如何从清脆的 `2.4 kHz 脆响（Clack）` 下潜至浑厚的 `580 Hz 闷响（Thock）`；（4）**实体键盘实时联动触发 + 交互式 WPM 打字测速与自动打字试音秀** — 按下访客实体键盘上的任意按键（或点击任意 3D 键帽、或运行 `播放 16 秒自动打字试音`），均可驱动对应的 3D 键帽真实下压 4.0mm、令 Gasket 结构微微下沉形变、沿键盘泛起逐键 RGB 底光涟漪（5 种 RGB 着色器模式：`暖调工作室琥珀`、`按键涟漪`、`光谱波浪`、`底光光环`、`关闭`），实时统计 WPM 与准确率并合成清脆逼真的敲击声学；（5）**详尽装配规格与 BOM 成本清单抽屉** — 展示整机重量（g）、输入坡度（`6.5°`）、前高（`17.8mm`）、轴体总数、声学特性雷达图（`闷响 Thock / 脆响 Clack / 麻将音 Marbly / 软弹 Flex / 静音 Quiet`）以及分项客制化报价；以及（6）**纯离线真实导出** — 16 秒自动打字试音 `.webm` 视频（3D 相机环绕 + 实时按键动画 + Web Audio 物理合成轴体声学！）、2x 工作室产品渲染图 `.png` 与 JSON 装配清单导出。

- 受众：机械键盘客制化玩家、工业硬件设计师、主播、科技评测人以及开发者社区。
- 目标：打造史上最具触感、最令人惊叹的浏览器端 3D 机械键盘 CAD 与物理声学试音模拟器——让每一次按键的观感、形变与声响都真实得无可挑剔。
- 调性：极致偏执的工业设计硬件工作室美学：喷砂铝合金、拉丝滚花黄铜与精密声学仪器质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在以下目录中架构 28–36+ 个清晰拆分的 TypeScript 模块：src/keyboard/（layouts.ts 60%、65%、75% 与 TKL 精确物理 U 单位行坐标与字符；colorways.ts 6 套精选键帽配色与材质预设；switches.ts 5 种物理轴体机械与声学曲线；bomCalc.ts 重量/前高/声学雷达/成本计算器；store.ts 50 步撤销/重做状态管理）、src/scene/（keycapAtlas.ts 锐利高 DPI 程序化 CanvasTexture 字符 + PBT 细磨砂凹凸贴图；pcbTexture.ts 逼真镀金焊盘与铜箔走线 PCB 贴图；chassisBuilder.ts CNC 倒角壳体、滚花黄铜旋钮、背部黄铜配重与螺旋航空线；keyMatrix.ts 支持射线点击与真实物理键程的实例化/独立可动 3D 雕塑键帽；explodedLayers.ts 丝滑 8 层结构分离动画；switchCutaway.ts 动态微距 3D 轴心/弹簧/弹片剖视可视化器；rgbEngine.ts 5 种交互式逐键 RGB 着色器；keyboardEngine.ts Three.js 影棚灯光、OrbitControls、16 秒试音相机样条与 preserveDrawingBuffer）、src/audio/（acousticSynth.ts 多瞬态触底/回弹/卫星轴/腔体滤波 Web Audio 合成器 + 实时 AnalyserNode FFT 频谱仪 + MediaStreamDestination）、src/typing/（typingEngine.ts 实体键盘监听、自动打字演示脚本与 WPM/准确率追踪器）、src/exporters/（webmSoundTest.ts + jsonSpec.ts）以及 src/components/（TopBar.tsx、KeyboardViewport.tsx、AcousticSpectrogram.tsx、TypingBar.tsx、ConfigInspector.tsx、ExportModal.tsx）。
  - 首次打开即预构于富有戏剧张力的 3/4 工业设计微距影棚视角，展现 CNC 曜石黑配黄铜的 65% 键盘、滚花黄铜旋钮、锐利键帽字符、螺旋航空线、锁边毛毡垫、柔和暖色底光及实时声学频率读数，开箱即可直接打字！
  - 使用 Playwright 在 1440x900、1920x1080 与 390x844 移动端进行全面验证，逐一测试全部 4 种配列、6 套键帽配色、0–100% 爆炸视图、轴体剖视弹窗/画中画、定位板/壳体/消音棉声学切换、按键点击与自动打字试音以及导出弹窗，确保零控制台或 WebGL 报错。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认值：「声格造物」）。虚构的键盘 CAD 品牌名
- [BUILD_TITLE] — 默认键盘方案（默认值：「Vektor 65 · CNC 曜石黑与黄铜」）。初始加载的键盘装配方案
- [ACOUSTIC_TAG] — 声学合成徽章（默认值：「物理轴体 · 定位板 · 消音棉合成」）。音频引擎能力标签
- [LAYOUT_MODES] — 配列规格徽章（默认值：「60% · 65% · 75% · TKL CAD」）。支持的键盘尺寸配列
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-mechanical-keyboard-acoustic-studio 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-mechanical-keyboard-acoustic-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
