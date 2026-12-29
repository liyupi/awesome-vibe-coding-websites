> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端生物识别与密码键盘浮层

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个零外围装饰的独立 UI 组件展示舞台，在深邃哑光曜石黑画布（#0A0B0F）正中居中呈现 [BRAND] 移动端生物识别与 6 位密码键盘浮层。在雕塑感的烟熏深色玻璃卡片内，依次排布几何保险库状态球、[SHEET_TITLE] 提示标题、克制的等宽测试密码提示（[DEMO_PIN]）、6 枚动态圆点输入指示器，以及支持按压点定位径向波纹反馈的 3×4 圆形玻璃数字键盘，完整实现错误密码阻尼水平弹簧抖动、一键生物识别脉冲光环扫描验证（支持指纹或光学人脸图标切换）、璀璨翡翠绿（#10B981）解锁形变与程序化 Web Audio 玻璃轻触音效。全部演示触发控件、可复制 TSX 代码与可选署名链接均严格收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮 Controls & Code 胶囊内。

- 目标受众：打造触感安全验证浮层与精密密码微交互的金融科技设计工程师、安全产品团队与深色模式 UI 开发者。
- 目标：交付一款博物馆级、即开即可交互的曜石黑玻璃生物识别与 6 位 PIN 密码键盘原语，兼具清脆波纹物理、错误弹簧抖动、翡翠绿解锁形变与可复制 React + Tailwind TSX 源码。
- 语气与气质：精密深色安全工艺、烟熏曜石光学玻璃、克制且富有微光层次的交互反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`，在 Tailwind 中映射 `sans` 与 `mono` 字体栈，并为数字键位配置 `tabular-nums` 等宽数字样式。
  - 将 [BRAND]、[SHEET_TITLE]、[DEMO_PIN]、[ACCENT_HEX]、键盘布局数据（数字 1–9 配微距字母副标 ABC..WXYZ、生物识别键位、0 与退格键）、发光色板预设及代码抽屉模板源码统一存放在 `src/content.ts` 中。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 音效合成器（仅在首次指针或键盘手势后延迟解锁 `AudioContext`），合成柔和阻尼玻璃按键轻响、沉稳退格轻叩、生物识别扫描时的同心雷达轻鸣、错误密码双脉低沉提示音以及解锁成功时的上扬翡翠和弦。
  - 将页面 `<title>` 设为 `[BRAND] — 移动端生物识别与密码键盘浮层`，并在 `index.html` 中内置极简几何曜石盾形/圆点内联 SVG 图标。

## 变量
- [BRAND] — 保险库或应用品牌名称（默认：「玄匣」）。用于页面标题、无障碍标签及代码抽屉生成的 TSX 代码片段中的虚构安全或金融应用名。
- [SHEET_TITLE] — 密码浮层提示标题（默认：「输入安全密码」）。显示在浮层内 6 枚动态密码圆点上方的精炼短提示。
- [DEMO_PIN] — 6 位可测试演示密码（默认：「248019」）。恰好 6 位数字，以克制微标展示于标题下方，便于访客立即验证翡翠绿解锁形变（输入其他任意 6 位数字即触发错误弹簧抖动）。
- [ACCENT_HEX] — 玻璃微光主强调色 HEX 值（默认：`#38BDF8`）。驱动当前输入圆点焦点光环、生物识别雷达扫描波纹与玻璃细微高光的主色。
- [CREDIT] — 在控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-biometric-pin-keypad-sheet（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构同步重写对应标题、状态文案与提示，同时保持布局、配色、字体与动效不变。
请将全部文案、配置项与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可一键替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-biometric-pin-keypad-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
