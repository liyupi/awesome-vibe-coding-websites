> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动能发布倒计时动效工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 直播与发布会动能倒计时开场动效工作室。拥有巨型窄体等宽倒计时数字、双层反向旋转径向能量扫掠环、战术十字网格遥测线框、实时毫秒进度条、Web Audio 律动张力脉冲与归零低频下潜爆发、震撼清脆的冲击波揭晓 [LAUNCH_HEADLINE]、纯黑/透明背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码导出。

- 受众：需要确定性 60fps 倒计时开场与透明叠加层导出的直播制片人、新品发布会视觉导演、电竞转播动态设计师与前端工程师。
- 目标：首屏即呈现占据 85%+ 视口、极具张力的确定性 60fps 黑曜赛场倒计时序列，并以震撼冲击波揭晓主标题，同时提供一键 WebM、2x PNG 与代码导出。
- 语气：战术电竞转播风格、锐利凌厉、高能律动、强电压感且精密工程化。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下干净运行且不输出 sourcemap。
  - 在 `src/main.tsx` 中引入 `@fontsource/barlow-condensed`（600、700、800）、`@fontsource/space-grotesk`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在绘制 Canvas 2D 数字与主标题前等待 `document.fonts.ready` 完成。
  - 将所有默认可编辑文案、变量绑定（[BRAND]、[EVENT_LABEL]、[LAUNCH_HEADLINE]、[LAUNCH_SUBTITLE]、[COUNTDOWN_START]）、战术配色预设与代码导出模板统一放在 `src/content.ts` 中。
  - 在 `src/engine/countdownRenderer.ts` 中实现确定性 60fps 渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`，使用带种子的 Mulberry32 伪随机数生成器计算冲击波光屑轨迹（渲染循环内严禁使用 `Math.random()`）。
  - 在 `src/engine/exporter.ts` 中实现浏览器端 60fps WebM 录制（通过离屏/舞台画布 `captureStream(60)` + `MediaRecorder`，优先 vp9 并回退 vp8）与 2x PNG 高清帧下载（透明背景模式下完整保留 Alpha 通道）。
  - 在 `src/engine/countdownAudio.ts` 中实现程序化 Web Audio 律动张力合成器：整秒切换时触发清脆机械脉冲音与低频敲击，最后两秒音高张力递增，归零瞬间触发电影级低频下潜与滤波冲击波爆裂音——严格在用户主动点击开启后初始化。
  - 在全局暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()`，用于确定性时间轴拖拽与逐帧自动校验。

## 变量
- [BRAND] — 转播机构或工作室呼号（默认：「矢域赛场」）。显示在四角战术准星微标与导出代码头部的虚构工作室或赛事主办方名称
- [EVENT_LABEL] — 顶部遥测任务或舞台标签（默认：「发布信号传输 · 主舞台 01」）。倒计时表盘上方简短的战术标题栏（不含公历日期或年份）
- [LAUNCH_HEADLINE] — 倒计时归零冲击波揭晓主标题（默认：「零号轨道」）。归零冲击波爆发后揭晓的 1–3 个强视觉大标题词组
- [LAUNCH_SUBTITLE] — 主标题下方的发布副标（默认：「新一代遥测引擎已上线」）。紧随主标题出现的单行精炼状态播报
- [COUNTDOWN_START] — 默认倒计时起始秒数（默认：「5」）。冲击波揭晓前的整数倒计时秒数（3、5 或 10）
- [CREDIT] — 在抽屉底栏保留精巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/kinetic-launch-countdown-timer-fx（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你修改了变量值，请按相同字数、语气和结构重写所有标题、标签与画布文字；布局、配色、字体与动效保持不变。
所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-launch-countdown-timer-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
