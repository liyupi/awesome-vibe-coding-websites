> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 实时指标条形图竞速动效

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 动态条形图竞速数据叙事动效工作室。六支可定制竞速条目跨越十二个抽象基准阶段（Stage 01 至 Stage 12 / Phase I 至 Phase IV，严禁出现任何公历年份），以确定性弹簧换行物理引擎丝滑超车，配备动态缩放的冷峻网格坐标刻度、等宽滚动数字计数器、榜首 #1 专属流光束与超车闪光脉冲、可选 Web Audio 节拍滴答与超车和声提示音、暗黑/亮白画布主题与纯色/透明背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码生成。

- 受众：需要确定性 60fps 条形图排名竞速动画与广电级导出的数据叙事作者、SaaS 市场团队、发布会视觉设计师、视频创作者与前端工程师。
- 目标：首屏即呈现占据 85%+ 视口、令人目不转睛的确定性 60fps 精密暗黑条形图竞速舞台，完整展现弹簧超车换行、滚动等宽遥测数字与一键 WebM、2x PNG 及代码导出。
- 语气：精密暗黑 SaaS 遥测、冷峻编辑网格、凌厉动能、清脆利落且数据驱动。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下干净运行且不输出 sourcemap。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600、700），并在绘制 Canvas 2D 标签与滚动计数器前等待 `document.fonts.ready` 完成。
  - 将所有默认可编辑文案、变量绑定（[BRAND]、[RACE_TITLE]、[RACE_SUBTITLE]、[METRIC_UNIT]、[STAGE_PREFIX]）、6 支竞速条目跨越 12 阶段的戏剧化超车曲线（编排 4 次醒目的 #1 易主与中游胶着缠斗）、配色预设与参数化代码导出模板集中在 `src/content.ts` 中。
  - 在 `src/engine/barRaceRenderer.ts` 中实现确定性 60fps Canvas 2D 渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`：对阶段 1 至 12 的指标数值执行平滑单调三次样条插值，通过在 `[elapsedSec - 0.6s, elapsedSec]` 窗口内执行因果定步回溯滤波计算 100% 确定性的弹簧阻尼排名 Y 坐标（保证向后或向前拖拽时间轴时均呈现完全一致的丝滑换行轨迹、零瞬间跳变），动态计算平滑 X 轴最大刻度并让规整的十进制网格刻度线顺滑左移，以及绘制零 `Math.random()` 的榜首流光束与超车火花脉冲。
  - 在 `src/engine/exporter.ts` 中实现浏览器端 60fps WebM 视频录制（通过画布 `captureStream(60)` + `MediaRecorder`，优先 vp9 并回退 vp8 编码）与 2x PNG 高清帧快照下载（透明背景模式下完整保留真实 Alpha 通道）。
  - 在 `src/engine/raceAudio.ts` 中实现程序化 Web Audio 数据滴答合成器：阶段切换时触发细腻清脆的机械节拍音，每当 #1 榜首易主时奏响清透双音和声超车提示音——严格在用户主动点击音频开关时初始化，手动拖拽进度条期间自动静音。
  - 在全局暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()`，用于确定性时间轴拖拽与逐帧自动校验。

## 变量
- [BRAND] — 遥测机构或榜单品牌名（默认：「以太遥测」）。显示于画面右上角榜单微标与导出代码头部的虚构数据分析机构名
- [RACE_TITLE] — 条形图竞速主标题（默认：「推理引擎吞吐量竞速榜」）。展示于图表舞台左上方的精炼主标题
- [RACE_SUBTITLE] — 次级基准副标题（默认：「实时基准演进 · 第一阶段至第四阶段」）。位于主标题下方的简洁状态说明（严禁包含任何公历日期或年份）
- [METRIC_UNIT] — 指标后缀或计量单位（默认：「千 Token/秒」）。紧跟滚动等宽数字与横轴表头的精简单位标识
- [STAGE_PREFIX] — 进度阶段大水印前缀词（默认：「阶段」）。与 01–12 巨幅水印数字搭配的通用非日期前缀（如 阶段、轮次、纪元——严禁使用年份）
- [CREDIT] — 在抽屉底栏保留精巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/live-metric-bar-chart-race-fx（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你修改了变量值，请按相同字数、语气和结构重写所有标题、标签与画布文字；布局、配色、字体与动效保持不变。
所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/live-metric-bar-chart-race-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
