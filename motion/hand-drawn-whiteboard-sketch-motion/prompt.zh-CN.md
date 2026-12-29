> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手绘白板工作流草图动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖米白手账纸画布（`#FAF6EE`）60fps 确定性动效模块，呈现生动清爽的手绘白板工作流草图讲解动画。自然灵动的多遍手绘钢笔炭黑线条逐笔勾勒出三节点创意流水线（[NODE_1]「灵感火花」→ [NODE_2]「AI 原型」→ [NODE_3]「全球发布」），顶部配手写体横幅标题 [HEADLINE]（「好创意如何落地」），点缀弧形手绘连接箭头、半透明柠檬黄（`#FDE047`）与柔珊瑚粉（`#FB7185`）荧光笔抹色、弹跳涂鸦星芒、12fps 细腻手绘线条微颤质感、带静音开关的手势触发程序化 Web Audio 铅笔沙沙声效，以及对外暴露的 `window.__vfSeek(t)` 确定性时间轴控制。首屏加载时仅展示居中占据 >= 75% 视觉焦点的实时循环 60fps 手绘白板舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态暖纸悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：内容创作者、教育工作者、独立开发者与创业创始人，用于打造温暖亲切的手绘工作流讲解动画、课程开场、社交短视频与编辑风产品故事。
- 目标：首屏即刻呈现温暖利落的手绘白板讲解动效，支持 `window.__vfSeek(t)` 确定性寻帧、实时工作流预设与可编辑节点文案、手账纸色板切换、带静音开关的手势触发 Web Audio 铅笔草图音效、时间轴拖轨与倍速控制、真实离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：温暖、手工温度、杂志编辑感、轻快愉悦且如摄影棚般干净——细腻棉质手账纸搭配利落钢笔墨线、阳光感荧光笔叠色与灵动涂鸦细节。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/caveat (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径打包为完全自包含的静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/caveat/500.css`、`600.css`、`700.css`；`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 配置手写展示体、编辑无衬线体与等宽字体变量。首次 Canvas 2D 绘制前显式等待 `document.fonts.ready`，保证第 0 帧 Caveat 与 Plus Jakarta Sans 字形锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/sketch.ts`、`src/engine/prng.ts`、`src/engine/roughStroke.ts`、`src/engine/choreography.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/paperTextureLayer.ts`、`src/engine/layers/nodeCardsLayer.ts`、`src/engine/layers/connectorArrowsLayer.ts`、`src/engine/layers/highlighterLayer.ts`、`src/engine/layers/doodleAccentsLayer.ts`、`src/audio/pencilSketchSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/WhiteboardStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderWhiteboardSketchFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保外部视频导出器、时间轴手动拖轨、实时播放、2x PNG 快照与离线 60fps WebM 录制逐帧一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE]、[NODE_1]、[NODE_2]、[NODE_3]）、配对手写副注（「原始笔记与提示词」、「实时界面 + 代码」、「一键全球上线」）、曲线箭头标注（「30 秒出初稿」、「一键交付」）、3 套精选工作流预设（创意流水线、课程学习法、产品迭代闭环）、4 套手账纸色板（暖米白墨迹、蓝图方格纸、牛皮纸工作室、深岩黑板）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 轻量印制在草图顶部索引标签上的虚构手账工作室或创作者品牌名（默认：「田野笔记社」）。印于顶部笔记本索引标签并用作导出 WebM/PNG 文件名前缀的简短虚构工作室名称。
- [HEADLINE] — 白板顶部手写体主横幅标题（默认：「好创意如何落地」）。绘制于三节点工作流程图正上方的 3–5 词精炼手写体标题。
- [NODE_1] — 第 1 阶段工作流卡片标题（默认：「灵感火花」）。搭配手绘灯泡涂鸦与暖柠檬黄荧光笔刷色的第 1 阶段标签。
- [NODE_2] — 第 2 阶段工作流卡片标题（默认：「AI 原型」）。搭配手绘线框画布涂鸦与半透明珊瑚粉荧光笔刷色的第 2 阶段标签。
- [NODE_3] — 第 3 阶段工作流卡片标题（默认：「全球发布」）。搭配手绘纸飞机地球涂鸦、薄荷绿荧光笔与手圈「LIVE!」印章的第 3 阶段标签。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/hand-drawn-whiteboard-sketch-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、节点卡片、箭头旁白与预设，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 暖米白手账纸 `#FAF6EE` — 全出血 100dvh 触感冷压棉质手账纸舞台底色
- 象牙手绘卡片 `#FFFDF9` — 每张手绘流程节点卡内部轻盈提亮纸面与右下角悬浮胶囊底色
- 制图点阵米灰 `#E5DBC7` — 精致手账点阵网格、笔记本边线与弹层极细分隔线
- 钢笔炭黑墨水 `#1F242C` — 核心多遍有机手绘墨线轮廓、弧形连接箭头、手写标题与涂鸦线条
- 石墨批注灰 `#5B6472` — 次级铅笔步骤旁白、节点副注与控制弹层辅助标签文字色
- 柠檬黄荧光笔 `#FDE047` — 扫过「灵感火花」标题与灯泡光芒射线的半透明斜头荧光笔刷色
- 珊瑚粉标记笔 `#FB7185` — 扫过「AI 原型」的半透明荧光笔色、主标题双下划线与胶囊激活强调色
- 薄荷绿发布笔 `#34D399` — 扫过「全球发布」的荧光笔色、边栏勾选标记与代码复制成功确认色
- 晴空蓝彩铅 `#38BDF8` — 灵动轨道虚线轨迹、弹跳涂鸦星芒填充与时间轴拖轨激活滑块

