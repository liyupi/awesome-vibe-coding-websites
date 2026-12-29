> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 粗野瑞士动感分词标题撞击动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血纯黑曜石画布（`#08080A`）60fps 确定性动效模块，呈现高能量粗野瑞士风格的动感分词标题撞击效果。锋利的细线网格分割、精密四角套准十字准星以及高电压酸性酸橙（`#C8FF00`）与信号朱红（`#FF3B30`）高光色块，在 7.2 秒无缝循环中托举四段极具冲击力的双词标题节拍（[BEAT_1]「BUILD FASTER」、[BEAT_2]「ZERO BOILERPLATE」、[BEAT_3]「60FPS CRAFT」、[BEAT_4]「SHIP GLOBAL」）。关键开场规范：第 1 节拍（「BUILD FASTER」）在 `t = 0.00s` 至 `t = 1.40s` 开场即已完全清晰、居中、无裁切地稳稳呈现，使首帧直接拥有成品瑞士发布海报般的强视觉冲击力，随后通过整词垂直遮罩弹性切变、微镜头撞击震动、手势触发的 Web Audio 低音重击声效以及 `window.__vfSeek(t)` 确定性时间轴衔接后续节拍。首屏加载时仅展示占据 80% 以上视觉焦点的实时循环 60fps 排版舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：创业公司创始人、产品发布营销团队、设计工程师、创意总监以及打造高冲击力粗野排版预告片、发布会片头与社交短片的开发者工具团队。
- 目标：从第 0 帧起即刻呈现高清晰度、强冲击力的 60fps 粗野风格动感分词标题撞击动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、实时 4 节拍自定义标题编辑、精选发布预设、带静音开关的手势触发 Web Audio 低音重击声效、时间轴拖轨与倍速控制、真实离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：粗野直给、锐利锋芒、瑞士工程秩序、动感十足且极具爆发力——纯黑曜石底布被手术刀般的网格细线、酸性酸橙与信号朱红色块以及厚重无衬线撞击字体精准切割。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/archivo-black (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/archivo-black/400.css`；`@fontsource/space-grotesk/500.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示字体、正文字体与等宽字体变量。在首次 Canvas 2D 绘制前显式等待 `document.fonts.ready`，确保第 0 帧 Archivo Black 锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/kineticSlam.ts`、`src/engine/easing.ts`、`src/engine/timeline.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/gridFrameLayer.ts`、`src/engine/layers/headlineSlamLayer.ts`、`src/engine/layers/impactFxLayer.ts`、`src/audio/bassThumpSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/KineticStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderKineticSlamFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.2)` 驱动（432 帧 = 7.2s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.2` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[BEAT_1]、[BEAT_2]、[BEAT_3]、[BEAT_4]）、配对瑞士眉标标签（`01 // VELOCITY`、`02 // CLEAN CORE`、`03 // DETERMINISTIC`、`04 // LAUNCH READY`）、3 套精选预设（「发布宣言」、「开发工具首发」、「设计系统揭幕」）、4 套粗野风配色方案、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 印在瑞士版式左上角套准栏的虚构工作室或产品名称（默认：「伏特网格工坊」）。以大写 JetBrains Mono 呈现并用作导出 WebM/PNG 文件名前缀的简短虚构品牌名。
- [BEAT_1] — 开场首屏分光大字标题（两个空格分隔的精炼短词）（默认：「BUILD FASTER」）。在 `t = 0.00s` 即以全清晰度震撼呈现，第二词稳稳锁入标志性酸性酸橙高光色块。
- [BEAT_2] — 第二节拍动感撞击标题（两个空格分隔的精炼短词）（默认：「ZERO BOILERPLATE」）。在第 2 节拍猛烈切入，第一词配高对比信号朱红色块高亮。
- [BEAT_3] — 第三节拍动感撞击标题（两个空格分隔的精炼短词）（默认：「60FPS CRAFT」）。在第 3 节拍切入，配酸性酸橙高亮块与粗野风格错位线框重影。
- [BEAT_4] — 压轴收尾动感撞击标题（两个空格分隔的精炼短词）（默认：「SHIP GLOBAL」）。以酸橙与朱红双色动感点缀收尾 7.2s 完整循环。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-split-word-headline-slam-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写四段节拍短语、眉标与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-split-word-headline-slam-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
