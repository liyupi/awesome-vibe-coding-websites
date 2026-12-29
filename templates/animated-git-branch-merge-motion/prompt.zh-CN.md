> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态 Git 分支合并动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃终端黑曜石画布（`#070B12`）60fps 确定性开发者工作流动效模块，生动演绎多分支发光 Git 提交图谱（`main`、[FEATURE_BRANCH]、[HOTFIX_BRANCH]）汇入主干并触发璀璨发布脉冲（[RELEASE_TAG]）的完整过程。在 `t = 0.00s` 首帧，整个核心提交有向无环图即已清晰构图、饱满明亮且层级分明——展示悬浮代码仓工作区面板（[BRAND]）、3 条发光三次贝塞尔分支轨道、8 枚带短 SHA 哈希与精炼虚构提交文案的节点、沿轨道疾驰的高亮数据脉冲包，以及已然就绪的实时 CI 状态胶囊，令首帧即具抓人质感与工程美感。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，CI 校验徽标利落翻转为翡翠绿（`checks 12/12`），两条分支沿平滑三次贝塞尔轨道优雅汇入 `main`，最终以绚丽的翡翠青径向冲击波锁定「[RELEASE_TAG]」发布标签（`v3.4.0 · Deployed`）并丝滑衔接回 `t = 0.00s`。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps Git 图谱舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：开发者工具创始人、DevRel 工程师、基础设施团队、开源维护者与技术产品营销人员，用于制作利落的 CI/CD 发布循环片头、更新日志动效与首屏视觉。
- 目标：在第 0 帧即刻交付锐利饱满的 60fps 多分支 Git 合并动效，支持 `window.__vfSeek(t)` 确定性寻帧、发光贝塞尔脉冲包、翡翠绿 CI 检查锁定（`checks 12/12`）、璀璨发布标签脉冲（`v3.4.0 · Deployed`）、带静音开关的手势触发柔和合成器脉冲音效、实时仓库/分支/版本编辑、3 套工程工作流预设、4 套深色终端配色、浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：终端精密感、清晰工程遥测美学、发光黑曜石极简主义——锐利矢量贝塞尔轨道与等宽提交哈希，在青蓝、紫罗兰、琥珀与翡翠发布光晕下层次分明。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 提交标签与 SHA 哈希前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧字形锐利。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/gitMerge.ts`、`src/engine/bezierMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/stageFrameLayer.ts`、`src/engine/layers/branchGraphLayer.ts`、`src/engine/layers/pulsePacketsLayer.ts`、`src/engine/layers/releaseBurstLayer.ts`、`src/audio/synthBlipSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/GitMergeStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderGitMergeFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保无头视频管线、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[FEATURE_BRANCH]、[HOTFIX_BRANCH]、[RELEASE_TAG]）、3 套精选工程工作流预设（Edge Cache Ship、Auth Token Hardening、Zero-Downtime Core）、4 套终端配色方案（默认 Obsidian Cyan、Emerald Matrix、Ultraviolet Neon、Amber Forge）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 展示于提交图谱顶栏的虚构代码仓库或开发平台名称（默认：「铁轨引擎」）。显示于终端顶栏胶囊（如 `forgerail/core-engine`）并用作导出 WebM/PNG 文件名前缀的简短虚构组织名。
- [FEATURE_BRANCH] — 绘制于紫罗兰贝塞尔上轨的特性分支引用路径（默认：「feat/edge-cache」）。展示于发光紫罗兰分支胶囊中的精炼 Git 分支名。
- [HOTFIX_BRANCH] — 绘制于琥珀贝塞尔下轨的热修复分支引用路径（默认：「fix/auth-token」）。展示于暖琥珀分支胶囊中的精炼 Git 分支名。
- [RELEASE_TAG] — 合并完成后触发的最终生产发布徽标文案（默认：「v3.4.0 · 已部署」）。在 `main` 轨道末尾伴随翡翠径向光爆揭示的版本号与部署状态字符串（严禁包含公历日期或年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/animated-git-branch-merge-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有分支标签、提交说明与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 深邃终端黑曜 `#070B12` — 包裹提交图谱舞台的全出血 100dvh 摄影棚纯暗底色
- 图谱视舱石板 `#0D131F` — 带有微弱顶部高光光泽的悬浮磨砂终端图谱容器表面
- 遥测凹槽炭黑 `#090E18` — 内部下沉式 CI 检查栏、提交胶囊凹槽及代码抽屉背景
- 技术网格细线 `#1D293D` — 勾勒终端视舱的 1px 利落描边、微细点阵坐标及未激活轨道线
- 主干轨道天青 `#38BDF8` — 核心 `main` 主干轨道、提交节点外环、活跃数据脉冲核心及控制激活强调色
- 特性分支紫罗兰 `#A78BFA` — 上方 [FEATURE_BRANCH] 三次贝塞尔轨道、提交节点及拖尾脉冲光晕
- 热修分支琥珀 `#FBBF24` — 下方 [HOTFIX_BRANCH] 三次贝塞尔轨道及翻绿前运行中 CI 指示色
- 部署翡翠确认绿 `#34D399` — 翡翠绿「checks 12/12」通过徽标、合并节点验证光环及璀璨 [RELEASE_TAG] 发布光爆
- 终端锐白主字 `#F8FAFC` — 主仓库标题、活跃提交哈希、发布徽标文字与明亮脉冲内核
- 静谧提交灰蓝 `#8B9BB4` — 提交短 SHA 哈希、精炼提交描述、流水线耗时遥测与次级标签

