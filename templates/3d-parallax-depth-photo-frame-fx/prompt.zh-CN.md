> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 视差景深画框动效工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 2.5D 多平面视差景深画框动效工作室。在美术馆画框式景深视口内绘制六层纯程序化 Z 轴建筑与地平线景片，支持缓慢电影级推拉运镜、前景结构对编辑级排版的真实景深遮挡、体积雾气与金色散景光尘、Web Audio 合成环境音、透明/纯黑背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码导出。

- 受众：需要无水印 60fps 视差标题画框与可导出动效代码的动态设计师、时尚画册艺术指导、创意前端工程师与视频创作者。
- 目标：首屏即呈现占据 85%+ 视口、令人沉浸的确定性 60fps 2.5D 视差电影画框，并具备丝滑的实时参数定制与浏览器本地 WebM、PNG 和代码导出能力。
- 语气：美术馆电影编辑感、沉静克制、富于空间氛围与雕塑张力，同时保持工程级的精准利落。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源在任意子目录下正常解析且不暴露 sourcemap。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（400、500、600、400-italic）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在绘制 Canvas 2D 排版前等待 `document.fonts.ready` 就绪。
  - 将所有默认文案、品牌变量、场景调色预设、运镜编排与代码导出模板集中放在 `src/content.ts` 中，确保替换 [BRAND]、[EYEBROW]、[HEADLINE]、[SUBTITLE] 与 [SCENE_PRESET] 时舞台画面与导出代码同步更新。
  - 在 `src/engine/parallaxRenderer.ts` 中实现确定性多平面渲染器，导出 `renderAt(ctx, width, height, tNorm, state)`，采用带种子的 Mulberry32 伪随机数生成器（渲染循环内严禁调用 `Math.random()`）与预烘焙离屏胶片颗粒贴图，确保稳定锁死 60fps。
  - 在 `src/engine/exporter.ts` 中实现浏览器本地导出工具：支持 60fps WebM 视频录制（通过离屏画布确定性步进配合 `captureStream` + `MediaRecorder`，优先 vp9 并回退 vp8）与 2x 高清 PNG 静帧下载（开启透明背景模式时保留 Alpha 透明通道）。
  - 在 `src/engine/ambientAudio.ts` 中使用原生 Web Audio API 振荡器、立体声微失谐、低通滤波扫频与柔和延迟反馈实现原创程序化环境音垫合成器，严格在用户点击开启后初始化。
  - 在全局暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(t)`、`setPlaying(bool)` 与 `getState()` 方法，便于确定性拖拽预览与逐帧校验。

## 变量
- [BRAND] — 工作室或出版机构名称（默认：「溯光画廊」）。显示在画框内侧极细版记与导出代码头部的虚构编辑机构或创意工作室名称
- [EYEBROW] — 画框图录眉标（默认：「秋日建筑志 · 卷四」）。主标题上方简短的图录编号眉标（不含公历年份或日期）
- [HEADLINE] — 悬浮 3D 主标题（默认：「地平线研究」）。置于 Z 轴景深序列中段的 1–3 个富有雕塑感的大标题词组
- [SUBTITLE] — 主标题下方副题说明（默认：「五重空间景片间的建筑微光」）。随标题平面轻柔漂移的单行精炼副标题
- [SCENE_PRESET] — 默认大气配色预设（默认：「暮蓝柱廊」）。可选值：Twilight Colonnade（暮蓝柱廊）、Crimson Monolith（绯红巨石）、Silver Observatory（银霜观星台）
- [CREDIT] — 在抽屉底栏保留精巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-parallax-depth-photo-frame-fx（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你修改了变量值，请按相同字数、语气和结构重写所有标题、标签与画布文字；布局、配色、字体与动效保持不变。
所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-parallax-depth-photo-frame-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
