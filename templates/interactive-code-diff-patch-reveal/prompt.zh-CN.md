> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式代码差异补丁揭示动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深黑曜石（`#070B12`）60fps 确定性开发者发布视频重构与性能升级代码差异动效模块，面向虚构基础架构工具 [BRAND]（「石英数据库」）。在 `t = 0.00s` 首帧，一块锐利冷峻的深色终端代码 Diff 面板即已居中占据 >= 84% 视觉焦点——绝非空白黑屏或隐没代码——配备简洁窗口顶栏与 [FILE_PATH]（默认 `src/query/hydrate.ts`）、清晰行号槽、以半透明绯红（`−` 着色）标示的慢速串行旧代码块、以发光翡翠绿（`+` 辉光）呈现的并行异步优化代码块，以及醒目的实时基准性能翻牌徽章（`[BEFORE_METRIC]` → `[AFTER_METRIC]`，默认 `280ms` → `14ms · 20x Faster`）。在 `window.__vfSeek(t)` 驱动的 7.0 秒确定性无缝循环中，一道利落青翠扫描高亮光束依次掠过旧代码块——在慢速阻塞瓶颈行上平滑划出绯红删除线——随即顺流点亮新版异步并行代码行并浮现微光勾选点，同时顶栏性能徽章以干脆的立体机械翻牌动效自绯红琥珀 `280ms` 翻转为璀璨翡翠绿 `14ms · 20x Faster`（在中段海报采样窗口稳稳锐利定格，而后柔顺回归第 0 帧）。首屏加载时仅展示实时 60fps 黑曜石代码差异舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：开发者工具创业团队、基础架构工程师、DevRel 技术视频创作者、开源项目维护者以及呈现重构与性能跃升的产品市场团队。
- 目标：在 `t = 0.00s` 首帧即刻呈现极其锐利可读的 60fps 深色终端代码差异重构演示，支持 `window.__vfSeek(t)` 确定性寻帧、瓶颈删除线与翡翠绿异步高光扫描、实时基准徽章翻牌（`280ms` → `14ms · 20x Faster`）、手势触发清脆键盘微响 Web Audio 开关、3 套真实工程重构预设、实时指标与补丁编辑、3 套深色终端色板、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：手术刀般精准的系统工程美学——深邃黑曜石玻璃、克制凌厉的绯红对比翡翠语法光晕、精准延迟遥测与零冗余装饰。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径干净部署为静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义等宽、展示体与无衬线字体令牌。绘制 Canvas 2D 语法高亮差异代码行前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧等宽字符精准对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/codeDiff.ts`、`src/engine/easing.ts`、`src/engine/syntaxTokenizer.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/obsidianBackdropLayer.ts`、`src/engine/layers/terminalFrameLayer.ts`、`src/engine/layers/diffLinesLayer.ts`、`src/engine/layers/benchmarkFlipLayer.ts`、`src/audio/keystrokeChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/CodeDiffStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderCodeDiffFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.0)` 驱动（420 帧 = 7.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），借助 `syntaxTokenizer.ts` 的纯语法分词、连续扫描光束进度、逐行旧代码删除线进度、逐行翡翠绿异步高光脉冲、延迟进度条骤缩与 3D 透视翻牌性能徽章（`280ms` → `14ms · 20x Faster`），实现 `window.__vfSeek(t)` 100% 像素级复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[FILE_PATH]、[BEFORE_METRIC]、[AFTER_METRIC]）、3 套真实工程重构预设（`Async Batch Hydrate · 280ms -> 14ms · 20x Faster`、`Zero-Copy Stream Parse · 190ms -> 9ms · 21x Faster`、`Indexed Graph Cache · 340ms -> 11ms · 30x Faster`）、3 套深色终端色板（默认 Obsidian Phosphor `#070B12`、Midnight Carbon `#0A0D14`、Deep Slate Terminal `#080E16`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于终端补丁顶栏的虚构开发者基础架构或运行时名（默认：「石英数据库」）。展示于补丁顶栏徽标并用作导出 WebM/PNG 文件名前缀的简短虚构开发工具名。
- [FILE_PATH] — 显示在终端差异标题栏中的重构源文件路径（默认：`src/query/hydrate.ts`）。真实利落的 TypeScript、Rust 或 Go 源文件路径。
- [BEFORE_METRIC] — 重构补丁前的慢速旧版延迟指标（默认：`280ms`）。翻牌前以绯红琥珀呈现的优化前延迟读数。
- [AFTER_METRIC] — 翡翠扫描完成后揭示的优化延迟与提速倍数（默认：`14ms · 20x Faster`）。异步补丁锁定后亮起的翡翠绿基准性能徽章（严禁包含公历年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-code-diff-patch-reveal（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有文件路径、延迟指标、工具名与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-code-diff-patch-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
