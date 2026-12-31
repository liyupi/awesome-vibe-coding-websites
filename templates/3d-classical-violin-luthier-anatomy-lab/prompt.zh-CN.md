> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 古典小提琴制琴解剖实验室

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与结构保持不变。

## 简介
为 [BRAND] 打造一座博物馆级交互式 Three.js 3D 克雷莫纳制琴大师小提琴声学解剖、X 光透视剖面与实时拉弦共鸣工作室，核心展示由制琴大师 [MASTER_LUTHIER] 打造的 [MODEL_NAME] 音乐会级小提琴。在沉静典雅的暖纸奢华杂志画布上，访客可细察程序化精雕的 3D 虎纹枫木背板与云杉面板，在「完整演奏态」「X 光透视剖面」与「爆炸分解图层」间平滑切换，直观洞见琴箱内部的低音梁、音柱与角木结构；可直接在浏览器中通过纯 Web Audio 拉弦与拨弦合成实时演奏 G/D/A/E 四根琴弦，同时调节云杉面板厚度与油性漆面配方（克雷莫纳琥珀、威尼斯绯红、古韵蜜棕），同步观察实时克拉尼（Chladni）沙纹节线与敲击音频率响应曲线，并导出可打印的典藏级制琴师工作台证书。

- 目标受众：音乐学院弦乐演奏家、提琴制琴师、声学物理研究者、古典乐器藏家，以及探索手工木作如何塑造提琴共鸣的视觉编辑爱好者。
- 核心目标：将精准的 3D 物理内部解剖、真实可演奏的弦乐声学合成与交互式克拉尼模态科学融为一体，并最终输出可离线存档打印的典藏制琴证书。
- 语气与气质：博物馆专著图谱、温润典藏的意大利手工制琴美学与清澈严谨的声学科学——克制考究的编辑质感，精准物理数据，零套话，零硬编码公历年份与日期。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态部署兼容任意相对路径且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（400、500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）；在 `tailwind.config.js` 中映射 `fontFamily.display`、`fontFamily.sans` 与 `fontFamily.mono`。
  - 将全部工坊品牌信息、乐器文案、油漆配方定义、云杉厚薄度声学模型、克拉尼特征模态参数、顺序解剖图板注释与典藏证书字段集中存放在单一模块 `src/content.ts` 中。
  - 创建独立的纯 Three.js 场景类 `src/scene/ViolinScene.ts`（`WebGLRenderer` 开启 `antialias: true`、`preserveDrawingBuffer: true`、`ACESFilmicToneMapping`、`exposure: 1.04`、`SRGBColorSpace`，DPR 上限锁定为 2），保证工作室快照导出与尺寸适配完全确定。
  - 关键无头 WebGL 稳定性规则：严禁使用 `PMREMGenerator`、`HalfFloatType`/`FloatType` 渲染目标、`EffectComposer` 后处理通道或外部 HDRI/GLTF/纹理文件。完全依靠柔光箱平衡式多方向画廊布光（带 `2048x2048` `PCFSoftShadowMap` 的暖调北窗方向光、暖纸半球光 `HemisphereLight`、柔和琥珀底反补光 `DirectionalLight` 与轻盈背侧轮廓光）以及精准校准的缎面油漆粗糙度（`0.28–0.38`，令弧形琴板温润泛光而绝不出现刺眼白斑），配合高分辨率程序化 `CanvasTexture` 贴图呈现阿尔卑斯直纹云杉、对拼虎纹枫木、双线镶嵌饰缘（purfling）、乌木纹理与琴箱内部做旧羊皮纸制琴铭签。
  - 在 `src/audio/ViolinSynth.ts` 中纯用代码实现真实 Web Audio 拉弦持续音、拨弦（pizzicato）与木板敲击音（tap-tone）模态脉冲合成（零外部音频文件；仅在用户主动点击/按压琴弦或敲板按钮后初始化 `AudioContext`）：融合丰富锯齿/脉冲谐波激励、轻柔松香摩擦滤波噪声、细腻揉弦颤音 LFO，以及 5 段共鸣琴箱共振峰 `BiquadFilter` 滤波器组，其中心频率（A0、B1-、B1+、琴码峰）与阻尼均随用户当前的云杉板厚与漆面配方实时动态响应。
  - 在 `src/components/ChladniCanvas.tsx` 中实现程序化 2D Canvas 克拉尼沙纹驻波求解器，在古典小提琴外轮廓遮罩内渲染真实驻波节线（`cos(n*pi*x)*cos(m*pi*y) +/- cos(m*pi*x)*cos(n*pi*y)`），让细腻的琥珀赭石沙粒随所选模态沿零振幅节线自然聚拢。
  - 在 `src/index.css` 中编写专用 `@media print` 样式表，将典藏制琴师工作台证书排布为适合 A4/US Letter PDF 导出的象牙纸深核桃墨印刷版式，内嵌小提琴快照与完整声学实测数据并隐藏交互控件。

## 变量
- [BRAND] — 制琴工坊名称（默认：「克雷莫纳琴坊」）。虚构的古典提琴手工制琴工坊名
- [MODEL_NAME] — 乐器琴型名称（默认：「冠冕型 · 音乐会独奏款」）。虚构的招牌音乐会小提琴型制
- [MASTER_LUTHIER] — 制琴大师姓名（默认：「洛伦佐·贝利尼」）。工作台证书落款的虚构制琴大师
- [TAGLINE] — 杂志风副标题（默认：「精雕云杉、虎纹枫木与琴箱声学建筑学」）。凝练的博物馆专著式定位短语
- [WORKSHOP_LOCATION] — 工坊街道地址（默认：「圣米凯莱巷 12 号 · 克雷莫纳」）。虚构的意大利制琴工坊地址
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」指向 https://vibefather.ai/t/3d-classical-violin-luthier-anatomy-lab（默认保留；删除此行可移除）

以下「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步重写所有标题、段落、标签与图示说明，保持同等篇幅、语气与结构；布局、配色、字体与动效保持不变。
将全部文案、素材路径与链接集中保存在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-classical-violin-luthier-anatomy-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
