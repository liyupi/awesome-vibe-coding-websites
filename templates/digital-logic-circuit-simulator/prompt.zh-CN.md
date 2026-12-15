> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 数字逻辑电路模拟器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款面向 [BRAND] 的精密深石板色数字逻辑电路模拟器与多通道时序分析仪（以 '[CIRCUIT_NAME]' 开场，时钟 '[CLOCK_HZ]'，'[VOLTAGE]' 逻辑探针遥测）。风格仿照哑光黑硬件实验室示波器（深黑曜石石板色点阵工作台、清晰明亮的荧光翠绿 HIGH 迹线、暗淡的石板色 LOW 迹线、暖金色探针/时钟指示灯、简洁的 IEC/ANSI 矢量门符号），它结合了：(1) 左侧元件库（输入与时钟、基本门、组合 MSI、时序触发器、显示与探针——点击或拖拽放置），(2) 占据主导的可缩放/可平移原理图画布，用户可拖拽元件、点击引脚以连线正交/弯曲信号总线、点击输入开关实时切换 0/1、暂停/单步/运行主时钟（0.5–10 Hz + 单步边沿触发），并查看发光的 7 段十六进制显示器和 LED，(3) 停靠的多通道逻辑分析仪波形示波器，为被探测的信号和时钟边沿绘制实时数字 HIGH/LOW 方波迹线，以及 (4) 右侧检查器与自动真值表抽屉，显示实时布尔表达式 / 求值后的真值表行（针对当前活动输入状态高亮显示！）、传播延迟刻度、6 个一键预置电路、撤销/重做 + localStorage，以及离线原理图 SVG、高 DPI PNG 和网表 JSON 导出。

- 受众：计算机科学学生、电气工程学习者、硬件爱好者、教育工作者和开发者工具制作者。
- 目标：让数字逻辑和计算机体系结构在第一帧就立即可触、视觉明亮且真正可交互。
- 基调：实验室示波器般的精密、可触硬件工程工艺、明亮暗台般的清晰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个真正的离散事件数字电路仿真引擎（src/engine/simulator.ts），支持多节拍传播、上升沿 D 触发器时钟、SR 锁存器、4 位二进制加法、2:1 MUX、全部 7 种标准逻辑门、交互式输入开关、可调时钟振荡器、LED、7 段十六进制显示解码器，以及自动真值表枚举（适用于输入 <= 5 的电路）和用于逻辑分析仪的循环缓冲区波形历史。
  - 在 src/content.ts 中编写 6 个完整、布线整齐、互不重叠的原理图预设：(1) 4 位计数器与 7 段十六进制显示（默认在加载时实时运行），(2) 带进位的全加器，(3) 4 位行波进位加法器，(4) SR 与 D 锁存存储单元，(5) 4 位多路复用逻辑单元，(6) 三相交通灯状态机。
  - 渲染清晰的 ANSI/IEEE 矢量逻辑门符号、带悬停吸附环的可点击引脚端子、正交/圆角导线布线（HIGH (1) 时发出明亮的磷光翡翠色（#10B981），LOW (0) 时为石板色（#334155））、时钟边沿上的动画信号脉冲点、拖动移动节点、删除/选择工具，以及 50 步撤销/重做 + localStorage 持久化。
  - 构建一个实时 Canvas2D 多通道逻辑分析仪示波器，停靠在原理图下方，绘制清晰的数字方波，带上升沿标记和暂停/缩放控件。
  - 包含真正的离线导出：清晰的原理图 `.svg` 下载、高 DPI `.png` 渲染，以及网表 `.json` 保存/加载。遵循 prefers-reduced-motion，并保证在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — Logic lab 品牌名称（默认："GateLab"）。虚构的数字硬件工作台名称
- [CIRCUIT_NAME] — 默认电路标题（默认："4-Bit Counter & Hex Display"）。初始实时运行的原理图预设
- [CLOCK_HZ] — 默认时钟频率标签（默认："2.0 Hz"）。初始振荡器频率指示
- [VOLTAGE] — 逻辑系列徽章（默认："3.3V CMOS"）。页眉中的硬件规格徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/digital-logic-circuit-simulator（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