### 字体
- 仓库舞台标题与发布标签主胶囊：Space Grotesk (OFL)，字重 600/700
- 控制弹层标签、工作流预设与徽标：Inter (OFL)，字重 400/500/600
- 分支引用、提交 SHA、CI 校验胶囊与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 深邃终端黑曜（`#070B12`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端悬浮终端提交图谱居中占据约 86% 宽 × 78% 高，为三条水平贝塞尔分支轨（上方特性轨、中央 `main` 主干、下方热修轨）及右侧发布节点留足呼吸空间；9:16 与 390x844 竖屏移动端自动切换为专属纵向提交图谱方向（自上而下三条平行纵向分支轨优雅汇入底部发布脉冲卡，配 `>= 12px` 清晰分支/CI 胶囊，并在右下角悬浮胶囊上方预留 `>= 72px` 安全净空）。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：悬浮终端提交图谱外框采用 20px 精密圆角（移动端 16px）；分支引用标签（`main`、[FEATURE_BRANCH]、[HOTFIX_BRANCH]）、CI 状态胶囊（`checks 12/12`）、[RELEASE_TAG] 光爆徽标与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 16px 圆角；配色色块、输入框与代码标签页采用 10px 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 `renderGitMergeFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每条贝塞尔轨道弧线、行进脉冲包坐标、CI 检查翻绿、合并节点光环与发布冲击波 100% 逐像素可复现。
- 动效：关键第 0 帧即刻饱满登场（0.00s–0.80s）：绝不允许开场为空白暗黑终端！在 `t = 0.00s` 首帧，完整多分支 Git 图谱即以 100% 清晰度高亮呈现——展示仓库顶栏胶囊（`[BRAND] · pipeline/main`）、三条发光贝塞尔轨（`#38BDF8` 的 `main`、`#A78BFA` 的 `[FEATURE_BRANCH]`、`#FBBF24` 的 `[HOTFIX_BRANCH]`）、8 枚带短 SHA（`a4f9c2`、`b81e04`、`e32a7d`）与精炼虚构说明（`cache edge kv`、`harden jwt ttl`）的提交节点、已然行至贝塞尔中段且带彗尾的高亮脉冲包，以及正在推进中的实时 CI 校验胶囊（`checks 10/12` 顺滑攀升至 `12/12`）。
- 动效：CI 校验锁定翻绿（0.80s–2.50s）：高亮能量脉冲包沿特性与热修两条三次贝塞尔轨道丝滑穿行；每当脉冲掠过对应分支的 CI 检验节点，状态胶囊瞬间由旋转琥珀翻转为发光部署翡翠确认绿（`#34D399`），呈现利落勾选与等宽数字锁定（`checks 12/12 · 0.8s`），并荡开轻盈光环涟漪。
- 动效：贝塞尔优雅合并与发布标签光爆（2.50s–5.60s）：`t = 2.75s` 紫罗兰 [FEATURE_BRANCH] 汇流曲线顺滑点亮并归入 `main`，紧接着 `t = 3.55s` 琥珀 [HOTFIX_BRANCH] 汇流曲线汇入主干；`main` 轨道上双枚翡翠青合并提交环璀璨脉动，随后一枚加速高亮部署脉冲包直抵末端发布节点，于 `t = 4.25s` 激发双层径向冲击波与 18 道精细几何光屑，流畅定格发光「[RELEASE_TAG]」徽标（`v3.4.0 · Deployed`）。
- 动效：定格高光与无缝循环衔接（5.60s–8.00s）：5.60s–6.75s 期间已部署状态明亮停留，合并后的 `main` 主干泛起轻柔镜面边光呼吸；6.75s–8.00s 一道利落的水平扫描光带刷新各分支活跃脉冲包，无缝过渡回 `t = 0.00s` 的丰满初态且全程零空帧。遵循 `prefers-reduced-motion: reduce` 时确定性定格在标志性合并庆典帧（`t = 4.80s`，双分支完成归并、`checks 12/12` 翡翠绿亮起且 `[RELEASE_TAG]` 耀眼定格），同时拖轨、预设与导出保持完全可交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 深邃终端黑曜（`#070B12`）开发者提交图谱可视化：细微技术点阵坐标网格、带 1px 高光边框的磨砂暗黑终端视舱、叠加径向发光彗尾的多层三次贝塞尔分支轨道、精密双环发光提交节点、实时 CI 校验胶囊、清晰等宽 SHA 标签，以及伴随细碎粒子光屑的多环翡翠青径向发布冲击波。零外部照片、零位图、零第三方品牌标志。

