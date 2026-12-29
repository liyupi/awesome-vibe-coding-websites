> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 磁力粒子文字变形动效

请严格按照以下规范构建本页面。将 [VARIABLES] 替换为你自己的值；其余设计、布局与动效细节保持不变。

## 简介
一个零多余装饰的深曜石黑工作室舞台，实时渲染 20,000 颗 WebGL2 发光微粒，凝聚成锐利的可定制主标题，并在一组短语之间以流畅的旋涡变形自然切换，同时对鼠标实时移动产生磁力排斥反馈；完整支持确定性 60fps 的 window.__vfRenderAt(t) 逐帧播放、本地离线 WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 代码。

- 目标受众：前端工程师、AI 与开发者工具创始人、创意技术专家以及动效设计师，适用于生产级官网首屏或产品发布视频中的高辨识度交互粒子标题模块。
- 目标：交付一款极其锐利现代的 20,000 粒子排版动效作品——在 t=0 首帧即清晰成型并泛起微光，实时响应光标物理斥力，且可无痛导出至网页工程或视频工作流。
- 气质：锋利、工程感、充满动能的暗黑旗舰 SaaS 精密质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保任意子路径静态托管正常且不输出 source maps。
  - 直接在 src/main.tsx 中引入自托管字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)，并在采样字形目标点前等待 document.fonts.ready。
  - 将默认品牌文案、短语序列、配色预设与物理参数统一收拢在 src/content.ts 中，每次参数改动都能即时重新采样粒子目标点并同步更新代码抽屉中的示例源码。
  - 在离屏 2D 画布上为每个短语精确采样 20,000 个确定性粒子目标坐标（采用分层边缘加权采样，确保即使带有高密辉光时字形轮廓依然锐利），并在字形外缘叠加约 6% 的克制环境微火花；按 Morton/Hilbert 或水平带序对目标点做空间排序，使变形过渡如波浪般平滑推进、不产生杂乱团聚。
  - 使用 WebGL2 实例化/点精灵顶点与片元着色器渲染 20,000 颗粒子，搭配柔和中心发光径向圆片（gl.BLEND ONE, ONE_MINUS_SRC_ALPHA / 叠加辉光）并开启 preserveDrawingBuffer: true；当 WebGL 不可用时自动降级为 Canvas 2D 渲染。
  - 挂载 window.__vfRenderAt = (t: number) => void，针对 8.0s 无缝循环中的任意时间戳 t 精确解析计算粒子位置、旋涡变形弧线及对角光束扫描强度，并立即同步绘制到画布。
  - 直接基于画布提供本地离线导出：通过 canvas.toBlob('image/png') 导出清晰 2x 分辨率 PNG 静帧，通过 canvas.captureStream(60) + MediaRecorder 确定性步进完整一个循环周期导出无水印 60fps WebM 视频。

## 变量
- [BRAND] — 底部精微等宽信息中展示的虚构品牌或引擎标识（默认值：「矢量引擎」）。简短精练的工作室或引擎名。
- [PHRASE_SEQUENCE] — 2–5 个用于轮换变形的简短主标题词组，以逗号分隔（默认值：「精密制造, 极速响应, 自主演进, 清晰架构」）。每个词组保持精炼，以获得最佳几何可读性。
- [SUB_CAPTION] — 粒子主标题下方克制的等宽技术副说明（默认值：「20,000 粒子场 · 磁力变形」）。简短的技术参数说明。
- [PRIMARY_GLOW] — 主发光电光高亮色（默认值：「#38BDF8」）。用于点亮活跃粒子核心与光束扫描波的高亮主色。
- [SECONDARY_GLOW] — 辅助层次纵深强调色（默认值：「#6366F1」）。用于旋涡变形尾迹与边缘微光的深电靛蓝或紫色。
- [CREDIT] — 在页脚或抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/magnetic-particle-text-morph-fx（默认值：yes；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与画面文案，同时保持布局、配色、字体与动效不变。
将所有文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/magnetic-particle-text-morph-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
