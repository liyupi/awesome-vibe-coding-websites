> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑板手绘食谱步骤片头

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血哑光石板黑板（`#1B211E`）60fps 确定性咖啡馆与美食博主教程片头动效，面向虚构咖啡烘焙工坊 [BRAND]（「赤杨手冲馆」）。在 `t = 0.00s` 首帧，温馨手绘黑板构图即已丰富清晰、均衡可辨——绝非空白黑板——细腻手绘植物花环粉笔边框、粉白手写标题（`[TITLE_MAIN] · [SUB_METHOD]`，默认 `DAILY CRAFT · POUR OVER`，`#F4F2EA`）配鹅黄粉笔丝带（`#FDE68A`）、手冲滤杯简笔画上方袅袅升腾的咖啡热气，以及由弯曲粉笔箭头串联的三张清晰步骤卡片（`[STEP_1]`、`[STEP_2]`、`[STEP_3]`，默认 `Grind`、`Bloom`、`Pour`）全部就位。在经由 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，三张步骤卡片依次以颗粒粉笔高光点亮，灵动珊瑚红（`#FCA5A5`）与鹅黄（`#FDE68A`）粉笔勾选顺滑绘入方框，曲线步骤箭头沿流程跃动流转，轻柔热气持续攀升。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 黑板教程舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：精品咖啡烘焙商、美食与烘焙视频博主、独立咖啡馆主理人、食谱短片创作者及实操手作课程讲师。
- 目标：在 `t = 0.00s` 首帧即刻交付温馨清晰的 60fps 黑板手绘食谱步骤片头，支持 `window.__vfSeek(t)` 确定性逐帧定位、真实干粉笔颗粒笔触、手绘植物花环边框、动态步骤勾选、曲线指引箭头、袅袅咖啡热气、带静音开关的手势触发清脆粉笔轻叩 Web Audio 声效、实时自定义食谱标题与 3 步流程、3 套黑板色板、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部 CDN 的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：温暖手作精品咖啡馆氛围——哑光石板黑板粉尘、柔和鹅黄与珊瑚粉笔笔触、灵动手绘植物涂鸦与清晰教学节奏。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/caveat (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/caveat/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义手写体、无衬线体与等宽字体令牌。绘制 Canvas 2D 粉笔手写字前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧温暖手写字形清晰锐利。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/chalkboard.ts`、`src/engine/chalkBrush.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/slateBoardLayer.ts`、`src/engine/layers/chalkWreathLayer.ts`、`src/engine/layers/recipeHeaderLayer.ts`、`src/engine/layers/recipeStepsLayer.ts`、`src/engine/layers/steamWispLayer.ts`、`src/audio/chalkTapSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ChalkboardStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderChalkboardFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），在 `chalkBrush.ts` 中使用确定性种子多点干粉笔笔触算法，使植物花环枝叶、粉笔微抖纹理、步骤勾选路径、曲线箭头与周期上升热气均对 `window.__vfSeek(t)` 100% 确定性复现，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[SUB_METHOD]、[STEP_1]、[STEP_2]、[STEP_3]）、3 套咖啡馆食谱预设（Daily Craft · Pour Over、Matcha Whisk · Cold Bowl、Morning Crumb · Brioche）、3 套黑板色板（默认 Slate Cafe `#1B211E`/`#F4F2EA`/`#FDE68A`/`#FCA5A5`、Classic Forest Slate `#16241F`/`#F3F4EC`/`#FCD34D`/`#FDA4AF`、Charcoal Espresso Board `#1B1A1D`/`#F5F3EE`/`#FDBA74`/`#93C5FD`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 签写于顶部粉笔飘带内的虚构温馨咖啡馆或美食频道名（默认：「赤杨手冲馆」）。手绘于主标题上方并用作导出 WebM/PNG 文件名前缀的简短虚构咖啡馆、烘焙坊或食谱频道名称。
- [TITLE_MAIN] — 醒目粉笔手写片头主标题（默认：「DAILY CRAFT」）。以颗粒粉笔白书写的 2 个利落大写词汇。
- [SUB_METHOD] — 嵌于鹅黄粉笔丝带内的冲煮方式或菜式名称（默认：「POUR OVER」）。简短做法名称（视觉组合为 `DAILY CRAFT · POUR OVER`，零公历年份）。
- [STEP_1] — 第一张食谱步骤卡标题（默认：「Grind」）。第 01 步简洁动词（默认搭配说明 `18g medium-fine`）。
- [STEP_2] — 第二张食谱步骤卡标题（默认：「Bloom」）。第 02 步简洁动词（默认搭配说明 `40g · 35s swirl`）。
- [STEP_3] — 第三张食谱步骤卡标题（默认：「Pour」）。第 03 步简洁动词（默认搭配说明 `300g slow spiral`）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/chalkboard-recipe-step-intro（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标题、做法名称、三步卡片内容与预设，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 哑光石板黑板 `#1B211E` — 全出血 100dvh 经典墨绿石板教室与咖啡馆黑板底色，带细腻擦拭粉尘肌理
- 深黑板暗角边缘 `#121715` — 柔和外缘景深暗角与步骤卡片内凹底色对比
- 粉笔尘白 `#F4F2EA` — 主手写标题、手绘步骤卡框线、手冲滤杯涂鸦与袅袅热气线条
- 鹅黄粉彩 `#FDE68A` — 温暖鹅黄粉笔高光、当前激活步骤柔光、植物浆果圆点与做法徽章
- 珊瑚粉彩 `#FCA5A5` — 灵动珊瑚粉笔动态勾选、步骤编号（`01`、`02`、`03`）与手绘丝带点缀
- 鼠尾草叶粉绿 `#A7C4B5` — 框定黑板四角的手绘植物花环叶片与弯曲连接步骤箭头
- 柔和石板粉灰 `#94A39C` — 克重比例微说明、黑板擦粉雾薄晕与细腻粉笔辅助虚点
- 薄荷粉笔确认绿 `#34D399` — 激活胶囊状态高亮与代码抽屉复制确认色

### 字体
- 表现力手写粉笔主标题与步骤卡标题（`DAILY CRAFT · POUR OVER`）：Caveat (OFL)，字重 500/600/700
- 清晰步骤副说明、控制弹层与胶囊标签：Inter (OFL)，字重 400/500/600
- 冲煮比例徽章、帧数计与右侧滑出代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 哑光石板黑板（`#1B211E`）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端精致手绘植物粉笔花环框定约 88% 宽 × 84% 高黑板画幅；上半区并排呈现带袅袅热气的手冲滤杯简笔画与粉白+鹅黄主标题组合（`DAILY CRAFT · POUR OVER`），下半区以横向三栏清晰排布三张手绘步骤卡片（`01 Grind`、`02 Bloom`、`03 Pour`），其间以俏皮虚线弯曲粉笔箭头串联。9:16 与 390x844 竖屏移动端自然重构为温馨竖版咖啡馆黑板菜单（约 92% 宽 × 80% 高，悬浮胶囊上方预留 `>= 72px` 安全净空），将粉笔标题叠排于三张紧凑步骤卡之上并以向下弯箭头相连，步骤文字 `>= 13px` 且零横向溢出。右下角唯一折叠态悬浮胶囊距边缘 16px（高度 `<= 40px`）。
- 圆角：三张步骤卡采用 `14px` 略带手绘呼吸感的双粉笔线圆角；右下角悬浮操作胶囊采用 `999px` 全胶囊圆角；哑光石板控制/导出弹层采用 `14px` 圆角；输入框、预设与色板芯片采用 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 `renderChalkboardFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，数学周期闭合且在 60fps 热气与箭头流动之上叠合细腻 12fps 质感手绘粉笔微抖。
- 动效：关键第 0 帧即刻温暖呈现（0.00s–1.20s）：绝不允许空白黑板或空白步骤卡开场！在 `t = 0.00s` 首帧，完整手绘植物花环框、醒目 `DAILY CRAFT · POUR OVER` 粉笔主标、袅袅热气、全部三张图文步骤卡（`01 Grind`、`02 Bloom`、`03 Pour`，第 1 步已以鹅黄粉彩 `#FDE68A` 鲜活高亮）与弯曲粉笔箭头均已温暖绘就、清晰可读。
- 动效：三步顺序粉笔勾选与曲线箭头流转（0.40s–6.40s）：0.50s–1.20s 第 1 步（`Grind`）利落绘出珊瑚粉笔勾选（`#FCA5A5`）同时弯箭头跃动指向第 2 步；2.40s–3.10s 第 2 步（`Bloom`）以鹅黄高亮点亮并手绘勾选、弯箭头流向第 3 步；4.50s–5.30s 第 3 步（`Pour`）点亮并绘出双环粉笔终勾，伴随俏皮粉笔星芒闪烁。
- 动效：持续上升咖啡热气与花环轻摆（0.00s–8.00s）：三缕干粉笔热气按精确周期正弦谐波自手冲壶缓缓升腾，同时四角植物花环叶片轻柔呼吸摇曳。
- 动效：三步齐亮定格与无缝复位（6.40s–8.00s）：5.30s–6.90s 三张已勾步骤卡共同暖亮停留，随后柔和拂尘复位回 `t = 8.00s` 的第 0 帧第 1 步激活态（绝不擦除卡片或标题）。点击舞台立即推进至下一步；空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性定格于 `t = 5.60s`（三步均已完成勾选、热气与花环齐备），文字编辑、拖轨与导出保持完全可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 哑光石板黑板（`#1B211E`）配真实干粉笔擦拭粉尘肌理、鼠尾草与粉白手绘植物花环、手冲滤杯与热气涂鸦、三张手绘粉彩步骤卡配勾选与弯箭头，以及温暖 `Caveat` 手写排版。零外部黑板照片、笔刷 PNG 或商标。

## 页面与区块
### 黑板手绘食谱步骤片头 (`index.html`)
1. **全出血哑光石板黑板食谱舞台** — 视口在 100dvh 下直接展开为全出血哑光石板黑板舞台（`#1B211E`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与竖版咖啡馆黑板 390x844 移动端均居中占据 >= 84% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderChalkboardFrame(ctx, w, h, elapsedSec, config)`：（1）`slateBoardLayer.ts` 渲染哑光墨绿石板黑板（`#1B211E`）、确定性水平黑板擦粉雾与深黑板暗角（`#121715`，Alpha 导出模式下粉笔笔触外围严格转为 `alpha=0` 真透明）；（2）`chalkWreathLayer.ts` 在 `t = 0.00s` 即刻手绘鼠尾草粉绿（`#A7C4B5`）、粉笔白（`#F4F2EA`）与鹅黄浆果点（`#FDE68A`）构成的植物花环画框；（3）`recipeHeaderLayer.ts` 绘制顶部丝带内的 [BRAND]（「赤杨手冲馆」）、颗粒粉笔主标 [TITLE_MAIN]（`DAILY CRAFT`）、鹅黄做法徽章 [SUB_METHOD]（`POUR OVER`）以及手冲滤杯简笔画，零公历年份；（4）`recipeStepsLayer.ts` 绘制三张手绘框线步骤卡（`01 [STEP_1]` / `Grind`、`02 [STEP_2]` / `Bloom`、`03 [STEP_3]` / `Pour`），内置冲煮参数注记（`18g medium-fine`、`40g · 35s swirl`、`300g slow spiral`）、迷你粉笔插画（咖啡豆、手冲闷蒸水滴、螺旋注水杯）、动态珊瑚红粉笔勾选（`#FCA5A5`）及流转脉冲的曲线粉笔箭头；（5）`steamWispLayer.ts` 驱动持续升腾的干粉笔热气卷丝与俏皮星芒。点击舞台立即切换至下一步骤；空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 哑光石板黑板（`#1B211E`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 并占据 >= 84% 视觉焦点，1440x900 桌面端（横向三栏步骤流）与 390x844 竖屏移动端（温馨竖版咖啡菜单栈，说明文字 `>= 13px`，悬浮胶囊上方预留 `>= 72px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 8.0s 黑板步骤勾选、曲线箭头与咖啡热气循环，第 0 帧即温暖丰满，支持顺序高亮、点击推进步骤与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态石板粉笔胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯净呈现黑板作品，同时实时访客保持完全可交互。采用熏黑石板玻璃材质（`rgba(21,27,24,0.92)`、`backdrop-blur-xl`、`1px rgba(244,242,234,0.22)` 粉笔细边、粉白 `#F4F2EA` 字色），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化清脆粉笔轻叩与柔和瓷杯轻响开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮黑板食谱与时间轴弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以鹅黄粉彩（`#FDE68A`）配深黑板 `#121715` 墨字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 柔和卡位按压回弹（`scale 0.97`）配暖鹅黄粉笔聚焦环。
3. **按需食谱步骤、粉彩色板与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开温馨哑光石板玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭按钮、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明粉笔叠层便于视频剪辑）；（2）咖啡馆与美食预设——3 枚一键按钮（Daily Craft · Pour Over、Matcha Whisk · Cold Bowl、Morning Crumb · Brioche）；（3）实时食谱与 3 步编辑器——即时更新 60fps 黑板的 [TITLE_MAIN]、[SUB_METHOD]、[BRAND]、[STEP_1]、[STEP_2] 与 [STEP_3] 输入框，附快捷步骤跳转芯片（Step 1、Step 2、Step 3）；（4）黑板色板——3 套哑光板面主题（默认 `Slate Cafe` `#1B211E`/`#FDE68A`/`#FCA5A5`、`Classic Forest Slate` `#16241F`/`#FCD34D`/`#FDA4AF`、`Charcoal Espresso` `#1B1A1D`/`#FDBA74`/`#93C5FD`）；（5）时间轴、倍速与粉笔颗粒感——确定性时间轴拖轨滑块（0.00s–8.00s，实时显示如 `F140 / 480` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及粉尘与手绘微抖强度滑块；（6）手势触发 Web Audio 粉笔轻叩开关（「Chalk Tap SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成清脆干粉笔触板轻叩与柔和完成提示音并同步卡点每一步勾选（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 8.0s 480 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 哑光石板玻璃面板（`bg-[#161C19]/96 backdrop-blur-2xl border border-[#F4F2EA]/18 rounded-2xl p-4 shadow-2xl text-[#F4F2EA]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深邃哑光石板代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [TITLE_MAIN]、[SUB_METHOD]、[BRAND]、[STEP_1]、[STEP_2]、[STEP_3]、黑板色板、颗粒强度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 黑板手绘食谱片头组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 动态粉笔勾选与热气循环模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 黑板手绘食谱步骤片头，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」薄荷粉笔确认绿（`#34D399`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#121715]/97 backdrop-blur-2xl border-l border-[#F4F2EA]/16 text-[#F4F2EA]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和深石板遮罩。

## 素材
- font：通过 `@fontsource/caveat`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Caveat（500/600/700）、Inter（400/500/600）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Coffee 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 哑光石板黑板肌理、擦拭粉尘、手绘植物花环画框、手冲滤杯与步骤涂鸦、粉彩勾选、弯曲箭头与上升热气。零外部黑板照片或商标。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血哑光石板黑板（#1B211E）100dvh 舞台必须将粉笔花环、主标题与 3 张步骤卡居中占据 >= 84% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白黑板或隐藏步骤卡：在 `t = 0.00s` 首帧，手绘植物花环、醒目 `DAILY CRAFT · POUR OVER` 粉笔主标题、上升热气以及 3 张步骤卡（`Grind`、`Bloom`、`Pour`）与曲线箭头必须已然丰富清晰。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁引用真实连锁咖啡品牌、咖啡馆或食谱平台名，且严禁在前端任意位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端呈现温馨竖版黑板菜单构图（步骤说明 `>= 13px`、悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/chalkboard-recipe-step-intro · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