### 字体
- 手写草图标题、节点名称与箭头旁白：Caveat (OFL)，字重 500/600/700
- 节点副注、预设胶囊与控制弹层：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 步骤角标、帧号读数与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 暖米白手账纸（`#FAF6EE`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。手绘横幅、三节点创意流水线卡片、弧形连接箭头与涂鸦星芒在 1440x900 桌面端居中平衡排布，占据约 82% 视口宽度并保留充裕纸面安全边；在 9:16 竖屏与 390x844 移动端自动重排为清晰的纵向三步手绘流配向下弧形箭头，零裁切、零重叠。右下角唯一暖纸悬浮胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：三张流程卡片通过程序化微颤贝塞尔曲线呈现自然手工微不规则圆角矩形（约 18px 视觉圆角）；右下角悬浮胶囊与手圈「LIVE!」印章采用 999px 全胶囊/圆环形态；暖纸控制与导出弹层采用 16px 圆角；画幅切换、输入框与代码标签页采用 10px 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 8.0 秒叙事循环（480 帧，支持 0.5x–2.0x 变速），经由 `renderWhiteboardSketchFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，保证每一段逐笔弧长、斜头荧光笔宽度、涂鸦弹跳与线条微颤种子 100% 确定可复现。
- 动效：鲜活即刻开场（0.00s–2.10s）：第 0 帧即清晰呈现暖手账纸、已完成绘制并带珊瑚粉双下划线的 [HEADLINE] 手写横幅，以及正在利落勾勒双遍有机墨框的第 1 节点（[NODE_1]「灵感火花」），随即柠檬黄荧光笔（`#FDE047`）自左向右刷过标题，手绘灯泡绽放放射墨点光芒。
- 动效：第 2 阶段草图推进（2.10s–4.20s）：弧形钢笔箭头 1->2 带着虚线动感短划与「30 秒出初稿」手写旁白流畅划出；第 2 节点（[NODE_2]「AI 原型」）绘出双遍手绘框、带脉动光标符号的分层界面线框草图，并刷上柔珊瑚粉（`#FB7185`）荧光笔抹色。
- 动效：第 3 阶段收官与涂鸦欢呼（4.20s–6.70s）：弧形回环箭头 2->3 落向第 3 节点（[NODE_3]「全球发布」），勾勒卡片轮廓、起飞纸飞机与地球虚线航迹、薄荷绿荧光笔（`#34D399`）、带过冲弹簧弹出感的手圈「LIVE!」印章、依次打勾的边栏复选框，以及画面四周 6 颗轻快弹跳的四芒涂鸦星。
- 动效：12fps 手绘沸腾线定格与轻盈擦纸循环（6.70s–8.00s）：完整手绘流程图在丝滑 60fps 舞台中保持细腻的 12fps 量化 Mulberry32 线条微颤（还原经典逐帧手绘动画的生命力），随后于 7.35s–8.00s 以利落斜向草图橡皮擦扫过衔接回第 0 帧；遵循 `prefers-reduced-motion: reduce` 时定格在完整成品插画帧（`t = 6.20s`）且关闭线条抖动，同时保留编辑、拖轨与导出交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 暖米白冷压棉纸（`#FAF6EE`）编辑风手绘插画：确定性细纸纤维纹理、细腻制图点阵、淡暖色左侧笔记边线、带钢笔提按粗细变化的多遍有机粗糙贝塞尔墨线、正片叠底感半透明斜头荧光笔刷色、定制手绘灯泡/线框/纸飞机地球涂鸦、沿活跃笔迹滑行的微缩钢笔尖以及弹跳四芒星。零外部照片、零位图、零第三方标识。

