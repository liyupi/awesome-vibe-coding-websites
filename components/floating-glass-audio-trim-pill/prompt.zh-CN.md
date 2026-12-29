> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 悬浮玻璃音频剪辑胶囊

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深邃黑曜石画布（#070A10）之上，全屏零常驻页头、零导航栏、零营销首屏文案、零侧边栏与零页脚。舞台中央呈现一枚精致的半透明折射玻璃音频片段剪辑胶囊，标题为「[CLIP_TITLE]」（「[BRAND] · [CLIP_META]」），内置 64 柱可交互声波波形（总长 8.0s）、支持指针拖拽的左右磁吸裁剪手柄，以冷翡翠至棱镜青渐变（#10B981 -> #22D3EE）点亮选中片段，默认预置裁剪区间「01.2s – 06.0s · 4.8s」；配备「[PLAY_LABEL]」/暂停切换按钮，驱动发光竖直播放头在裁剪循环内顺滑扫过，同步播放轻柔的手势解锁 Web Audio 氛围和弦合成器（带静音开关）；提供利落的等宽起止/时长数字胶囊以及可交互的淡入（Fade In）与淡出（Fade Out）包络开关，在波形两端实时渲染斜向渐隐曲线并真实调制和弦音量包络。静音开关、Controls 参数弹层（波形预设切换、0.2s 磁吸对齐开关、重置裁剪区间 01.2s–06.0s）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造折射光学玻璃时间轴控件的音频产品设计师、AI 语音与播客工具开发者、视频剪辑前端工程师及 UI 工艺创作者。
- 核心目标：在纯粹的 #070A10 深邃黑曜石画布中央呈现一枚典藏级悬浮光学玻璃音频剪辑胶囊，让拖拽左右磁吸裁剪手柄、切换淡入/淡出包络与试听发光播放头扫过柔和氛围和弦的每一步都流畅精准、极具硬件触感。
- 整体调性：折射光学玻璃精密感、深邃黑曜石克制美学、翡翠青音频微光与精密机械磁吸触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/trimmer.ts`、`src/lib/ambientAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/WaveformRail.tsx`、`src/components/FloatingAudioTrimPill.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 #070A10！任何细腻的翡翠青折射玻璃辉光都必须严格裁切在圆角玻璃胶囊内部（`overflow-hidden`），绝不可溢出至外层视口边缘。
  - 在 `src/content.ts` 中定义 3 组富有乐句起伏感的确定性 64 柱振幅数组（振幅 0.14–0.98，模拟自然强弱与瞬态），对应 3 组可选音频片段预设（默认「玻璃地平线」、「脉冲琶音」、「雨幕磁带」），总时长 8.0s，初始激活裁剪区间 `startSec = 1.2`、`endSec = 6.0`（精确等宽读数「01.2s – 06.0s · 4.8s」），最小裁剪跨度 0.8s，默认同时开启淡入与淡出，使首屏即呈现雕琢感斜向渐隐包络。
  - 在 `src/components/WaveformRail.tsx` 中实现稳健的 Pointer Events 拖拽（`pointerdown` + `setPointerCapture` + `pointermove`，并支持左右手柄键盘方向键 0.2s 微调与 `role='slider'` 无障碍属性）：以精细水平中轴居中渲染 64 根圆角声波柱，选区外呈静谧灰蓝 #293548，选区内绽放翡翠青渐变（#10B981 -> #06B6D4 -> #67E8F9），靠近实时播放头的声波柱呈现柔和响应提亮。左右两端渲染磨砂光学玻璃磁吸手柄，配双道滚花微纹与棱镜青边缘高光，支持点击选区任意位置跳转播放头。
  - 支持拖拽裁剪选区主体顶栏整体左右平移 4.8s 窗口并保持时长不变，开启磁吸对齐时顺滑吸附至 0.2s 刻度，每次吸附触发轻柔的 Web Audio 微弱机械棘轮声。
  - 只要开启淡入或淡出开关，即在选中波形首尾 0.7s 区间叠加半透明翡翠青 SVG 斜向渐隐包络曲线。
  - 在 `src/lib/ambientAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：播放开启且未静音时，合成温润柔滑的多声部氛围和弦垫音（Fmaj9 和弦：F3、C4、E4、G4、A4，轻微失谐正弦与三角波经 1400Hz 柔和低通滤波器输入主 GainNode），包络随播放头在 `[startSec, endSec]` 内的位置实时调制——淡入开启时在前 0.7s 真实平滑起音，淡出开启时在末 0.7s 真实柔滑衰减，播放头抵达 `endSec` 后无缝循环回 `startSec`。同时提供 10ms 高通微弱棘轮点击音用于手柄吸附与开关轻点。
  - 确保 `FloatingAudioTrimPill.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构音频工作室名（默认：「溯光声工坊」）。用于页面标题、眉标与导出 TSX 文件头的虚构音频软件品牌名。
- [CLIP_TITLE] — 音频片段标题（默认：「玻璃地平线音轨」）。显示于悬浮玻璃胶囊左上角的简洁音轨名称。
- [CLIP_META] — 音频格式徽标（默认：「WAV · 24-BIT · 08.0s」）。紧凑等宽音频参数标识（严禁公历年份）。
- [PLAY_LABEL] — 播放试听按钮文案（默认：「试听裁剪」）。剪辑栏内播放/暂停循环试听按钮的标签文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/floating-glass-audio-trim-pill（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/floating-glass-audio-trim-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
