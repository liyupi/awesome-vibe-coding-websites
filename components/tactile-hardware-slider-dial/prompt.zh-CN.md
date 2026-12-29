> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感工业硬件旋钮与线性推子组件

请严格按照以下规范构建该独立 UI 组件页面。使用你自己的内容替换方括号中的 [VARIABLES]，其余所有视觉、布局、交互与技术细节均保持不变。

## 简介
为 [BRAND]（[CHANNEL_LABEL]）打造的纯舞台独立工业硬件 UI 组件，居中陈列在纯净均一的深邃黑曜石画布（#080A0D）上，四周零常驻顶部导航栏、零侧边栏、零营销文案段落、零页脚。机身将一颗精加工阳极氧化铝旋转编码器旋钮（[ROTARY_LABEL]，支持鼠标拖拽、Shift 微调、滚轮调节与键盘方向键，配备 29 颗精密刻度环形 LED 灯珠与随旋转角度联动的锥形金属高光）与一枚精密线性段落推子（[FADER_LABEL]，带校准频率刻度、5 档磁吸阻尼停驻点与 12 段峰值遥测 LED 柱状表）融为一体，并内嵌凹槽 OLED 实时 dB/Hz 数值屏与用户交互触发的 Web Audio API 机械咔哒声（配静音开关）。页面首屏即默认激活在 [DEFAULT_LEVEL]%（约 68%）标称工作位，点亮温润琥珀与翡翠绿遥测指示；极简悬浮的「控制 | 代码」胶囊固定于外侧右下角 16px 内边距处，并由带有 `data-vf-stage-chrome` 属性的容器包裹。

- 目标受众：音频软件前端工程师、设计工程师、创意编程开发者以及打造工业硬件风格参数控件的 SaaS 团队，需要在 React + Tailwind 中获得独立可复用、支持无障碍操作的触感旋钮与线性段落推子。
- 核心目标：在纯黑曜石摄影棚舞台上以真实可复用的 UI 尺寸聚焦呈现一台博物馆级阳极氧化硬件参数控制单元，首屏即以约 68% 激活态点亮琥珀与翡翠绿遥测灯效，提供拖拽/滚轮/键盘操控、程序化合成机械咔哒声、材质外观切换以及一键复制独立 React TSX 代码。
- 气质与语气：精工铣削、深邃暗黑、触感扎实、精密校准——如同一台置于哑光黑石台面上的独立母带工作室参考级硬件模块。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），严禁任何外部 CDN 链接。
  - 将项目清晰拆分为模块化文件：`src/content.ts`、`src/types/hardware.ts`、`src/lib/scales.ts`、`src/lib/tactileAudio.ts`、`src/lib/finishes.ts`、`src/lib/codeExport.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useReducedMotion.ts`、`src/components/HardwareUnit.tsx`、`src/components/RotaryEncoderKnob.tsx`、`src/components/LinearDetentFader.tsx`、`src/components/OledTelemetryDisplay.tsx`、`src/components/PeakMeterStrip.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 和 `src/index.css`。
  - 将外侧右下角悬浮角标控制容器（包裹默认收起的「控制 | 代码」胶囊、控制浮层以及代码抽屉触发器）固定在 `fixed bottom-4 right-4`（16px 内边距），并且必须在该外层容器上严格添加 `data-vf-stage-chrome` 属性，以便自动缩略图与悬停预览视频拍摄时将其干净隐藏，同时在实时演示中保持 100% 可交互。
  - 在 `src/lib/scales.ts` 中实现校准音频数学曲线：将旋钮归一化数值（0..100，默认值 [DEFAULT_LEVEL]）平滑映射至 `-60.0 dB` 到 `+12.0 dB` 的增益曲线（68% 精准落在 `+4.2 dB` 附近，0% 显示 `'-inf dB'`）；将线性推子归一化数值（0..100，默认值 [DEFAULT_LEVEL]）映射至 `20 Hz` 到 `20,000 Hz` 的对数频率曲线（格式化为 `'2,840 Hz'` 或 `'12.4 kHz'`，68% 精准落在 `2,840 Hz` 附近）。
  - 在 `src/lib/tactileAudio.ts` 中使用纯程序化 Web Audio API 合成机械音效（零外部音频文件）：严格仅在用户直接交互事件中创建或恢复 `AudioContext`；旋钮步进切换时合成清脆轻柔的 14ms 带通金属编码器微响（1.8 kHz 噪声脉冲 + 920 Hz 衰减正弦瞬态）；线性推子经过 5 档磁吸停驻点（0%、25%、50%、68%、100%）时触发更沉稳的 20ms 阻尼机械咔哒声（420 Hz）；静音与复位时发出轻盈继电器拨动声。
  - 为 `RotaryEncoderKnob` 与 `LinearDetentFader` 提供完整的多模态精密操控：Pointer Capture 拖拽（平滑纵向位移并支持按住 Shift 键开启 4 倍微调精度）、悬停滚轮步进调节（非被动事件拦截默认滚动）、双击快速回弹至标称值（[DEFAULT_LEVEL]%），以及符合无障碍标准的 `role='slider'` 键盘操控（ArrowUp/ArrowRight、ArrowDown/ArrowLeft、PageUp/PageDown、Home、End）。
  - 在 `src/index.css` 中通过根节点 `[data-finish]` 属性统一绑定三套工作室外观材质（默认黑曜石 `#080A0D`、石墨钛灰 `#101318`、原生阳极银 `#ECEFF3`）的 CSS 变量，同时配置等宽数字 `tabular-nums` 规则、使用 `@media (hover: none), (pointer: coarse)` 在触屏设备上自动隐藏键盘快捷键提示芯片（`.kbd-hint`），并提供完整的 `@media (prefers-reduced-motion: reduce)` 降级策略。
  - 保持 `src/components/HardwareUnit.tsx`（含 `RotaryEncoderKnob`、`LinearDetentFader`、`OledTelemetryDisplay`、`PeakMeterStrip`、`scales`、`tactileAudio`）与 `StageCornerChrome` 100% 解耦，确保代码抽屉导出的是一份干净、即拷即用的独立 React 19 + Tailwind CSS 4 TSX 模块。

## 变量
- [BRAND] — 虚构音频硬件工作室品牌名（默认值：「隼声电声」）。精细丝印在机身顶部并写入 TSX 导出示例注释的短品牌名。
- [CHANNEL_LABEL] — 机身通道或母线编号（默认值：「CH-01 主母线」）。位于电源状态 LED 旁的紧凑技术通道标识。
- [ROTARY_LABEL] — 旋转编码器参数铭文（默认值：「模拟激励」）。刻蚀在阳极氧化铝旋钮下方的参数名称。
- [FADER_LABEL] — 线性推子参数铭文（默认值：「低通截止」）。刻蚀在精密段落推子下方的参数名称。
- [DEFAULT_LEVEL] — 初始激活百分比 0-100（默认值：「68」）。数值型初始工作位（建议 65–75 之间），确保环形 LED 与线性灯条首屏即清晰点亮。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/tactile-hardware-slider-dial 的细小 "Template by VibeFather" 链接（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请同步按相近字数、语气和结构改写每一处标题、标签与参数说明；布局、配色、字体与动效严格保持不变。
请将全部文案、参数标签和预设配置集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/tactile-hardware-slider-dial?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