## 页面与区块
### 手绘白板工作流草图动效舞台 (`index.html`)
1. **全出血暖纸 60fps 白板工作流舞台** — 整个视口在 100dvh 下直接展开为全出血暖米白手账纸（`#FAF6EE`），首屏绝无常驻顶部标题栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端（横向三节点创意流水线）与 390x844 移动端（自动重排为纵向三节点配向下弧形箭头）均居中占据 >= 75% 视觉焦点，实时运行绑定 `window.__vfSeek(t)` 的确定性 60fps HTML5 Canvas 2D 手绘引擎 `renderWhiteboardSketchFrame(ctx, w, h, elapsedSec, config)`：（1）`paperTextureLayer.ts` 渲染暖米白棉纸底色（`#FAF6EE`）、确定性 Mulberry32 细纸纤维、淡雅制图点阵（`#E5DBC7`）与顶部编辑索引印章 [BRAND]（「田野笔记社」）+「WORKFLOW SKETCH · 01–03」（Alpha 透明导出模式下自动隐藏，让墨线与卡片悬浮在 `alpha=0` 真透明通道上）；（2）`highlighterLayer.ts` 绘制柠檬黄（`#FDE047`）、珊瑚粉（`#FB7185`）与薄荷绿（`#34D399`）半透明斜头荧光笔刷痕，带有真实毡尖起落斜切边缘，动态扫过各节点标题及顶部 [HEADLINE]（「好创意如何落地」）双下划线；（3）`nodeCardsLayer.ts` 在象牙手绘卡片（`#FFFDF9`）与斜线排线阴影上绘出三张有机多遍钢笔炭黑框（`#1F242C`）：节点 01 [NODE_1]（「灵感火花」）配手绘灯泡光芒与「原始笔记与提示词」，节点 02 [NODE_2]（「AI 原型」）配手绘分层线框、小光标与「实时界面 + 代码」，节点 03 [NODE_3]（「全球发布」）配起飞纸飞机、地球虚线弧、手圈「LIVE!」印章与「一键全球上线」；（4）`connectorArrowsLayer.ts` 渐进勾勒弧形手绘连接箭头、箭翼、动感短虚线与 Caveat 手写标注（「30 秒出初稿」、「一键交付」），并在绘制瞬间伴随一枚微型钢笔尖沿活跃笔触末端轻巧滑行；（5）`doodleAccentsLayer.ts` 驱动四芒晴空蓝/珊瑚/柠檬黄涂鸦星弹跳、边栏勾选框依次打勾（`[✓]`）及全画面细腻的 12fps 量化手绘微颤质感。点击舞台任意处可干净重绘整套流程，空格键一键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 暖米白纸面（`#FAF6EE`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas 并占据 >= 75% 视觉焦点，在 1440x900 桌面端与 390x844 移动端（竖屏纵向重排）零滚动、零常驻外框。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 8.0s 逐笔手绘循环，第 0 帧即呈现横幅与节点 01 运笔入画，支持点击重绘与空格键播放/暂停。
2. **右下角折叠暖纸微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态暖象牙悬浮胶囊（高度 36px–40px，严格 `<= 40px`），外层包裹元素带有 `data-vf-stage-chrome` 属性以便自动缩略图与视频录制管线干净隔离纯草图舞台，同时在交互演示中保持 100% 可用。采用触感暖纸编辑风格（`rgba(255,253,249,0.92)`、`backdrop-blur-xl`、`1px rgba(31,36,44,0.14)` 墨线细边框与柔和纸面阴影），内含 5 枚精炼 Lucide 控件（桌面端图标 + 短标签，390x844 移动端以图标优先紧凑排布零横向溢出）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化铅笔沙沙划纸声与完成轻音，配实时 `Volume2`/`VolumeX` 图标）；（3）Controls 控制（切换暖纸控制弹层）；（4）Export 导出（打开弹层并直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（展开右侧滑出多引擎代码抽屉）。激活按钮以珊瑚粉标记笔（`#FB7185`）/ 钢笔炭黑墨水（`#1F242C`）暖感高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端零横向溢出。
   动效：150ms 轻快按压回弹（`scale 0.97`）与暖墨悬停着色。
