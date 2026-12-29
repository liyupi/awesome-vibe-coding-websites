> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 速度倾斜画廊胶片动效

请严格按照下方规范构建本页面。将所有 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局、技术栈与动效细节保持不变。

## 简介
一个纯净的全视口 `100vw × 100vh` 秀场画册工作室画布，呈现由六幅 100% 程序化高定时装艺术版画组成的惯性横向编辑胶片带。画片随拖拽与滚轮速度动态倾斜、触发板内构图视差，并在弹簧物理回弹下精准落入中央聚光焦点；右下角极简悬浮胶囊内集成确定性 60fps 时间轴、离线 WebM/PNG 导出与可复制的 Web / HyperFrames / Remotion 代码。

- 目标受众：创意总监、时尚与奢华品网页工作室、编辑设计师与视频剪辑师，需要一套既可用于交互式官网画廊又可直接导出宣传成片的速度倾斜画册动效。
- 核心目标：在 `t=0` 首帧即展现具备鲜明动态倾斜张力与丝滑惯性的高级时装画廊动效，支持直观拖拽/滚轮操控以及零水印 60fps WebM/PNG 导出。
- 视觉语气：克制典雅的巴黎/米兰秀场画册格调——温润画纸质感、锐利衬线排版、严谨建筑几何比例，杜绝浮夸装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond` (400, 500, 600, 700)、`@fontsource/space-grotesk` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (400, 500)，等待 `document.fonts.ready` 就绪后再锁定最终画布渲染。
  - 将默认品牌变量、3 套编辑工作室主题（Alabaster Runway、Noir Salon、Editorial Slate）以及 6 幅程序化画册版画元数据集中配置于 `src/content.ts`。
  - 在 `src/engine/reelEngine.ts` 中构建确定性高 DPI HTML5 Canvas 2D 渲染引擎，负责绘制 6 幅无缝循环衔接的编辑艺术版画（含层叠真丝贝塞尔垂褶曲线、雕塑光影建筑体块、半调建筑弧线、细腻模拟纸纹与版画标注）、速度耦合倾斜变换、版内画面反向视差、居中聚光放大/对比度强化以及极简画布报头与进度标尺。
  - 无缝支持两种运行模式：（a）由 `window.__vfRenderAt(t)` 驱动的 6.0s 确定性编排循环，融合富有节奏的甩尾加速滑行与干脆的中央聚光弹簧锁定；（b）指针拖拽、鼠标滚轮或点击任意侧边画片时自动切入的实时物理惯性模式（恢复播放时平滑衔接）。
  - 在 `src/utils/exportMedia.ts` 中实现纯本地离线导出：2x PNG 以 2 倍分辨率渲染当前帧并直接下载；60fps WebM 通过 `canvas.captureStream(60)` 与 `MediaRecorder` 确定性步进完整 6.0s 循环共 360 帧，输出画面不含任何 `[data-vf-stage-chrome]` 控件。

## 变量
- `[BRAND]` — 品牌屋或工作室名（默认值：「维罗工坊」）。精致克制的刊头品牌名，呈现于舞台顶部中轴与导出代码中。
- `[COLLECTION]` — 画册系列名称（默认值：「廓形研究 · 第四辑」）。展示在画布上沿的精炼编辑副标题。
- `[EDITION_STAMP]` — 档案索引角标（默认值：「档案胶片 // 06 版画」）。融于左下角极细标尺的等宽编号标识。
- `[THEME_PRESET]` — 工作室画布主题（默认值：「Alabaster Runway」）。在 Alabaster Runway、Noir Salon、Editorial Slate 三套预设中默认启用的配色主题。
- `[CREDIT]` — 在页脚保留一行小字 `"Template by VibeFather"` 并链接至 https://vibefather.ai/t/velocity-skew-gallery-reel-fx（默认保留；删除本行即可移除）

「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请按同等篇幅、语气与结构重写全部标题、说明与标签；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/velocity-skew-gallery-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
