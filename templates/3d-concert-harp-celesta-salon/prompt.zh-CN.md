> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 音乐会竖琴与钢片琴沙龙

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
打造一座精致且可实时演奏的 **3D 音乐会竖琴与钢片琴室内乐沙龙**（`[SALON_NAME]`），为 `[RECIPIENT]` 献上一场私密独奏会，并镌刻献词 `[DEDICATION]`。配色采用深红木暮色厅堂（`#160E0B`）、温润胡桃木护墙板（`#2A1B14`）、古董 24k 金箔（`#E1B968`）、象牙羊皮纸乐谱白（`#F6EFE2`）、绯红 C 弦丝绒色（`#C93B4B`）与午夜蓝宝石 F 弦色（`#3668B8`）。架构 24 个以上模块化 TypeScript 文件：（1）**全视口 Three.js 3D 鎏金音乐会大竖琴与烛光沙龙**——精雕凹槽琴冠与柱身、带黄铜调音弦轴的 S 形鎏金琴颈、带温润木纹与植物玫瑰花窗贴花的渐窄云杉音板、华丽踏板座，以及 **22 根独立可交互 3D 琴弦**（自然音阶 C3–C6，严格遵循经典绯红 C 弦与蓝宝石 F 弦色标），稳立于人字拼橡木地板之上，两侧环绕黄铜烛台、丝绒帷幔与暮色高拱窗；（2）**指针扫弦滑奏与实时琴弦物理振动**——点击/轻触任意琴弦，或直接拖曳划过琴框，即可以行云流水的音乐会滑奏（glissando）拨响每一根掠过的琴弦，触发真实的正弦阻尼振动、漂浮金色泛音光尘，以及物理级 **Karplus-Strong 拨弦竖琴 + 玻璃钢片琴 Web Audio 合成引擎**，支持丰润可选的「沙龙混响」（「私密室」「音乐厅」「大教堂」）与「踏板音阶」（「C 大调」「梦幻五声」「冬日 D 小调」「利底亚微光」）；（3）**4 首自动演奏室内乐曲目与交互式琶音编曲器**——点击「演奏独奏会」即可欣赏琴弦流光颤动并演绎 4 首精选乐曲，或展开精致的「编曲乐卷」抽屉自由勾勒自定义 16 步旋律；（4）**定制镌刻室内乐节目单（`#gift=`）、2 倍清晰度节目单 PNG 与 20 秒演奏 `.webm` 导出**。

- 受众：音乐人、创意技术开发者、高端节庆赠礼者以及交互式 Web Audio 爱好者。
- 目标：让鼠标或指尖划过 3D 音乐会竖琴的瞬间，如真实轻抚鎏金琴弦般灵动迷人、余韵悠长。
- 调性：私密的维也纳/巴黎室内乐沙龙雅致格调：温暖烛火、24k 金箔、深胡桃木声学空间与考究衬线排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、build: { sourcemap: false }，并将 three 拆分为独立的 manualChunk。
  - 在 src/main.tsx 中本地打包引入 OFL 字体 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 按职责架构 24 个以上 TypeScript 模块，分布于 src/salon/（scene.ts、harpGeometry.ts、stringsSim.ts、roomArchitecture.ts、candelabra.ts、proceduralTextures.ts、cameras.ts、recitals.ts）、src/audio/（harpAudio.ts 实现 Karplus-Strong 拨弦 + 钢片琴泛音层 + 卷积混响 + MediaStreamDestination）、src/store/（含 #gift= 编解码的 salonStore.ts）、src/exporters/（支持 2x 节目单 PNG 与 20s WebM 导出的 exportRecital.ts）以及 src/components/（SalonHeader.tsx、RecitalDock.tsx、ComposeDrawer.tsx、DedicationModal.tsx、ExportModal.tsx）。
  - 始终以标准方式干净初始化 Three.js WebGLRenderer（切勿因 failIfMajorPerformanceCaveat 或软件渲染器探测而拒绝 WebGL2），并将 pixelRatio 上限限制为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [SALON_NAME] — 室内乐沙龙名称（默认：「金辉乐厅」）。显示于顶栏与镌刻版独奏会节目单
- [RECIPIENT] — 独奏会致敬嘉宾（默认：「林晚晴」）。展示于室内乐节目单题献处
- [DEDICATION] — 节目单题献词（默认：「轻扫鎏金琴弦，共度一席温润冬夜和声。」）。展示于独奏会节目单卡片副标题
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-concert-harp-celesta-salon 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-concert-harp-celesta-salon?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
