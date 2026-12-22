> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 音乐生成器落地页

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建 [BRAND]，一个面向 [AUDIENCE]、定位为 [PRODUCT] 的虚构 AI 音乐概念产品。本站包含一个可用的静态音频试听演示，但并非实时云端生成后端。

- 目标受众：希望在剪辑之前先探索音乐方向的 [AUDIENCE]。
- 目标：试听四首内置原创曲目、切换风格/情绪、查看真实音频频谱分析仪，并对比积分套餐，同时明确不宣称进行了云端 AI 生成。
- 语气风格：兼具音乐专业素养与克制精准的表达；在每个控件旁清晰标注演示边界。

## 技术栈
- 框架：Vite + React + TypeScript
- 样式：Vanilla CSS
- 依赖库：vite (MIT)、react (MIT)、react-dom (MIT)、typescript (Apache-2.0)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 将 Vite 的 `base` 设为 `./`，将 `build.sourcemap` 设为 `false`。使用单一的 `src/content.ts` 集中管理所有可编辑内容，并在变量变更时完整重写其中数据。
  - 在 `src/styles.css` 中实现响应式组件与 CSS Token。通过上述 Fontsource 包本地打包字体，仅导入实际使用的字重。
  - 提供语义化原生控件及键盘/触控替代交互；实现带焦点管理的对话框，以及仅在本地运行的表单校验反馈。
  - 仅使用 Node 内置的 `fs` 模块实现 `scripts/make-demo-audio.mjs`：在 22050Hz 下合成原创 PCM16 单声道 WAV 文件，生成四段 16 秒无缝循环音轨，总大小低于 3MB。`npm run build` 必须执行 `node scripts/make-demo-audio.mjs && vite build`。禁止下载外部音频、引入音频包、使用采样、版权旋律或外部音乐。
  - 音频合成规范：使用确定性种子噪声、正弦波/三角波振荡器、带 95→42Hz 指数俯冲音高与衰减包络的底鼓、类高通滤波噪声踩镲、软削波贝斯以及原创 8 音符琶音音型。每段 16 秒循环为 120 BPM / 8 个 4 拍小节；每首曲目采用不同的音阶、鼓组节奏型与音色配置。首尾施加 10ms 淡入淡出并将峰值归一化至 <=0.75，避免削波失真。输出保存为 `public/audio/prism-pulse.wav`、`soft-current.wav`、`paper-steps.wav` 与 `low-orbit.wav`。在 `ASSETS.md` 中记录源码合成方式与原创归属说明。
  - 每个已挂载的播放器仅创建一个 `HTMLAudioElement`、一个 `AudioContext` 和一个 `MediaElementAudioSourceNode`。一次性连接 `source→AnalyserNode→GainNode→destination`；设置 `fftSize=1024`，`smoothingTimeConstant=0.8`。仅在用户交互手势之后恢复/播放音频；捕获并清晰展示错误。波形与频谱必须使用该节点输出的真实时域和频域数据，而非随机动画。暂停或页面隐藏时暂停 `requestAnimationFrame`，组件卸载时清理资源。

## 变量
- [BRAND] — 品牌名称（默认：「棱镜音坊」）。围绕该值重写所有相关标题、曲目、标签、alt 文本与确认提示。
- [AUDIENCE] — 目标受众（默认：「独立视频创作者」）。围绕该值重写所有相关标题、曲目、标签、alt 文本与确认提示。
- [PRODUCT] — 产品定位（默认：「一款音乐灵感草图本」）。围绕该值重写所有相关标题、曲目、标签、alt 文本与确认提示。
- [STARTER_PRICE] — 入门版价格（默认：「12」）。围绕该值重写所有相关标题、曲目、标签、alt 文本与确认提示。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/ai-music-generator-landing-page（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相近的篇幅、语气与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中保存在一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-music-generator-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
