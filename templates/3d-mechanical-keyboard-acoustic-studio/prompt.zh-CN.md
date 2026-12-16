> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 机械键盘声学工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个极具触感、旗舰级的 3D 机械键盘声学工作室，预载 '[BUILD_TITLE]'（'[ACOUSTIC_TAG]'，'[LAYOUT_MODES]'）。将定制键盘置于编辑风格的阳光/情绪化极简胡桃木与毛毡工业设计桌面上（`#111318` 精密工作室铬色框架，环绕一个光线丰富的 Three.js 桌面微距舞台，配有柔和定向主光、微妙的卷曲编织航空线缆，以及缝线声学桌垫）：(1) **4 种真实程序化 3D 键盘形态（`60%`、`65% w/ Knurled Brass Knob`、`75% Exploded F-Row`、`TKL 80%`）** — 雕塑感 CNC 倒角上下机壳（`Anodized Obsidian`、`Bead-Blasted Silver`、`British Racing Green`、`Frosted Translucent Polycarbonate`、`Oiled Walnut Wood`），可见的后部喷砂黄铜配重，独立建模的雕塑感键帽，带有微妙的凹面指窝和清晰的程序化 `CanvasTexture` 字符，6 套精选键帽配色套装（`Swiss Botanical`、`Oblivion Slate`、`Retro Beige 1984`、`Vermilion Carbon`、`Cyber Midnight`、`Sand & Espresso`），外加可点击的单个键帽点缀定制与发光的 Artisan Resin Esc 键；(2) **8 层平滑爆炸装配与交互式 Gasket-Mount 柔性** — 拖动 `Explode 0% → 100%` 以分离键帽、轴体（带半透明外壳与彩色轴心）、安装板（`Sandblasted Brass / Brushed Aluminum / Matte FR4 / Polycarbonate`）、Poron 板垫棉、带金焊盘与布线铜走线的热插拔 PCB、硅胶 Gasket 条、外壳声学泡棉，以及带后部黄铜配重的底部 CNC 机壳 — 外加一个可切换的浮动 **3D 宏轴体剖面插图**，以慢动作可视化轴心下压、螺旋弹簧压缩与弹片触发；(3) **实时多层物理 Web Audio 声学合成器** — 真正建模下行触底与上行触顶瞬态，使用分层滤波脉冲爆发、共振腔带通滤波器（由外壳材质、安装板材质、泡棉层、键帽 PBT 与 ABS 壁厚以及手工润滑阻尼动态调谐！）、空格/回车/Shift 上的卫星轴晃动/闷响，以及微妙的桌垫低通吸收！包含实时 **FFT 频谱图与峰值频率读数（Hz）**，证明将黄铜板 → 聚碳酸酯 + 泡棉如何将峰值共振从清脆的 `2.4 kHz Clack` 下移至深沉的 `580 Hz Thock`；(4) **实时物理键盘触发 + 交互式 WPM 打字测试与自动打字声音测试展示** — 按下访客物理键盘上的任意键（或点击任意 3D 键帽，或运行 `Play 16s Auto-Type Sound Test`）会物理动画化精确的 3D 键帽下压 4.0mm，轻微压缩 Gasket 组件，在整个键盘上发送发光的逐键 RGB 底光涟漪（5 种 RGB 着色器模式：`Warm Studio Amber`、`Reactive Ripple`、`Spectrum Wave`、`Underglow Halo`、`Off`），追踪实时 WPM 与准确率，并合成清脆的声学效果；(5) **详细构建规格与成本 BOM 抽屉** — 重量（g）、打字角度（`6.5°`）、前高（`17.8mm`）、总轴体数量、声学轮廓雷达（`Thock / Clack / Marbly / Flex / Quiet`），以及逐项定制构建报价；以及 (6) **真正的离线导出** — 16 秒自动打字声音测试 `.webm` 视频（3D 相机环绕 + 实时动画击键 + 合成的 Web Audio 轴体声学！）、2x 工作室产品渲染 `.png`，以及 JSON 构建规格导出。

- 受众：机械键盘爱好者、工业硬件设计师、主播、科技评测者和开发者社区。
- 目标：打造有史以来最具触感、最令人瞠目结舌的浏览器 3D 机械键盘 CAD 与物理声音测试模拟器——每一次击键都看起来、弯曲起来、听起来无可置疑地真实。
- 基调：执着的工业设计硬件工作室：喷砂铝、拉丝黄铜滚花、清脆的声学仪器。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/keyboard/（layouts.ts 精确的物理 U 单位行坐标与 60%、65%、75% 和 TKL 的键帽字符图例，colorways.ts 6 套精选键帽配色与材质预设，switches.ts 5 种物理轴体的机械与声学曲线，bomCalc.ts 重量/高度/声学雷达/成本计算器，store.ts 50 步撤销/重做状态）、src/scene/（keycapAtlas.ts 清晰的高 DPI 程序化 CanvasTexture 字符图例 + PBT 纹理凹凸贴图，pcbTexture.ts 逼真的金焊盘与铜走线 PCB 纹理，chassisBuilder.ts CNC 倒角外壳、滚花黄铜旋钮、后置黄铜配重与螺旋航插线，keyMatrix.ts 实例化/独立可动画的 3D 雕塑键帽，支持射线点击与真实物理键程，explodedLayers.ts 平滑的 8 层装配分离，switchCutaway.ts 动画宏 3D 轴体轴心/弹簧/弹片剖面可视化器，rgbEngine.ts 5 种响应式逐键 RGB 着色器，keyboardEngine.ts Three.js 影棚灯光、OrbitControls、16s 声音测试相机样条与 preserveDrawingBuffer）、src/audio/（acousticSynth.ts 多瞬态按下/回弹/卫星轴/腔体滤波 Web Audio 合成器 + 实时 AnalyserNode FFT 频谱图 + MediaStreamDestination）、src/typing/（typingEngine.ts 实时物理键盘监听、自动打字展示脚本与 WPM/准确率追踪）、src/exporters/（webmSoundTest.ts + jsonSpec.ts）和 src/components/（TopBar.tsx、KeyboardViewport.tsx、AcousticSpectrogram.tsx、TypingBar.tsx、ConfigInspector.tsx、ExportModal.tsx）中架构 28–36+ 个清晰分离的 TypeScript 模块。
  - 打开时以戏剧性的 3/4 工业设计微距影棚角度预先构图，展示 CNC 黑曜石与黄铜 65% 键盘，带滚花黄铜旋钮、清晰字符图例、螺旋航插线、缝线毛毡垫、微妙的暖色底光，以及实时声学频率读数，可立即开始打字！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试全部 4 种配列、全部 6 种键帽配色、0–100% 爆炸视图、轴体剖面模态框/内嵌视图、定位板/外壳/泡棉声学开关、点击按键并运行 Auto-Type Sound Test，以及 Export 模态框，且控制台或 WebGL 零错误。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认：“KlangBoard”）。虚构的键盘 CAD 品牌
- [BUILD_TITLE] — 默认键盘配置（默认：“Vektor 65 · CNC Obsidian & Brass”）。初始加载的键盘配置
- [ACOUSTIC_TAG] — 声学合成徽章（默认：“Physical Switch · Plate · Foam Synth”）。声音引擎描述
- [LAYOUT_MODES] — 外形规格徽章（默认：“60% · 65% · 75% · TKL CAD”）。支持的键盘尺寸
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-mechanical-keyboard-acoustic-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-mechanical-keyboard-acoustic-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
