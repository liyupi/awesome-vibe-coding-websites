> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 超光速跃迁滚动动效

请严格按照下方规范构建本页面。将所有 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局、技术栈与动效细节保持不变。

## 简介
一个纯净的全视口 `100vw × 100vh` 工作室舞台，呈现可交互的 3D WebGL/Canvas 超光速星场与几何切角光隧道跃迁门户。画面可实时响应鼠标滚轮加速、指针视差倾斜与长按超频冲刺，并将锐利的主标题锁定于战术焦点，同时在紧凑的右下角胶囊中集成确定性 60fps 时间轴、本地离线 WebM/PNG 导出以及可复制的 Web / HyperFrames / Remotion 代码。

- 目标受众：创意开发者、动效设计师、电竞与游戏工作室、硬件发布团队，需要一套可直接部署于网页首屏与发布视频片头的 3D 跃迁标题动效。
- 核心目标：在 `t=0` 首帧即呈现清晰震撼的 3D 跃迁视觉状态，兼顾网页实时交互体验与确定性 60fps 视频资产导出。
- 视觉语气：锋利、高速、精准的战术电竞质感；未来感广播级工艺，零视觉冗余与廉价霓虹雾感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保任意子路径下静态托管均正常。
  - 在 `src/main.tsx` 中引入 `@fontsource/chakra-petch` (600, 700)、`@fontsource/inter` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (400, 500, 600)，并等待 `document.fonts.ready` 就绪后再锁定最终 Canvas 文本度量。
  - 将所有默认文案、变量映射、配色方案与隧道几何预设集中维护于 `src/content.ts`，修改 `[BRAND]`、`[HEADLINE]`、`[SUBLINE]`、`[SECTOR_TAG]` 后可同步更新实时舞台与生成的代码片段。
  - 在 `src/engine/warpEngine.ts` 中使用带固定种子的伪随机数生成器（Mulberry32）实现纯确定性 60fps 渲染器，确保 `renderFrame(ctx, width, height, tSeconds, config, interactionState)` 在 `[0, 6.0]` 任意时间戳 `t` 输出完全一致的画面，并在 `window` 上暴露 `window.__vfRenderAt = (t: number) => void`。
  - 采用统一的高 DPI HTML5 Canvas 2D（或配置 `preserveDrawingBuffer: true` 的 WebGL2 合成至 2D 导出画布，并提供高完成度 Canvas 2D 回退）在单次清晰管线中完成 3D 透视星场、切角隧道光门、到达冲击波环、色散边缘分离、战术瞄准标尺与主标题锁定的绘制，保证离线 2x PNG 与 60fps WebM 导出与实时舞台像素级一致。
  - 在 `src/utils/exportMedia.ts` 中实现纯本地离线导出：2x PNG 将当前时间戳 `t` 渲染至 2 倍分辨率离屏画布并下载无水印清晰静图；60fps WebM 通过 `canvas.captureStream(60)` 与 `MediaRecorder`（优先 `video/webm;codecs=vp9`，回退 `video/webm`）确定性步进完整 6.0s 循环（360 帧），导出画面不包含任何 `[data-vf-stage-chrome]` 界面元素。

## 变量
- `[BRAND]` — 工作室或产品名称（默认值：「零度隼」）。渲染在战术眉标与导出代码片段中的精炼品牌标识。
- `[HEADLINE]` — 主标题锁定文案（默认值：「超光速跃迁启动」）。锁定于跃迁门户核心焦点的短促冲击力主标题。
- `[SUBLINE]` — 技术副标题（默认值：「亚毫秒级遥测引擎」）。位于主标题下方的紧凑技术说明。
- `[SECTOR_TAG]` — HUD 遥测角标（默认值：「09 号扇区 // 9.4 马赫」）。绘制在画布角落瞄准标尺上的等宽状态标签。
- `[ACCENT_MODE]` — 默认配色预设（默认值：「战术赤红与青蓝」）。默认激活的配色方案，可在自定义抽屉中实时切换。
- `[CREDIT]` — 在页脚保留一行小字 `"Template by VibeFather"` 并链接至 https://vibefather.ai/t/3d-hyperdrive-warp-scroll-fx（默认保留；删除本行即可移除）

「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请按同等篇幅、语气与结构重写全部标题、说明与标签；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-hyperdrive-warp-scroll-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