## 页面与区块
### 动态 Git 分支合并动效舞台 (`index.html`)
1. **全出血深邃终端 60fps Git 分支合并图谱舞台** — 视口在 100dvh 下直接展开为全出血深邃终端黑曜舞台（`#070B12`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与专属 390x844 竖屏移动端均居中占据 >= 82% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderGitMergeFrame(ctx, w, h, elapsedSec, config)`：（1）`stageFrameLayer.ts` 绘制黑曜底布与柔和青绿径向棚灯氛围（Alpha 模式下干净剔除以实现 `alpha=0` 真透明）、精密技术微点阵坐标以及带 1px 技术网格细线（`#1D293D`）边框的悬浮图谱视舱（`#0D131F`），顶部极简条呈现 [BRAND]（`forgerail/core-engine`）、实时流水线遥测（`3 branches · 60fps`）与右上角动态状态芯片（自 `CI Running` 顺滑演进为 `checks 12/12` → `[RELEASE_TAG]`）；（2）`branchGraphLayer.ts` 计算并绘制多分支 Git 有向无环图——16:9/1:1 桌面端自左向右横向展开，9:16/390x844 移动端自适应为自上而下三条纵向泳道——囊括中央主干轨道天青（`#38BDF8`）、上方特性分支紫罗兰（`#A78BFA`）三次贝塞尔分支及合入弧线「[FEATURE_BRANCH]」、下方热修分支琥珀（`#FBBF24`）三次贝塞尔弧线「[HOTFIX_BRANCH]」，并配有清晰提交节点、JetBrains Mono 短哈希（`9c4e1a`、`4b2f08`、`d71a3c`）、精炼虚构提交说明（`edge kv cache`、`jwt key rotate`、`merge PR #418`）以及由琥珀干脆翻绿的 CI 校验胶囊「✓ checks 12/12」；（3）`pulsePacketsLayer.ts` 运用精确解析 De Casteljau 曲线求点与切线算法驱动带发光彗尾的高亮能量脉冲包沿贝塞尔曲线疾驰，抵达提交与合并节点时激发利落光环涟漪；（4）`releaseBurstLayer.ts` 渲染终章合入主干的部署高潮：双条汇流弧瞬间绽放翡翠青高亮，末端生产发布节点向外扩散双层同心冲击波与 18 道径向几何光屑，发光翡翠边沿的「[RELEASE_TAG]」（`v3.4.0 · Deployed`）徽标利落锁定居中，且绝不出现任何公历日期或年份。`t = 0.00s` 首帧即保持全套多分支图谱、提交 SHA、行进脉冲包与 CI 胶囊锐利丰满。点击舞台即可循环切换下一套工程工作流预设，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 深邃终端黑曜（`#070B12`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas 并占据 >= 82% 视觉焦点，1440x900 桌面端呈横向图谱、390x844 竖屏移动端呈专属纵向图谱（标签 `>= 12px`，胶囊上方预留 `>= 72px` 安全净空），全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 8.0s Git 分支合并与发布脉冲循环，第 0 帧即呈现丰满发光多分支图谱，囊括贝塞尔脉冲穿梭、翡翠 CI 锁定、优雅汇入主干、发布冲击波光爆、点击切预设及空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态终端玻璃胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性，令自动卡片缩略图与悬停视频录制干净隔离纯 Git 合并图谱舞台，同时保留实时访客完整交互能力。采用黑曜玻璃质感（`rgba(13,19,31,0.9)`、`backdrop-blur-xl`、`1px #1D293D` 描边），内含 5 枚利落 Lucide 控件（sm+ 桌面端图标 + 短文字，`< 480px` 移动端超紧凑纯图标带 `aria-label` 确保宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化柔和合成器脉冲与部署和弦音效，配 `Volume2`/`VolumeX` 状态指示）；（3）Controls 控制（展开悬浮控制与时间轴弹层）；（4）Export 导出（直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以主干轨道天青（`#38BDF8`）高亮点亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标排布且零横向溢出。
   动效：140ms 清脆触感按压回弹（`scale 0.97`）配天青聚焦微光。