3. **按需手账本控制与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊正上方展开暖象牙编辑弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明底墨迹导出）；（2）精选工作流预设——3 枚一键按钮（「创意流水线」、「课程学习法」、「产品迭代闭环」），即时替换主标题、3 张节点标题、副注与箭头标注并重新流畅绘制；（3）实时文案编辑框，立即更新 60fps 白板上的 [BRAND]、[HEADLINE]、[NODE_1]、[NODE_2] 与 [NODE_3]；（4）手账纸配色卡——4 套触感纸面方案（默认暖米白墨迹 `#FAF6EE`、蓝图方格纸、牛皮纸工作室、深岩黑板）；（5）时间轴与手绘质感控制——确定性时间轴拖轨滑块（0.00s–8.00s，实时帧号读数与 `window.__vfSeek` 共用内核）、倍速滑块（0.5x–2.0x）以及手绘微颤抖动强度滑块（0x–1.5x）；（6）手势触发 Web Audio 铅笔草图音效开关（「Pencil Sketch SFX: Off / On」），仅在用户点击后初始化 `AudioContext`，纯代码合成随运笔速度调制的柔和石墨沙沙纸面摩擦声与节点落笔轻巧木琴/气泡提示音（零外部音频文件，暂停时自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 8.0s 480 帧循环，带进度条并按 [BRAND] 自动命名下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 暖米白编辑面板（`bg-[#FFFDF9]/96 backdrop-blur-2xl border border-[#1F242C]/15 rounded-2xl p-4 shadow-2xl text-[#1F242C]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，210ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出炭黑墨框代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[HEADLINE]、全部 3 个工作流节点文案、纸面配色、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` SVG `stroke-dashoffset` 手绘白板工作流组件，内置荧光笔扫色与弹跳涂鸦星；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + SVG/Canvas 白板手绘模块，使用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + SVG/Canvas 三节点手绘流程图动画，内置确定性寻帧引擎且零外部脚本或 CDN 链接。配备清晰 JetBrains Mono 等宽排版与即时「Copy Code」→「Copied」薄荷绿发布笔（`#34D399`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1F242C]/97 backdrop-blur-2xl border-l border-[#E5DBC7]/20 text-[#FAF6EE]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：250ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和暖炭遮罩。

## 素材
- font：通过 `@fontsource/caveat`、`@fontsource/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Caveat（500/600/700）、Plus Jakarta Sans（400/500/600/700）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、RotateCcw 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 暖棉纸纤维、制图点阵、多遍有机钢笔贝塞尔曲线、半透明斜头荧光笔抹色、手绘灯泡/线框/纸飞机地球涂鸦与弹跳星芒。零外部照片、零位图、零第三方标识。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血暖米白手账纸（#FAF6EE）100dvh 舞台必须将三节点手绘流程图居中占据 >= 75% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁提及任何真实软件品牌、AI 厂商、白板应用或竞品名称，且严禁在前端任意位置展示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；暖米白手绘白板画布必须在第 0 帧即刻呈现清晰手写横幅与正在落笔绘制的节点 01，在 1440x900 桌面端与 390x844 移动端均保持零控制台报错与零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/hand-drawn-whiteboard-sketch-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
