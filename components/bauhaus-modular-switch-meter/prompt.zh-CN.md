> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 包豪斯模块化开关与电平表

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖调制图纸象牙画布（#F5F2EA）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚锋利 0px 直角的包豪斯功能主义模块化音频/信号开关板卡片，以醒目的 2px 炭黑（#111111）结构分割线划分网格，并配以 6px 实心黑色偏置版画阴影。卡片内置三路原色机械拨杆通道——猩红（#D62828）配圆形几何拨帽（[CH_A_LABEL]，默认开启 ON）、钴蓝（#1D4ED8）配方形几何拨帽（[CH_B_LABEL]，默认开启 ON）与赭黄（#EAB308）配等边三角形几何拨帽（[CH_C_LABEL]，默认关闭 OFF），实时联动下方 60fps 16 段几何信号输出电平表，附带峰值保持指示块、实时 dBFS 读数、主增益微调选择器（-6 dB / 0 dB / +3 dB）与清脆的手势解锁 Web Audio 机械卡扣声效。静音开关、Controls 参数弹层（信号波形模式、电平表衰减特性、重置）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：打造包豪斯质感触控组件、模块化面板与表现力交互 UI 的设计工程师、Web 音频开发者与创意技术团队。
- 核心目标：在纯粹的 `#F5F2EA` 制图纸画布中央交付一枚辨识度极高的包豪斯几何开关板与信号电平表，拨动红/蓝/黄圆方三角三原色拨杆时，下方实时分段几何输出表即刻响应并伴随干脆机械音频反馈。
- 整体调性：包豪斯几何功能主义、锋利 0px 印刷级精准、克制三原色秩序与干脆模拟继电器触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）与 `@fontsource/ibm-plex-mono`（400, 500, 600）；零外部 CDN 请求。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/switchboard.ts`、`src/lib/mechanicalAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/GeometricLever.tsx`、`src/components/SegmentedMeter.tsx`、`src/components/BauhausModularSwitchMeter.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F5F2EA`，严禁出现覆盖视口边缘的大面积径向渐变、触边纸张噪点或暗角。
  - 严格以 0px 圆角构建包豪斯开关板的所有卡片外框、通道滑槽、电平段与操作键，辅以清晰 2px 实线 `#111111` 边框与内部网格分割线，以及 6px 6px 0 `#111111` 硬边几何偏置阴影，零柔焦阴影。
  - 在 `src/components/GeometricLever.tsx` 中实现 3 路模块化竖向拨杆通道：CH-01 猩红（`#D62828`）配纯圆形几何拨帽、CH-02 钴蓝（`#1D4ED8`）配锋利方形几何拨帽、CH-03 赭黄（`#EAB308`）配 SVG 等边三角形拨帽。初始加载默认 CH-01 与 CH-02 开启（ON）、CH-03 关闭（OFF），开屏即见实时电平律动并留出醒目赭黄拨杆待用户拨动。
  - 每个 `GeometricLever` 必须使用原生 `<button type='button' role='switch' aria-checked={...}>`，触控热区 ≥44px，沿 2px 边框竖向导槽以 180ms `cubic-bezier(0.22, 1, 0.36, 1)` 干脆滑位，配高饱和原色状态块、校准 dB 增益贡献读数与完整键盘 Space/Enter 无障碍支持。
  - 在 `src/components/SegmentedMeter.tsx` 中构建 16 段锋利 0px 水平几何电平条，由流畅 60fps `requestAnimationFrame` 谐波信号发生器驱动，其瞬时能量、谐波调制与峰值保持方块实时反映当前开启通道组合（CH-01 低频脉冲权重 0.38、CH-02 中频扫频权重 0.34、CH-03 瞬态脉冲权重 0.28）并乘以主增益微调（-6 dB / 0 dB / +3 dB）与静音旁路状态；当全部通道关闭或静音时，电平表干净回落至 0 段（-inf dBFS）。
  - 在底部电平表控制带内置交互式主增益微调按钮（-6 dB、0 dB、+3 dB）与快捷「全开 ALL」/「静音 MUTE」锋利方形触发键，一键即可测试满刻度猩红峰值跳动。
  - 在 `src/lib/mechanicalAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：合成干脆机械拨片卡扣声（14ms 高通滤波瞬态咔嗒声 + 音高区分的阻尼继电器轻叩：开启 420Hz、关闭 290Hz，增益切换配清脆 680Hz 细嘀声）。
  - 确保 `BauhausModularSwitchMeter.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构音频实验室名（默认：「构形声学」）。用于页面标题与导出 TSX 注释头的虚构包豪斯声学工坊名称。
- [UNIT_TITLE] — 开关板模块代号（默认：「信号矩阵 04」）。展示在包豪斯顶栏左侧单元格的大写几何模块标题。
- [UNIT_SUBTITLE] — 模块副标题（默认：「模块化母线路由器」）。紧贴模块标题下方的简明等宽副标签。
- [CH_A_LABEL] — 猩红圆帽通道标签（默认：「次低频」）。通道 01（猩红圆形拨杆）的 1–2 词简短信号标签。
- [CH_B_LABEL] — 钴蓝方帽通道标签（默认：「共振峰」）。通道 02（钴蓝方形拨杆）的 1–2 词简短信号标签。
- [CH_C_LABEL] — 赭黄三角帽通道标签（默认：「瞬态脉冲」）。通道 03（赭黄三角形拨杆）的 1–2 词简短信号标签。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/bauhaus-modular-switch-meter（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/bauhaus-modular-switch-meter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
