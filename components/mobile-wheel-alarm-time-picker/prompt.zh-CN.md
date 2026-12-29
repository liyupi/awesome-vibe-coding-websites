> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端 3D 滚轮闹钟时间选择器

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端 3D 滚轮闹钟时间选择器」UI 组件（闹钟标签「[ALARM_LABEL]」，默认时间 [DEFAULT_TIME]，默认铃声「[DEFAULT_CHIME]」，贪睡间隔 [SNOOZE_INTERVAL]），居中呈现于哑光黑曜展台（#090B10）之上。配备三组 3D 透视圆柱滚动轮盘（时、分、AM/PM），支持顺滑指针拖拽惯性、鼠标滚轮滚动、带合成 Web Audio 机械棘轮咔嗒声的磁吸刻度卡顿、交互式星期重复胶囊与实时相对倒计时「距响铃还有 Xh Ym」读数；右下角 fixed bottom-4 right-4 仅保留单一紧凑的 Controls 与 Code 浮动胶囊，并挂载 data-vf-stage-chrome。

- 目标受众：设计工程师、移动端交互专家以及在 React 与 TypeScript 中打磨触感 3D 滚轮选择器与 Web Audio 卡顿微交互的前端开发者。
- 核心目标：以真实移动端 UI 比例呈现单一博物馆级暗色工业风 3D 圆柱闹钟时间选择器，无任何外围页面杂项，具备丝滑指针/滚轮物理手感、清脆机械音效合成以及可一键复制的自包含 TSX/CSS 源码。
- 语气与风格：阳极氧化黑曜金属切削质感、精密暗色 SaaS 遥测美学、克制琥珀细线微光以及干脆利落的机械旋转卡顿触感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false, target: 'es2020' }，确保静态资源在任意子路径下清晰解析且不生成 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/space-grotesk (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在 tailwind.config.ts 中映射 sans/display 与 mono。
  - 将所有默认变量（[BRAND]、[ALARM_LABEL]、[DEFAULT_TIME]、[DEFAULT_CHIME]、[SNOOZE_INTERVAL]）、星期定义、3 套铃声预设（「铜钟清响」「玻璃脉冲」「模拟报时」）、3 套工业发光主题色（信号琥珀 #FF7A1A、仪器冰青 #38BDF8、精密薄荷 #10B981）、快捷闹钟时间预设（06:45 AM、07:30 AM、11:15 PM）以及整洁可复制的 TSX 与 CSS 代码片段集中在 src/content.ts 中管理。
  - 在 src/lib/detentAudio.ts 中实现零外部依赖的 Web Audio API 旋转机械卡顿音合成器，严格在用户首次手势后惰性初始化，遵守静音状态，每跨越一个整数刻度槽位合成清脆的带通滤波滚轮咔嗒声，切换 AM/PM 时触发更沉稳的锁止声，星期胶囊切换时发出细腻开关轻响，并提供 3 段柔和和声铃声试听。
  - 在 src/components/WheelDrum.tsx 中构建可复用的 3D 圆柱滚轮列组件，支持指针捕获拖拽配指数速度惯性与弹簧磁吸回正、鼠标滚轮平滑累加步进、点击相邻可见槽位直接滚入居中、键盘 ArrowUp/ArrowDown 导航，以及覆盖每列 5 个可见槽位的真实 3D CSS 透视 rotateX / translateZ / 透明度 / 缩放衰减（小时与分钟列无缝循环滚动，AM/PM 列两档限位翻转）。
  - 基于所选闹钟时分、激活的星期重复胶囊与当前本地时分动态计算「距响铃还有 Xh Ym」实时相对倒计时（严禁在画面任何位置显示公历日期、月份或年份）。

## 变量
- [BRAND] — 虚构精密工具品牌名（默认：「刻轮时钟」）。低调呈现在闹钟机身顶栏的虚构硬件/应用品牌。
- [ALARM_LABEL] — 可编辑闹钟标题（默认：「晨跑唤醒」）。显示在布防开关旁的真实场景闹钟名称。
- [DEFAULT_TIME] — 初始闹钟时间（HH:MM AM/PM）（默认：「06:45 AM」）。首次加载时圆柱滚轮默认锁定的 12 小时制闹钟时间。
- [DEFAULT_CHIME] — 默认闹钟铃声（默认：「铜钟清响」）。展示在铃声选择胶囊中的初始合成 Web Audio 铃声预设。
- [SNOOZE_INTERVAL] — 默认贪睡时长（默认：「9m」）。简短的贪睡时长胶囊标签（如 9m 或 5m）。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-wheel-alarm-time-picker（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与文案；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
