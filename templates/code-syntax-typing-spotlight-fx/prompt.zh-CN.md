> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 代码语法打字聚光灯动效

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余部分保持不变。

## 简介
一款纯工作室舞台呈现的 60fps 精密暗黑风格代码编辑器打字与代码行聚光灯动效工作台：极简深色 IDE 窗口在发光光标束引导下逐字键入可自定义语法高亮代码，随后平滑压暗周围代码行，以流光描边高光带与动态说明浮标精准聚焦核心代码段，配套纯 Web Audio 合成的机械轴敲击音效、透明/纯色背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及 Web / HyperFrames / Remotion 代码片段导出。

- 目标受众：开发者工具创始人、API 工程师、技术布道师与产品营销人员，用于制作高质感代码发布预告片与技术教程片头。
- 目标：在占据 85%+ 视口面积的舞台上呈现锐利、确定性的 60fps 暗黑代码打字与聚光灯动效画布，支持代码与标注文案实时编辑、逐帧拖拽预览、原生透明通道 WebM/PNG 导出、390px 移动端优雅适配且零外部请求。
- 视觉调性：精密暗黑 SaaS 极简美学——黑曜石纵深、精准校准的语法色彩层级、外科手术般锐利的 1px 细描边、电光青与靛蓝边缘光学泛光及克制细腻的微动效工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/jetbrains-mono (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态相对路径正常解析且不输出任何 source map。
  - 在 src/main.tsx 本地引入 @fontsource/jetbrains-mono（字重 400、500、600）、@fontsource/plus-jakarta-sans（字重 500、600、700）与 @fontsource/inter（字重 400、500、600），并等待 document.fonts.ready 就绪后再绘制首帧画布。
  - 将默认品牌名、文件名、可编辑 TypeScript 代码片段、聚光灯起止行号、标注标题、标注说明、精选主色预设、背景模式及画幅比例统一集中存放在 src/content.ts 中。
  - 在 src/engine/syntax.ts 中纯代码实现轻量级 TypeScript/JS 词法高亮器，无需第三方高亮库即可区分关键字、字符串、数字、函数调用、属性、注释与标点。
  - 在 src/engine/renderCodeSpotlightFx.ts 中构建确定性 HTML5 Canvas 2D 渲染引擎，暴露 renderAt(ctx, width, height, tSeconds, config)，确保 60fps 实时播放、时间轴拖拽、2x PNG 快照与 60fps WebM MediaRecorder 录制输出的每一帧像素完全一致。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成逼真的矮轴机械键盘敲击声（按字符索引确定性微调音高）、柔和的聚光灯锁定扫频声与克制的落位提示音，严格在用户首次交互后解锁音频。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码片段生成器。

## 变量
- [BRAND] — 开发者产品名称（默认：「隼翼边存」）。展示于编辑器状态芯片与默认导入语句中的虚构 SDK/运行时名称。
- [FILE_NAME] — 代码标签页文件名（默认：「stream-guard.ts」）。显示在极简深色编辑器顶部标签栏中的文件名。
- [SPOTLIGHT_RANGE] — 聚光灯高亮行范围（默认：「5-7」）。周围行压暗时保持高亮的 1 起始闭区间行号范围（如 '5-7'）。
- [CALLOUT_TITLE] — 聚光灯标注标题（默认：「零跳边缘核验」）。动态说明浮标胶囊内的简短粗体标题。
- [CALLOUT_SUBLINE] — 聚光灯标注说明（默认：「5ms 内完成加密校验并实时扇出。」）。显示在标注标题下方的单行精炼技术说明。
- [ACCENT_COLOR] — 主光束强调色 HEX（默认：「#38BDF8」）。用于发光光标束、聚光灯侧边光轨、贝塞尔连接线与标注徽章的霓虹强调色。
- [CREDIT] — 在抽屉页脚保留小字号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/code-syntax-typing-spotlight-fx（默认：yes；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按同等长度、语气与结构重写所有标题、段落、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、素材路径与链接按区块键名集中保存在单一内容文件中（例如 `src/content.ts`），便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/code-syntax-typing-spotlight-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
