> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态玻璃音量与均衡器推子条

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深邃黑曜石画布（#060911）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚折射光学液态玻璃 5 段音频均衡器与主音量推子条（`60Hz`、`250Hz`、`1kHz`、`4kHz`、`16kHz` + `MASTER`），配备可拖拽半透明玻璃推子帽与锐利菲涅尔边缘镜面高光、发光翡翠青渐变填充柱（`#10B981` -> `#22D3EE`）、实时平滑 SVG 频响曲线视窗、4 枚触感声学预设胶囊（「棚录」「暖声」「人声」「超低」）以及真实 Web Audio 测试和弦合成器（串接 5 个实时 `BiquadFilterNode` 频段与主 `GainNode`，拖动任意推子均可实时听见音色变化，内置醒目试听开关与静音切换）。静音开关、Controls 参数弹层（和弦配音切换、菲涅尔高光增强、一键归零 0dB）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 构建折射液态玻璃控件与实时 Web Audio 界面的设计工程师、创意开发者、音频软件团队与 UI 工匠。
- 核心目标：在纯粹的 `#060911` 黑曜石舞台中央呈现一枚令人惊艳的光学液态玻璃 5 段均衡器与主音量控制台，让半透明折射推子帽、发光翡翠青柱、菲涅尔边缘高光、预设曲线与可听见的实时 Web Audio 滤波塑形如悬浮精密光学硬件般细腻真实。
- 整体调性：光学液态玻璃质感、深黑曜石影棚克制美学、发光翡翠青极光能量与精密声学触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/eq.ts`、`src/lib/eqAudioEngine.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/EqResponseCurve.tsx`、`src/components/GlassFaderChannel.tsx`、`src/components/LiquidGlassEqStrip.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 `#060911`！任何细腻的翡翠青极光内部折射辉光必须严格裁切在圆角玻璃控制台卡片内部（`overflow-hidden`），绝不可外溢至视口边缘，确保舞台外围 100% 为纯正 `#060911`。
  - 在 `src/content.ts` 中定义 5 个 EQ 频段（`60Hz` lowshelf、`250Hz` peaking、`1kHz` peaking、`4kHz` peaking、`16kHz` highshelf，范围 `-12dB` 至 `+12dB`）、主音量（`0%` 至 `100%`，默认 `78%`）以及 4 组声学预设：「棚录 Studio」（首屏默认激活：`[+2.5, +1.0, -0.5, +3.0, +4.0] dB`，首帧即具雕塑感曲线）、「暖声 Warm」（`[+6.5, +4.0, +0.5, -2.5, -3.5] dB`）、「人声 Vocal」（`[-3.5, -1.5, +4.5, +5.5, +2.0] dB`）、「超低 Sub」（`[+9.5, +3.5, -2.0, -1.0, +1.5] dB`）。
  - 在 `src/components/GlassFaderChannel.tsx` 中实现稳健流畅的 Pointer Events 拖拽（`pointerdown` + `setPointerCapture` + `pointermove`，并支持点击轨道直达与完整 `role='slider'` 键盘 `ArrowUp`/`ArrowDown`/`Home`/`End` 调节）：绘制凹嵌深色光学玻璃竖槽配精细 0dB 中线刻度、发光翡翠至青色渐变填充柱（`#10B981` -> `#06B6D4` -> `#67E8F9`）配克制内辉光，以及雕塑感半透明折射玻璃推子帽（顶部菲涅尔白色极细反光线、多层内部玻璃折光与精密中线槽指示）。
  - 在 5 条 EQ 推子槽正上方嵌入紧凑实时 SVG 谐波频响曲线视窗（`EqResponseCurve.tsx`），绘制平滑发光的 Catmull-Rom / 三次贝塞尔翡翠青频响曲线横跨 `60Hz–16kHz`，拖动任意频段或切换预设胶囊时瞬时形变，并在主音量推子旁配细长实时电平表。
  - 在 `src/lib/eqAudioEngine.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：合成饱满丝滑的复音测试和弦（温暖失谐锯齿波 + 三角波铺底组成丰润 Dmaj9 和弦：D3、A3、C#4、E4、F#4 经柔和低通润色），依次串接 5 级真实 `BiquadFilterNode`（`60Hz` lowshelf、`250Hz` peaking Q=1.1、`1000Hz` peaking Q=1.1、`4000Hz` peaking Q=1.1、`16000Hz` highshelf）进入平滑主 `GainNode` 与轻巧 `AnalyserNode` 驱动主输出实时 LED 电平柱。拖动任意频段或切换预设均以 `setTargetAtTime` 平滑斜坡更新滤波增益，让用户真切听见低频下潜、人声聚焦或高频空气感的即时变化且全程无爆音；卡片顶栏内置醒目「[AUDITION_LABEL]」/「停止试听」玻璃胶囊按钮并随静音开关干净闭音。
  - 为外层液态玻璃控制台机身打造真实折射光学纵深：多层半透明深蓝宝石玻璃底色（`rgba(15, 23, 42, 0.58)`）、1px 菲涅尔边缘边框配左上镜面高光渐变、严格裁切于外壳内的细腻翡翠/青色折射微光，以及等宽数字 `dB` 读数（`+3.0 dB`、`78%`）。
  - 确保 `LiquidGlassEqStrip.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构音频实验室名（默认：「维音光学」）。用于页面标题、控制台眉标与导出 TSX 文件头的虚构声学品牌名。
- [STRIP_TITLE] — 均衡器面板标题（默认：「液态玻璃均衡器」）。展示在玻璃控制台左上角的凝练硬件风格名称。
- [CHANNEL_TAG] — 信号规格徽章（默认：「5-BAND · 32-BIT」）。简洁等宽音频总线规格标识（严禁公历年份）。
- [AUDITION_LABEL] — 测试和弦按钮文案（默认：「试听和弦」）。位于面板顶栏用于开启实时 Web Audio 滤波和弦的切换按钮文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/liquid-glass-volume-eq-strip（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/liquid-glass-volume-eq-strip?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
