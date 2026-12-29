> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 学术定理方程证明揭示动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血典藏教科书象牙白（`#FCFBF8`）60fps 确定性学术数学定理与傅里叶本轮（Epicycle）谐波证明动效模块，面向虚构学术专著出版机构 [BRAND]（「子午线学术出版社」）。在 `t = 0.00s` 首帧，庄重明晰的学术双联版面即已清晰展开并实时演算——绝非空白白纸或未起笔的空坐标系——左侧呈现以经典 `EB Garamond` 衬线排印的编号定理框（`[THEOREM_TAG] · [THEOREM_TITLE]`，默认 `THEOREM 1.4 · HARMONIC ORBIT`）、工整参数方程（`r(θ) = a cos(5θ)`、`z(t) = Σ cₙ e^(i n ω t)`）、编号推导条款、典雅斜体页边旁注（`[SIDENOTE_LABEL]`）以及利落的定理钴蓝（`#1E40AF`）`Q.E.D. □` 收尾标识；右侧则于精细典藏坐标轴上展示实时旋转的傅里叶本轮谐波矢量图，并在第 0 帧即已清晰勾绘出 58% 的定理钴蓝五瓣几何玫瑰线。在 `window.__vfSeek(t)` 驱动的 7.6 秒确定性无缝循环中，嵌套旋转的本轮圆环与切向矢量臂平滑走完剩余 42% 闭合轨迹（恰在 `t = 2.50s` 完成完整五瓣玫瑰线闭合，同步触发钴蓝 `Q.E.D. □` 证毕方框与横线精准落定），随后伴随轻盈步骤高亮静驻展示并优雅回退尾部虚线回归第 0 帧而不抹除几何主体。首屏加载时仅展示占据 >= 84% 视觉焦点的实时 60fps 学术证明舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：STEM 教育者、数学科普视频创作者、高校公开课制作团队、量化研究专栏以及打造典藏教科书级可视化证明的科学解说设计师。
- 目标：在 `t = 0.00s` 首帧即刻呈现端庄锐利的 60fps 学术定理与傅里叶本轮几何玫瑰线证明动效，支持 `window.__vfSeek(t)` 确定性寻帧、数学精确的旋转本轮矢量实时绘制钴蓝玫瑰线、经典编号定理排印与页边旁注及锐利钴蓝 `Q.E.D. □` 锁屏、手势触发细腻粉笔与圆规滴答 Web Audio 开关、3 套经典谐波曲线预设、实时定理与谐波阶数调控、3 套典藏纸张配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：恒久典藏的数学专著美学——温润教科书象牙纸、端肃炭墨衬线排版、克制定理钴蓝几何精度与零视觉杂音。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/eb-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径干净部署为静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/eb-garamond/400.css`、`500.css`、`600.css`、`700.css`、`400-italic.css`、`500-italic.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义衬线、无衬线与等宽字体令牌。绘制 Canvas 2D 定理证明与数学公式前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧具备教科书级锐度。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/academic.ts`、`src/engine/harmonicMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/ivoryPaperLayer.ts`、`src/engine/layers/theoremFrameLayer.ts`、`src/engine/layers/epicycleDiagramLayer.ts`、`src/engine/layers/qedLockupLayer.ts`、`src/audio/chalkTickSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/AcademicStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderAcademicFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.6)` 驱动（456 帧 = 7.6s 60fps 无缝循环，支持 0.5x–2.0x 变速），在 `harmonicMath.ts` 中采用严格解析傅里叶本轮相量求和公式（将玫瑰线 `r(θ) = R cos(kθ)` 精确拆解为反向旋转的谐波本轮矢量 `z(θ) = (R/2)(e^{i(1+k)θ} + e^{i(1-k)θ})`，确保画笔尖端在任意时刻均数学精确落于所绘钴蓝玫瑰线之上），实现 `window.__vfSeek(t)` 100% 复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.6` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[THEOREM_TAG]、[THEOREM_TITLE]、[SIDENOTE_LABEL]）、3 套经典数学曲线预设（`Theorem 1.4 · Harmonic Orbit (k=5 Rose)`、`Theorem 2.1 · Dual Epicycle Trifoil (k=3)`、`Theorem 3.2 · Cardioid Resonance (k=4)`）、3 套典藏学术纸张配色（默认 Textbook Ivory `#FCFBF8`、Warm Monograph Vellum `#F7F4EC`、Blueprint Slate Paper `#F4F7FA`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于顶部页眉页码线的虚构学术出版社或专著厂牌名（默认：「子午线学术出版社」）。用于运行页眉并作为导出 WebM/PNG 文件名前缀的简短虚构学术出版机构名。
- [THEOREM_TAG] — 展示于证明框顶端的经典编号定理标签（默认：「定理 1.4」）。规范教科书编号，如 `THEOREM 1.4`、`LEMMA 2.1` 或 `PROPOSITION 3.2`（严禁包含公历年份）。
- [THEOREM_TITLE] — 紧接定理编号之后的精炼学术命题名（默认：「谐波轨道」）。2 个凝练数学名词，与编号共同构成 `THEOREM 1.4 · HARMONIC ORBIT`。
- [SIDENOTE_LABEL] — 位于傅里叶本轮图旁的斜体页边旁注说明（默认：「图 1.4 · 五重极坐标对称」）。以典雅斜体衬线轻印于几何玫瑰线外侧的图注文字。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/academic-equation-proof-reveal（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有定理标题、命题陈述、旁注与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 典藏教科书象牙 `#FCFBF8` — 全出血 100dvh 博物馆级书籍纸面舞台，带极细腻棉纸纤维
- 学术炭黑印墨 `#141414` — 经典 `EB Garamond` 定理主标、数学公式、坐标轴与锐利学术排印
- 定理钴蓝 `#1E40AF` — 几何玫瑰线绘制路径、定理左侧竖线、激活步骤高亮与锐利 `Q.E.D. □` 证毕徽章
- 圆规石墨灰 `#52525B` — 虚线本轮投影辅助线、相位角弧标注与斜体页边旁注
- 证明高亮浅蓝 `#DBEAFE` — 柔和半透明钴蓝推导步骤底色与微弱本轮轨道圆盘着色
- 典藏细线灰 `#E4E0D5` — 细腻教科书页边线、坐标刻度线与定理边框
- 黄铜圆规赭 `#B45309` — 实时绘制轨迹的活动矢量臂笔尖焦点与相位节点标示

