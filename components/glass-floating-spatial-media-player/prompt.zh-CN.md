> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态玻璃悬浮空间媒体播放器

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中悬浮于均匀纯色深邃黑曜石画布（#060911）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚折射感液态玻璃迷你空间音频播放器，拥有极细 1px 镜面菲涅耳边缘高光、本地 Canvas/SVG 实时生成的程序化极光渐变专辑封面、驱动 3 首可选虚构氛围/Lo-Fi 曲目的真实 Web Audio API 复音和弦进行合成引擎（未静音状态下点击播放即可真正发出温润悦耳的实时音乐）、接入真实 `AnalyserNode` 的动态频谱柱均衡器、可指针丝滑拖拽的玻璃进度条（配等宽时间码），以及优雅内嵌于卡片底部的可展开迷你曲目队列抽屉。静音开关、玻璃光学参数 Controls 弹层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，外层容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造折射感空间玻璃音频微件的设计工程师、创意前端开发者与音视频产品团队。
- 核心目标：在纯黑曜石舞台中央聚焦呈现一枚标志性的液态玻璃空间媒体播放器，让菲涅耳边缘高光、程序化极光封面、真实可听的 Web Audio 氛围和弦、跃动频谱柱、丝滑拖拽进度条与内嵌播放队列浑然一体。
- 整体调性：通透发光、空间悬浮感、午夜黑曜石质感、温润声学氛围与精密折射玻璃极简主义。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 采用清晰模块化目录：`src/content.ts`、`src/types/player.ts`、`src/lib/ambientSynth.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/ProceduralCoverArt.tsx`、`src/components/FrequencyEqualizer.tsx`、`src/components/GlassScrubber.tsx`、`src/components/GlassSpatialMediaPlayer.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#060911`，严禁出现覆盖视口边缘的大面积径向渐变、漫反射光斑或彩色暗角！所有极光流彩均严格收敛在程序化专辑封面与紧贴卡片轮廓的局部玻璃折射高光内。
  - 在 `src/lib/ambientSynth.ts` 中构建真实悦耳、零外部音频文件的 Web Audio API 氛围/Lo-Fi 和弦进行合成引擎：支持 3 首风格迥异的虚构曲目（1：「[TRACK_ONE_TITLE]」— [TRACK_ONE_ARTIST]，72 BPM 温润梦幻铺底和弦 Fmaj9 → Em7 → Dm9 → Cmaj9；2：「钴蓝雨夜」— 凯伦·漂流，68 BPM 慵懒电钢 Lo-Fi 和弦 Am9 → Fmaj7 → Dm9 → E7sus4；3：「轨道漫游」— 托娃·林，64 BPM 空灵清澈合成器铺底 Dmaj9 → Bm11 → Gmaj9 → A6）。将微失谐三角波/正弦波复音和弦与轻柔钟琴分解琶音接入柔和低通滤波器（1.6 kHz–2.4 kHz）、轻盈立体声延迟反馈回路、主增益节点（实时响应静音开关）以及真实 `AnalyserNode`（`fftSize: 64`）以驱动动态频谱均衡器。严格在用户点击播放、切歌或选曲等手势回调内初始化/恢复 `AudioContext`。
  - 在 `src/components/ProceduralCoverArt.tsx` 中用内联 HTML5 `<canvas>`（或分层动态程序化 SVG）为 3 首曲目各自渲染独有极光流丝专辑封面（青蓝/靛蓝、紫罗兰/玫瑰、翡翠/青碧），播放时 60fps 柔和流动，暂停时轻盈呼吸，边缘配 1px 内镜面倒角。
  - 在 `src/components/FrequencyEqualizer.tsx` 中渲染 18 根细长圆角极光频谱柱：未静音播放时实时采样 Web Audio `AnalyserNode` FFT 频段能量（静音播放状态下优雅回退至丝滑谐波律动以保持视觉鲜活，暂停时收束为雕塑感低矮静息柱形）。
  - 在 `src/components/GlassScrubber.tsx` 中实现真实指针捕获拖拽（`onPointerDown`/`Move`/`Up`）与键盘快进/快退（`ArrowLeft`/`ArrowRight`），在折射玻璃槽中渲染极光渐变进度条与 12px 镜面发光玻璃珠滑块，实时更新 JetBrains Mono 等宽已播/总时长（默认停留在 `01:14 / 03:20` 使首屏立现发光进度与玻璃珠质感）。
  - 在 `GlassSpatialMediaPlayer.tsx` 底部优雅嵌套可平滑展开/折叠的迷你曲目队列抽屉（由队列图标或「[QUEUE_LABEL] · 3 首曲目」细线栏触发），列出全部 3 首曲目并附迷你程序化色块缩略图、BPM 标签、时长、当前播放微频谱指示及一键切歌。
  - 确保 `GlassSpatialMediaPlayer.tsx` 及其子组件/合成器与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构空间音频工作室（默认：「光域声学」）。展示于页面标题与导出 TSX 文件头的虚构音频品牌名。
- [TRACK_ONE_TITLE] — 默认主打曲目名（默认：「玻璃夜曲」）。首屏默认展示的虚构氛围曲目标题。
- [TRACK_ONE_ARTIST] — 默认主打音乐人名（默认：「玛拉·索利斯」）。显示在曲目标题下方的虚构氛围音乐人姓名。
- [AUDIO_BADGE] — 空间音频规格微徽章（默认：「SPATIAL · 48kHz」）。显示在封面旁的紧凑等宽音质标签。
- [QUEUE_LABEL] — 迷你队列抽屉标题（默认：「待播队列」）。播放器底部可展开队列栏的简短标签。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/glass-floating-spatial-media-player（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
