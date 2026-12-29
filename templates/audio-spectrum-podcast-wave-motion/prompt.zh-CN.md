> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 播客声谱波纹 60fps 动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜（#040507）60fps 确定性动效模块，呈现发光多谐波声学丝带、72 条同心径向节拍均衡器、确定性高光漂浮微粒，以及一体化极简播客字幕胶囊，适用于播客预告片段、创作者口播切片与音频发布短片。首屏加载时仅展示居中实时循环的 60fps 动效画布与右下角一枚折叠态半透明微型操作胶囊；悬浮玻璃态「控制 / 导出」弹层与右侧滑出多引擎代码抽屉均严格按需展开。

- 受众：播客制作人、音频创作者、独立音乐人、创始人内容团队，以及打造暗黑风格社交声波图与广播级音频片段的动效开发者。
- 目标：提供首屏即刻吸睛的全出血 60fps 声学动效画布，加载即无缝循环播放，在按需弹层内实时编辑文案与画幅比例（16:9、9:16、1:1、Alpha 透明通道），支持手势触发的 Web Audio 合成氛围音效预览，并离线导出确定性 60fps WebM、2x 高清 PNG 及零 CDN 依赖的 HyperFrames、Remotion 与 React Motion 代码。
- 语气：录音室级质感、静谧氛围感、催眠般丝滑、极简且声学精准——纯粹暗黑影院工艺，零视觉噪点。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 以及 `build: { sourcemap: false, target: 'es2020' }`，确保 `dist/` 可直接作为纯静态资源以相对路径运行。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 绑定字体族。
  - 将源码模块化拆分为 18 个职责清晰的 TypeScript/TSX 文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/motion.ts`、`src/engine/prng.ts`、`src/engine/acoustics.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/ribbonLayer.ts`、`src/engine/layers/equalizerLayer.ts`、`src/engine/layers/particlesLayer.ts`、`src/engine/layers/captionLayer.ts`、`src/audio/synthBed.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/MotionStageCanvas.tsx`、`src/components/FloatingActionPill.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性 60fps 帧时钟（默认 480 帧 = 8.0s 无缝周期循环，采用归一化相位 `theta = 2 * Math.PI * (frame / totalFrames)`），保证每一条谐波丝带、径向均衡柱、微粒轨迹与字幕高亮都在第 0 帧完美首尾衔接，在实时播放、2x PNG 快照、Alpha 透明通道合成与 60fps WebM 录制之间达到 100% 逐帧一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[EPISODE_TAG]、[SPEAKER_NAME]、[CAPTION_LINE_1]、[CAPTION_LINE_2]）、4 套黑曜微光配色预设、画幅尺寸预设（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080 透明）以及导出文件名前缀规则。

## 变量
- [BRAND] — 播客品牌或音频工作室名称（默认：「夜频声场 FM」）。展示在极简播客字幕胶囊顶部并用作导出文件名前缀的虚构短品牌名。
- [EPISODE_TAG] — 极简单集编号与主题标签（默认：「EP 42 · 声学系统」）。紧随品牌名展示在悬浮字幕胶囊内的精炼元数据徽章。
- [SPEAKER_NAME] — 主播或嘉宾署名（默认：「林默言」）。以克制排版呈现在播客字幕胶囊内的虚构发言人姓名。
- [CAPTION_LINE_1] — 开场口播字幕句（0s–4s）（默认：「好的声音设计会在房间彻底安静之前隐入空气。」）。与前半程语调节奏逐词发光高亮同步的第一句口播文案。
- [CAPTION_LINE_2] — 谐波高潮口播字幕句（4s–8s）（默认：「每一道泛音都在替人类停顿承载重量。」）。在 8 秒循环后半程平滑淡入衔接的第二句口播文案。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 署名链接指向 https://vibefather.ai/t/audio-spectrum-podcast-wave-motion（默认：保留；删除此行可移除；注意本纯舞台动效模块按下方禁忌要求无页脚且界面不渲染任何署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、文案与标签，保持相近字数、语气与结构不变；布局、配色、排版与动效规范严格按本文执行。
请将全部文案、配置项与预设集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/audio-spectrum-podcast-wave-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