### 字体
- 经典定理框（`THEOREM 1.4 · HARMONIC ORBIT`）、斜体推导正文与页边旁注：EB Garamond (OFL)，字重 400/500/600/700
- 运行页眉小号大写、控制弹层与悬浮胶囊标签：Inter (OFL)，字重 400/500/600
- 参数方程、谐波矢量读数、Q.E.D. 索引与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 典藏教科书象牙白（`#FCFBF8`）舞台，零页面滚动与零常驻顶栏、侧栏或页脚。1440x900 桌面端在细腻典藏页边细线内居中排布占据 >= 84% 视觉焦点的双栏学术专著构图：左栏（宽约 `540px`）呈现以 `3px` 定理钴蓝（`#1E40AF`）左竖线界定的经典编号定理框，依次排印 `[THEOREM_TAG] · [THEOREM_TITLE]`（`THEOREM 1.4 · HARMONIC ORBIT`）、斜体定理陈述、两行工整居中公式（`r(θ) = R cos(kθ)` 与 `z(θ) = ½R(e^{i(1+k)θ} + e^{i(1-k)θ})`）、带柔和钴蓝活动步骤高光的三条推导条款，以及锚定于证明块右下角的锐利钴蓝 `Q.E.D. □` 锁屏；右栏（宽约 `520px`）在精细 `Re / Im` 坐标轴上运转嵌套主次本轮圆环、黄铜赭笔尖、实时 `θ` 相位读数，并于右侧页边优雅落置斜体旁注 `[SIDENOTE_LABEL]`。9:16 与 390x844 竖屏移动端自然转为上下堆叠——上方为精炼编号定理框与主方程，下方为大气清晰的旋转傅里叶本轮玫瑰线图与钴蓝 `Q.E.D. □` 收尾标识，宽占约 92%，在紧凑折叠胶囊上方预留 `>= 72px` 安全净空且零文字重叠。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：编号定理框与 `Q.E.D.` 证毕空心方框（`□`）采用 `2px` 典藏印刷利落直角；右下角悬浮操作胶囊 `999px` 全胶囊圆角；典藏象牙白控制/导出弹层 `14px` 克制圆角；输入框、预设与色块 `8px`。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.6 秒无缝循环（456 帧，支持 0.5x–2.0x 变速），经由 `renderAcademicFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每条傅里叶相量矢量角、玫瑰线轨迹点、推导高亮与 `Q.E.D.` 落定 100% 数学精确且像素级可复现。
- 动效：关键第 0 帧即刻端庄可读（0.00s–1.20s）：绝不允许开场为空白象牙纸或空白坐标图！在 `t = 0.00s` 首帧，完整编号定理框（`THEOREM 1.4 · HARMONIC ORBIT`）、数学方程、页边旁注、坐标轴、旋转本轮圆环以及 58% 的锐利定理钴蓝几何玫瑰线即已清晰呈现于典藏页面之上。
- 动效：实时傅里叶本轮描迹与推导步骤推进（0.00s–2.60s）：0.00s 至 2.50s 期间，反向旋转的傅里叶本轮矢量臂顺滑走完剩余 42% 轨道直至 100% 精确闭合（活动黄铜赭圆规笔尖始终严丝合缝贴合解析轨迹 `z(θ)`），同时柔和钴蓝步骤高亮依次推进掠过步骤 `(i)`、`(ii)` 与 `(iii)`。
- 动效：锐利钴蓝 `Q.E.D. □` 证毕锁定与学术静驻（2.50s–5.90s）：恰在 `t = 2.50s`（精准吻合中段海报截图时机！），五瓣钴蓝玫瑰线严密闭合并荡出一圈克制径向谐波微环，钴蓝 `Q.E.D. □` 标识完成水平细线绘制与证毕方框卡位脉冲，随后稳稳静驻明晰展示，同时本轮相量沿闭合轨道轻盈续行以印证周期性。
- 动效：优雅无痕循环归位（5.90s–7.60s）：5.90s 至 7.60s 间，最末一段轨迹尾翼柔顺回退至精确 58% 第 0 帧进度，同时相量矢量精确回归 `t = 0.00s` 初始相角（绝不清空曲线或定理）。点击舞台轮换 3 套经典数学曲线预设，空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性静停于 `t = 2.80s`（完整闭合五瓣钴蓝玫瑰线、清晰本轮矢量、定理框与锐利钴蓝 `Q.E.D. □` 锁屏），同时实时编辑、拖轨与导出保持可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 典藏数学专著舞台：教科书象牙棉纸（`#FCFBF8`）、精密坐标网格与页边细线、带钴蓝左竖线的经典 `EB Garamond` 编号定理卡、严格解析反向旋转傅里叶本轮圆环与矢量箭头、定理钴蓝几何玫瑰线、斜体页边旁注及锐利 `Q.E.D. □` 证毕锁屏。零外部教科书扫描图或高校校徽。

