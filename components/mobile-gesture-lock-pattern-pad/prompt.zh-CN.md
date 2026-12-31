> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端手势图案锁面板

请严格按照下方规范构建本页面。将所有 `[VARIABLES]` 替换为你自己的内容，其余设计、布局、动效与约束均保持不变。

## 简介
面向 `[BRAND]`（「`[PAD_TITLE]`」，默认解锁路径 `[DEFAULT_PATTERN]`，解锁成功文案「`[UNLOCK_LABEL]`」，最大尝试次数 `[MAX_ATTEMPTS]`）的零杂讯纯暗黑极简工作室舞台独立移动端 3x3 触感手势图案锁组件，居中呈现于深邃曜石黑背景（`#07090E`）。组件具备高精度 3x3 磁吸节点矩阵与共线中点自动捕获、跟随实时指针的顺滑弹性双层 SVG 光束连线、同心磁吸波纹扩散、验证通过翡翠脉冲冲击波与错误阻尼弹簧横向抖动反馈、两步式「绘制自定义图案」录入模式以及流畅的「自动演示」回放——仅在视口右下角 `fixed bottom-4 right-4` 处收纳一枚默认折叠的深色毛玻璃 Controls & Code 悬浮胶囊，并标记 `data-vf-stage-chrome`。

- 目标受众：使用 React、TypeScript 与 Tailwind CSS 构建触感安全手势、金库认证控件及弹簧物理 SVG 微交互的设计工程师、移动端界面专家与前端开发者。
- 核心目标：以真实移动端触控比例交付一件展馆级的暗黑未来感 3x3 触感手势图案锁组件，做到零外部页面杂讯、丝滑的指针与触控 SVG 弹性光束、鲜明的成功/失败物理反馈、自定义图案录入、自动演示回放，以及可直接复制的 React/Tailwind/shadcn TSX 代码。
- 视觉气质：暗黑未来感精密仪器美学，融合航天级阳极氧化金属触感、锐利的电青色光学连线、翡翠绿与警示红状态反馈以及克制的高对比工作室聚焦感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态构建产物在任意子路径下均可正常加载且不输出 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（字重 500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600、700），并在 `tailwind.config.ts` 中映射 `sans/display` 与 `mono` 字体家族。
  - 将全部默认变量（`[BRAND]`、`[PAD_TITLE]`、`[UNLOCK_LABEL]`、`[DEFAULT_PATTERN]`、`[MAX_ATTEMPTS]`）、光束配色预设（激光青 `#22D3EE`、等离子紫 `#A78BFA`、熔琥珀 `#F59E0B`）、0..8 九宫格共线中点映射表（覆盖全部 8 组跨点连线）以及整洁可复制的 React/Tailwind/shadcn `GestureLockPad` TSX 与 CSS 代码片段统一集中至 `src/content.ts`。
  - 在 `src/components/GestureLockPad.tsx` 中基于 Pointer Events（`pointerdown`、`pointermove`、`pointerup`、`pointercancel`）配合 `setPointerCapture` 与 `touch-action: none` 实现独立 `GestureLockPad` 组件，保证鼠标与移动端触控均能以 60fps 顺滑追踪且不触发页面滚动。在归一化 288x288 SVG 坐标系中精确计算各节点圆心，为实时指针提供带弹簧平滑阻尼的末端追踪光束，每次新连接节点时触发同心扩张 CSS/SVG 磁吸波纹，在相邻节点连线上绘制精致的方向微箭头，并强制执行至少 4 个节点的最短图案长度。
  - 在 `src/lib/padAudio.ts` 中实现零外部依赖的 Web Audio API 触感音效合成器（默认严格静音，仅在用户手势开启后发声）：每连入一个节点播放随序列索引递升的五声音阶机械滴答声，验证通过时奏响清透的大九和弦翡翠提示音，图案不匹配时播放克制的低频双震触觉顿音。
  - 提供完整键盘无障碍支持（方向键 + Enter/Space 或数字键 1-9 连接节点，Enter 提交，Escape 清空），并遵循 `@media (prefers-reduced-motion: reduce)`，将持续辉光与抖动动画降级为干净明确的高对比即时状态切换。

## 变量
- `[BRAND]` — 虚构金库或安全产品品牌名（默认：「隼盾金库」）。以克制方式展示在面板顶部的虚构安全或硬件金库品牌名称。
- `[PAD_TITLE]` — 图案锁面板标题（默认：「金库手势图案锁」）。位于安全徽标旁的精炼仪器标题。
- `[UNLOCK_LABEL]` — 验证通过状态标题（默认：「金库已解锁」）。绘制图案匹配成功后显示的简短确认文案。
- `[DEFAULT_PATTERN]` — 默认预设 3x3 图案节点序列（0-8 连字符分隔）（默认：`0-1-4-5-8`）。由 4 至 9 个不重复的 0 起始九宫格位置索引组成（0 为左上，8 为右下）。
- `[MAX_ATTEMPTS]` — 触发临时冷却前的最大验证尝试次数（默认：`5`）。在安全状态读数中显示的整数重试次数上限。
- `[CREDIT]` — 保留指向 https://vibefather.ai/t/mobile-gesture-lock-pattern-pad 的精巧署名链接「Template by VibeFather」（默认：保留；删除本行即可移除）。

下方「页面与区块」中的示例文案按默认值编写。如你修改了变量值，请同步改写所有标题、文案、标签与视觉内容，保持相近长度、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、路径与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-gesture-lock-pattern-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
