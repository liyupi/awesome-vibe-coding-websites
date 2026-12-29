> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端环形拖拽计时旋钮组件

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端环形拖拽计时旋钮」UI 组件（标题「[DIAL_TITLE]」，模式「[MODE_LABEL]」，默认时长 [DEFAULT_MINUTES] 分钟），居中呈现于哑光石墨黑曜展台（#0B0D12）之上。用户可围绕 60 分钟精密刻度 SVG 表盘拖拽发光机械旋钮，体验指针捕获 360 度角度追踪与合成 Web Audio 棘轮刻度卡顿声，点按快捷时长胶囊（5m / 15m / 25m / 45m），启停丝滑的实时倒计时光弧，并在归零 00:00 时触发同心发光「[COMPLETE_LABEL]」提醒脉动；右下角 fixed bottom-4 right-4 仅保留单一紧凑的 Controls 与 Code 浮动胶囊。

- 目标受众：设计工程师、创意前端开发者以及在 React 与 TypeScript 中打磨触感环形控件与 Web Audio 反馈原语的移动端产品团队。
- 核心目标：交付一款博物馆级、开箱可拖拽的 60 分钟环形径向计时旋钮，具备精密 SVG 刻度几何、丝滑 atan2 指针捕获、细腻 Web Audio 机械棘轮声、实时倒计时弧插值、结束提醒脉动编排以及可一键复制的自包含 TSX 源码。
- 语气与风格：工业感、精加工切削质感、暗色阳极氧化精密气质，配以利落发光遥测与令人愉悦的段落卡顿触感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保静态路径在任意子路径正常解析且不生成 source map。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在 tailwind.config.ts 中映射 display/sans 与 mono。
  - 将全部默认变量（[BRAND]、[DIAL_TITLE]、[MODE_LABEL]、[DEFAULT_MINUTES]、[COMPLETE_LABEL]）、快捷分钟预设（5、15、25、45）以及 3 套发光主色主题（信号琥珀 #FF7A1A、仪器冰青 #38BDF8、精密薄荷 #10B981）集中在 src/content.ts。
  - 在 src/lib/dialAudio.ts 中实现纯 Web Audio API 触感音效合成器，仅在用户首次手势后惰性启用，支持显眼静音开关，并合成清脆的 1 分钟棘轮刻度音、更明亮的 5 分钟大刻度卡顿音、实体按键开关声以及温润的三重和声结束提示音。
  - 使用 Math.atan2 相对 SVG 表盘圆心计算圆形指针角度，搭配 setPointerCapture 并在 1 分钟至 60 分钟之间做边界钳制（严禁跨越 12 点钟方向时意外跳变），同时完整支持键盘 ArrowUp/ArrowRight（+1m）与 ArrowDown/ArrowLeft（-1m）微调。
  - 将全部闹铃完成脉动波纹与手柄光晕动画置于 @media (prefers-reduced-motion: reduce) 保护之下。

## 变量
- [BRAND] — 虚构硬件工坊品牌名（默认：「刻时工坊」）。低调呈现在卡片顶部表头的虚构精密工具品牌。
- [DIAL_TITLE] — 计时旋钮卡片标题（默认：「环形专注计时器」）。展示在卡片顶部状态 LED 旁的精炼组件标题。
- [MODE_LABEL] — 当前专注模式标签（默认：「深度专注」）。居中显示在表盘等宽 MM:SS 倒计时读数上方的简短标签。
- [DEFAULT_MINUTES] — 旋钮初始分钟数（默认：「25」）。首次加载时默认设定的起始分钟数（范围 1 至 60）。
- [COMPLETE_LABEL] — 计时完成提醒文案（默认：「专注完成」）。倒计时归零至 00:00 时在表盘中央显示的简短确认文案。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-circular-drag-timer-dial（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-circular-drag-timer-dial?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
