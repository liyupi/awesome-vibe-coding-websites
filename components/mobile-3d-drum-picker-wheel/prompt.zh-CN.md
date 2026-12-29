> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端 3D 圆柱滚轮选择器

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个零外围装饰的独立 UI 组件展示舞台，在纯净的磨砂日光画布（#F5F6F8）中央居中呈现 [BRAND] 移动端 3D 圆柱滚轮选择器。三列同步联动的惯性滚轮（星期/日段、小时、分钟，并支持切换至时/分/秒计时表盘模式）在真实 CSS 3D 圆柱 `rotateX` 空间中自然弯曲排布，覆以柔和的上下边缘光学渐隐遮罩与精密机加工中央选区透镜条，搭配等宽数字排印、指针拖拽 + 鼠标滚轮 + 键盘方向键导航，以及细腻逼真的 Web Audio 机械擒纵棘轮刻度滴答声。全部调参控件、可复制 TSX 代码与可选署名链接均严格收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮 Controls & Code 胶囊内。

- 目标受众：打造精密排期与数值选择交互的设计工程师、移动 Web 开发者与触感界面创作者。
- 目标：交付一款博物馆级、即开即可拨动的独立 3D 圆柱滚轮选择器原语，具备真实惯性飞轮物理、清脆钟表级 Web Audio 棘轮滴答音效与可复制 React + Tailwind TSX 源码。
- 语气与气质：工业级精密感、磨砂日光清澈度、克制考究的机加工触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`，并在 `tailwind.config.js` 中映射 `sans` 与 `mono` 字体栈，为滚轮数字配置 `font-variant-numeric: tabular-nums` 等宽数字样式。
  - 将 [BRAND]、[PICKER_TITLE]、[CONFIRM_LABEL]、[ACCENT_HEX]、滚轮列数据集（排期模式：日段 `['今天','明天','周一','周二','周三','周四','周五','周六','周日']`、小时 `['06'..'23']`、分钟 `['00','05'..'55']`；计时模式：时 `['00'..'12']`、分 `['00'..'59']`、秒 `['00','05'..'55']`——严格不含任何公历日期或年份）以及飞轮物理预设统一集中存放在 `src/content.ts` 中。
  - 在 `src/lib/wheel-physics.ts` 中构建 60fps `requestAnimationFrame` 圆柱惯性滚轮物理引擎，支持指针捕获拖拽、初速度惯性滑行、指数级摩擦衰减、柔和边界橡皮筋回弹、阻尼弹簧吸附整格刻度、鼠标滚轮步进、点击非中心项自动滚入居中，以及 `prefers-reduced-motion` 下的即时步进模式。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 机械刻度音效合成器（首次用户手势后延迟创建 `AudioContext`），在滚轮每次跨过整数刻度时生成清脆的 8ms 滤波钟表棘轮微嗒脉冲（音高随角速度细微变化），并在点击确认时触发精致双响锁扣提示音。
  - 将页面 `<title>` 设为 `[BRAND] — 移动端 3D 圆柱滚轮选择器`，并在 `index.html` 中嵌入极简同心表盘几何内联 SVG 图标。

## 变量
- [BRAND] — 应用或精密仪器品牌名称（默认：「刻矩」）。用于页面标题、无障碍标签及代码抽屉中可复制 TSX 代码片段的虚构品牌名。
- [PICKER_TITLE] — 顶栏仪表标题（默认：「配送时段」）。显示在滚轮机身左上角的精炼短标签。
- [CONFIRM_LABEL] — 主确认按钮文案（默认：「锁定槽位」）。滚轮顶栏右侧触感确认胶囊按钮的简短操作文案。
- [ACCENT_HEX] — 工业指示强调色 HEX 值（默认：`#EA580C`）。驱动中央选区透镜精密指示标、焦点列高亮光环与确认强调色的标志性工业主色。
- [CREDIT] — 在控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-3d-drum-picker-wheel（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构同步重写对应标题、标签与提示文案，同时保持布局、配色、字体与动效不变。
请将全部文案、配置项与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可一键替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-3d-drum-picker-wheel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
