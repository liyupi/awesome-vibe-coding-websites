> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 赛博朋克神经遥测胶囊

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深碳黑画布（#07080D）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚利落的 45° 切角赛博朋克战术 HUD 状态与神经遥测胶囊，外框以电光青（#00F0FF）与信号品红（#FF2A85）矢量斜切描边及边角瞄准刻度勾勒。组件内置实时 60fps 高清 HTML5 Canvas 双踪波形示波器、三个可交互集群节点选择按钮（`CORE-01`、`EDGE-04`、`VAULT`，各自对应独特波形特征与遥测参数：延迟、以 [PRIMARY_UNIT] 计量的神经通量与温度读数）、一枚可将遥测强度、谐波频率与青红告警光谱瞬间拉升的触感「OVERCLOCK」超频开关，以及克制的手势解锁 Web Audio 战术 HUD 提示音。静音开关、Controls 参数弹层（示波器波形模式、信号增益倍率、重置）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：打造未来感状态胶囊、实时遥测微件与赛博战术控制台的前端工程师、AI 工具团队与暗黑模式 UI 设计师。
- 核心目标：在纯粹的 `#07080D` 深碳黑舞台中央交付一枚锋利 45° 切角赛博朋克神经遥测 HUD，让 60fps 双踪 Canvas 示波、节点切换与超频模式响应瞬间拉满沉浸临场感。
- 整体调性：高对比度暗夜赛博朋克、战术级 HUD 精准秩序、利落等宽遥测排版与克制电光青/品红能量感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/chakra-petch`（500, 600, 700）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 请求。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/telemetry.ts`、`src/lib/hudAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/DualTraceScope.tsx`、`src/components/CyberpunkNeuralTelemetryPill.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#07080D`，严禁出现覆盖视口边缘的大面积背景网格、径向光晕团块、触边扫描线或暗角！所有霓虹辉光必须严格约束在居中 HUD 胶囊内部或紧贴框体。
  - 使用精准 45° 切角造型雕琢遥测胶囊外壳（CSS `clip-path: polygon(...)` 在左上与右下切出 18px 45° 斜角、右上与左下切出 10px 斜角），并叠加绝对定位 SVG 矢量外框描边，确保 1px 电光青/信号品红边线严丝合缝贴合每一处 45° 切角。
  - 在 `src/components/DualTraceScope.tsx` 中基于 `ResizeObserver` 驱动高 DPI（按 `window.devicePixelRatio` 缩放）HTML5 `<canvas>`，以丝滑 60fps `requestAnimationFrame` 循环绘制：精细内部示波网格细线、微弱纵向扫描刻度与双路同步波形——主载波轨迹（电光青 `#00F0FF`，开启 Overclock 后跃迁为炽烈品红 `#FF2A85`）配精致叠加辉光，以及副相位谐波轨迹（信号品红 `#FF2A85`，开启 Overclock 后切换为赛博琥珀 `#FACC15`）。每个节点（`CORE-01`、`EDGE-04`、`VAULT`）驱动截然不同的数学谐波形态。
  - 在 `src/content.ts` 中编写 3 组真实感虚构遥测节点档案：`CORE-01`（主算力节点，常规 1.8 ms / 86.4 [PRIMARY_UNIT] / 41°C，超频 0.9 ms / 148.2 [PRIMARY_UNIT] / 69°C）、`EDGE-04`（边缘接入网，常规 4.2 ms / 62.1 [PRIMARY_UNIT] / 37°C，超频 2.1 ms / 114.6 [PRIMARY_UNIT] / 61°C）与 `VAULT`（加密金库节点，常规 2.7 ms / 44.8 [PRIMARY_UNIT] / 34°C，超频 1.4 ms / 89.5 [PRIMARY_UNIT] / 56°C）。初始加载默认选中 `CORE-01` 且 Overclock 处于关闭状态。
  - 为 HUD 顶栏醒目的切角「OVERCLOCK」超频开关绑定完整联动：开启后边框高亮、瞄准刻度辉光、热力负载条告警态、示波器频率振幅与实时遥测数字同步平滑插值跃升。
  - 在 `src/lib/hudAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：节点切换发出干脆双频数字提示音（880Hz -> 1320Hz，45ms）；开启 Overclock 发出上扬谐波充能音（320Hz -> 960Hz 滤波锯齿/正弦波，120ms）；关闭 Overclock 发出下行冷却脉冲（740Hz -> 280Hz，95ms）。
  - 确保 `CyberpunkNeuralTelemetryPill.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键导出干净独立且具备完整键盘无障碍支持的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构赛博系统品牌名（默认：「星隼中继」）。用于页面标题与导出 TSX 注释头的虚构算力中继品牌。
- [HUD_TITLE] — 遥测胶囊主标题（默认：「神经链路遥测」）。展示在切角胶囊左上角的大写几何 HUD 标题。
- [SYSTEM_CODE] — 集群状态编码（默认：「NODE-BUS // 同步中」）。紧邻标题的紧凑等宽状态标签。
- [PRIMARY_UNIT] — 通量遥测单位（默认：「GT/s」）。显示在神经通量实时数值旁的计量单位。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/cyberpunk-neural-telemetry-pill（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/cyberpunk-neural-telemetry-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
