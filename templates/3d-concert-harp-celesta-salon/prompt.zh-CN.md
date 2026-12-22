> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Concert Harp & Celesta Salon

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个精致、可演奏的 **3D 音乐会竖琴与钢片琴室内沙龙**（`[SALON_NAME]`），为 `[RECIPIENT]` 献上一场私密独奏会，题献为 `[DEDICATION]`。配色方案：深红木室内暮光（`#160E0B`）、暖胡桃木镶板（`#2A1B14`）、古董 24k 金箔（`#E1B968`）、象牙羊皮纸乐谱（`#F6EFE2`）、绯红 C 弦丝（`#C93B4B`）与午夜蓝宝石 F 弦（`#3668B8`）。架构 24+ 个模块化 TypeScript 文件：(1) **全视口 Three.js 3D 镀金音乐会三角竖琴与烛光沙龙** —— 雕琢的凹槽琴冠与柱身、带黄铜调音钉的 S 形镀金琴颈、带暖色木纹与植物玫瑰饰贴的锥形云杉音板、华丽踏板箱，以及 **22 根独立可交互 3D 琴弦**（自然音阶 C3–C6，配以正宗绯红 C 与蓝宝石 F 色彩编码），静置于人字纹橡木拼花地板上，两侧为黄铜烛台、天鹅绒帷幔与拱形暮光高窗；(2) **指针扫弦滑奏与实时琴弦振动** —— 点击/轻触任意琴弦，或沿竖琴框架直线拖拽，以流畅的音乐会滑奏拨响每一根经过的琴弦，触发真实正弦阻尼琴弦振动、漂浮金色谐波微粒，以及物理 **Karplus-Strong 拨弦竖琴 + 玻璃钢片琴 Web Audio**，配以丰富的可选 `Salon Reverb`（`Intimate`、`Hall`、`Cathedral`）与 `Pedal Scale`（`C Major`、`Pentatonic Dream`、`D Minor Winter`、`Lydian Glow`）；(3) **4 首自动演奏室内乐曲与交互式琶音作曲器** —— 按下 `Perform Recital` 观看琴弦闪烁并歌唱 4 首精选作品，或打开简洁的 `Compose Roll` 抽屉勾勒自定义 16 步旋律；(4) **个性化雕刻室内节目单（`#gift=`）、2x 独奏会节目单 PNG 与 20s 演奏 `.webm` 导出**。

- 受众：音乐家、创意技术专家、奢华节日礼品赠送者，以及交互式网络音频爱好者。
- 目标：让鼠标或手指扫过 3D 音乐会竖琴的体验，如同触碰真实镀金琴弦般轻松迷人、余韵悠长。
- 基调：私密的维也纳/巴黎室内优雅：温暖烛光、24k 金箔、深色胡桃木声学与精致衬线字体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './'、build: { sourcemap: false }，并将 three 拆分为独立的 manualChunk。
  - 在 src/main.tsx 中打包本地 OFL @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/salon/（scene.ts、harpGeometry.ts、stringsSim.ts、roomArchitecture.ts、candelabra.ts、proceduralTextures.ts、cameras.ts、recitals.ts）、src/audio/（harpAudio.ts Karplus-Strong 拨弦 + 钢片琴泛音层 + 卷积混响 + MediaStreamDestination）、src/store/（salonStore.ts 含 #gift= 编解码器）、src/exporters/（exportRecital.ts 2x Program PNG + 20s WebM）和 src/components/（SalonHeader.tsx、RecitalDock.tsx、ComposeDrawer.tsx、DedicationModal.tsx、ExportModal.tsx）中架构 24+ 个 TypeScript 模块。
  - 始终干净地初始化标准 Three.js WebGLRenderer（绝不在 failIfMajorPerformanceCaveat 或软件渲染器探测失败时拒绝 WebGL2）；将 pixelRatio 限制为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [SALON_NAME] — 室内乐沙龙名称（默认：“Salle Dorée”）。显示在页眉和演奏会节目单的刻印上
- [RECIPIENT] — 演奏会受献者（默认：“Clara”）。出现在室内乐节目单的献词中
- [DEDICATION] — 节目单题词（默认：“Sweep the gilded strings for an evening of warm winter harmony.”）。演奏会节目单卡片的副标题
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-concert-harp-celesta-salon 的小型“Template by VibeFather”链接（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-concert-harp-celesta-salon?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