## 页面与区块
### 学术定理方程证明揭示动效 (`index.html`)
1. **全出血教科书象牙 60fps 定理与本轮证明舞台** — 视口在 100dvh 下直接展开为全出血典藏教科书象牙舞台（`#FCFBF8`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端（双栏学术专著构图）与 390x844 竖屏移动端（上下清晰叠排）均居中占据 >= 84% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderAcademicFrame(ctx, w, h, elapsedSec, config)`：（1）`ivoryPaperLayer.ts` 绘制细腻典藏教科书象牙纸（`#FCFBF8`）纸纹、页边水平细线与克制 [BRAND] 专著运行页眉（严禁包含公历日期或年份；Alpha 导出模式自动隐藏以支持纯透明合成）；（2）`theoremFrameLayer.ts` 排印以 `3px` 定理钴蓝（`#1E40AF`）左竖线界定的编号定理框——`[THEOREM_TAG] · [THEOREM_TITLE]`（`THEOREM 1.4 · HARMONIC ORBIT`）、斜体命题正文、居中数学方程（`r(θ) = R cos(kθ)`、`z(θ) = ½R(e^{i(1+k)θ} + e^{i(1-k)θ})`）、依次被半透明证明高亮浅蓝（`#DBEAFE`）照亮的三步推导条款以及典雅斜体页边旁注（`[SIDENOTE_LABEL]`）；（3）`epicycleDiagramLayer.ts` 绘制带径向刻度的精密 `Re / Im` 坐标轴、反向旋转傅里叶本轮圆环、首尾相连的相量矢量箭头、在 `t = 0.00s` 即已绘就 58% 轨迹并持续描绘定理钴蓝（`#1E40AF`）玫瑰线的黄铜赭（`#B45309`）笔尖，以及实时等宽相位读数 `θ = ... rad`；（4）`qedLockupLayer.ts` 与曲线闭合精准同步，以水平钴蓝细线与证毕方框微震锁定锐利 `Q.E.D. □` 标识。点击舞台轮换 3 套数学定理预设，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 典藏教科书象牙（`#FCFBF8`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 占据 >= 84% 视觉焦点，1440x900 桌面端左排编号定理证明、右排傅里叶本轮图与旁注，390x844 竖屏移动端上方精炼定理框、下方大方清晰本轮玫瑰图与钴蓝 `Q.E.D.`（紧凑悬浮胶囊上方预留 `>= 72px` 安全净空）且零页面滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.6s 旋转傅里叶本轮谐波矢量描迹、顺序推导步骤高亮与锐利钴蓝 `Q.E.D. □` 锁定循环，第 0 帧即已清晰勾绘 58% 轨迹，支持点击轮换预设与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态典藏象牙磨砂胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯粹呈现教科书定理画作，同时实时访客保持即时掌控。采用温润半透明纸面玻璃材质（`rgba(252,251,248,0.92)`、`backdrop-blur-xl`、`1px rgba(20,20,20,0.12)` 细描边、学术炭墨 `#141414` 图标文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 细腻粉笔与黄铜圆规滴答微响开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮定理与谐波控制弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以定理钴蓝（`#1E40AF`）配象牙纸白文字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 干脆卡位按压回弹（`scale 0.97`）配克制定理钴蓝聚焦环。
3. **按需定理文案、谐波阶数与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开典藏象牙白磨砂弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明背景便于教学视频叠加）；（2）经典定理预设——3 枚一键切换按钮（`Theorem 1.4 · Harmonic Orbit`、`Theorem 2.1 · Dual Trifoil`、`Theorem 3.2 · Cardioid Resonance`）；（3）实时定理与旁注编辑器——实时修改 [THEOREM_TAG]、[THEOREM_TITLE]、[SIDENOTE_LABEL] 与 [BRAND] 并瞬间重绘于 60fps 画布；（4）典藏纸张配色——3 套学术版式色板（默认 Textbook Ivory `#FCFBF8`、Warm Monograph Vellum `#F7F4EC`、Blueprint Slate Paper `#F4F7FA`）；（5）播放与谐波控制——确定性时间轴拖轨滑块（0.00s–7.60s，实时显示如 `F152 / 456` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及谐波阶数 `k` 选择器（`3`、`4`、`5`、`7` 花瓣，同步更新本轮数学运算与公式显示）；（6）手势触发 Web Audio 粉笔与圆规微响开关（「Chalk & Tick SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成柔和带通滤波粉笔沙沙描迹感与花瓣顶点处的细腻黄铜圆规滴答，并于 `Q.E.D. □` 落定时发出清脆双响（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.6s 456 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 典藏象牙白玻璃面板（`bg-[#FCFBF8]/96 backdrop-blur-2xl border border-[#141414]/14 rounded-2xl p-4 shadow-2xl text-[#141414]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 利落展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深炭墨学术代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [THEOREM_TAG]、[THEOREM_TITLE]、[SIDENOTE_LABEL]、[BRAND]、谐波阶数 `k`、典藏色板、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 学术定理证明与傅里叶本轮组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 谐波玫瑰线证明揭示模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 学术方程证明揭示动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」定理钴蓝（`#1E40AF`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#12141A]/97 backdrop-blur-2xl border-l border-[#DBEAFE]/20 text-[#FCFBF8]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：220ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和典藏遮罩。

## 素材
- font：通过 `@fontsource/eb-garamond`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 EB Garamond（400/500/600/700 + 斜体）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Compass 与 BookOpen 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 典藏教科书象牙纸、编号定理框、参数数学公式、严格旋转傅里叶本轮圆环与矢量、定理钴蓝几何玫瑰线、斜体页边旁注与 `Q.E.D. □` 锁屏。零外部教科书扫描图或高校标志。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血典藏教科书象牙白（#FCFBF8）100dvh 舞台必须将编号定理框与旋转傅里叶本轮玫瑰线图居中占据 >= 84% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白象牙纸或空白坐标系：从 `t = 0.00s` 首帧起，编号定理框（`THEOREM 1.4 · HARMONIC ORBIT`）、页边旁注、旋转傅里叶本轮矢量以及至少 58% 的锐利钴蓝几何玫瑰线必须已清晰呈现。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用真实高校名、真实教科书出版社或受版权保护的数学插图（禁止 MIT、Oxford、Springer、Bourbaki 标志），且严禁在任何位置显示公历日期或出版年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端上下排布清晰从容（悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/academic-equation-proof-reveal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