3. **按需工作流预设、时间轴与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开磨砂终端玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭按钮、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明外舞台）；（2）精选工程工作流预设——3 枚一键切换按钮（Edge Cache Ship、Auth Token Hardening、Zero-Downtime Core），实时更新分支名、提交文案与发布标签；（3）实时仓库、分支与发布编辑器——即时更新 60fps 画布上的 [BRAND]、[FEATURE_BRANCH]、[HOTFIX_BRANCH] 与 [RELEASE_TAG] 输入框，附快捷阶段跳转芯片（Branches、CI Pass、Deploy Burst）；（4）终端配色方案——4 套暗黑开发者主题（默认 Obsidian Cyan、Emerald Matrix、Ultraviolet Neon、Amber Forge）；（5）播放与时间轴拖轨——确定性时间轴滑块（0.00s–8.00s，实时显示如 `F240 / 480` 帧号，直连 `window.__vfSeek`）与倍速滑块（0.5x–2.0x）；（6）手势触发 Web Audio 合成器脉冲开关（「Synth Blip SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成脉冲过节点的轻巧 FM 正弦滴声、CI 翻绿双音清脆提示及发布光爆时的温润大九和弦涌动（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 8.0s 480 帧循环，带进度提示并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 磨砂终端面板（`bg-[#0D131F]/96 backdrop-blur-2xl border border-[#1D293D] rounded-2xl p-4 shadow-2xl`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深色终端代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[FEATURE_BRANCH]、[HOTFIX_BRANCH]、[RELEASE_TAG]、配色方案、倍速及画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + SVG/Canvas Git 分支合并组件，内置确定性时间属性与 CI 通过光爆；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 多分支贝塞尔脉冲与发布爆发模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D Git 分支合并动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」部署翡翠确认绿（`#34D399`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#090E18]/96 backdrop-blur-2xl border-l border-[#1D293D]`，配备吸顶标签切换栏与独立滚动 JetBrains Mono 代码视口。
   动效：240ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和黑曜遮罩。

## 素材
- font：通过 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Space Grotesk（600/700）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、GitBranch 与 GitMerge 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 终端黑曜多分支 Git DAG、三次贝塞尔样条轨、发光脉冲包、CI 校验徽标及翡翠青发布冲击波光爆。零外部照片、零位图、零真实平台品牌标志。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血深邃终端黑曜（#070B12）100dvh 舞台必须将 Git 分支合并图谱居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 出现空白黑屏终端或空图谱开场：在 `t = 0.00s` 首帧，完整多分支 DAG（`main`、[FEATURE_BRANCH]、[HOTFIX_BRANCH]）、提交节点、发光脉冲包与实时 CI 校验胶囊必须已鲜明呈现且构图均衡。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用任何真实代码托管平台、商业品牌名、吉祥物或注册开发者产品名，且严禁在前端任意位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端采用利落纵向图谱排布（标签 `>= 12px`、悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/animated-git-branch-merge-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
