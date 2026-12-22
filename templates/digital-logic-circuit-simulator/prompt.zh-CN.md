> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 数字逻辑电路模拟器

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一套精密深板岩风格的数字逻辑电路模拟器与多通道时序分析仪（默认开启「[CIRCUIT_NAME]」，时钟「[CLOCK_HZ]」，「[VOLTAGE]」逻辑探针遥测）。整体采用哑光黑硬件实验室示波器风格（深黑曜石板岩点阵工作台、锐利荧光祖母绿 HIGH 信号线、暗灰板岩 LOW 信号线、暖金色探针/时钟指示以及规范 IEC/ANSI 矢量逻辑门符号），集四大核心模块于一体：(1) 左侧元器件库（输入与时钟、基础逻辑门、组合逻辑 MSI、时序触发器、显示与探针——点击或拖拽即可放置）；(2) 居中主控可缩放/平移原理图画布，用户可拖拽元器件、点击引脚连线生成正交/圆弧信号总线、点击输入开关实时切换 0/1 电平、暂停/单步/运行主时钟（0.5–10 Hz + 单步边沿触发），并实时观察发光七段十六进制数码管与 LED；(3) 底部停靠式多通道逻辑分析仪波形示波器，实时绘制探针信号与时钟沿的数字 HIGH/LOW 方波轨迹；以及 (4) 右侧属性检查器与自动真值表抽屉，实时显示布尔表达式/计算后的真值表行（自动高亮当前激活输入状态行！）、传播延迟拍数、6 套一键预置电路、撤销/重做 + localStorage 持久化，以及离线原理图 SVG、高 DPI PNG 与网表 JSON 导出。

- 目标受众：计算机科学学生、电子工程学习者、硬件极客、高校教师及开发者工具创作者。
- 核心目标：让数字逻辑与计算机体系结构在首帧即呈现出触手可及、清晰闪耀且真正可交互的实验体验。
- 整体调性：实验室示波器级精密感、扎实硬件工程工艺与清透暗黑实验台视觉层次。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建真正的离散事件数字电路仿真引擎（src/engine/simulator.ts），支持多拍信号传播、上升沿 D 触发器时钟触发、SR 锁存器、4 位二进制加法、2:1 多路选择器 MUX、全部 7 种标准逻辑门、交互式输入开关、可调时钟振荡器、LED 指示灯、七段十六进制译码器、自动真值表穷举（适用于 <= 5 个输入的电路）以及供逻辑分析仪使用的环形缓冲波形历史记录。
  - 在 src/content.ts 中编写 6 套完整、布线工整、零重叠的原理图预设：(1) 4 位计数器与七段十六进制显示（加载即默认实时运行）、(2) 带进位全加器、(3) 4 位行波进位加法器、(4) SR 与 D 锁存器存储单元、(5) 4 位多路复用逻辑单元、(6) 三相位交通灯状态机。
  - 渲染锐利的 ANSI/IEEE 矢量逻辑门符号、带悬停吸附环的可点击引脚端子、高电平 HIGH (1) 亮荧光祖母绿（#10B981）与低电平 LOW (0) 暗板岩（#334155）的正交/圆角导线路由、时钟沿动态信号脉冲点、节点拖拽移动、删除/选择工具以及 50 步撤销/重做 + localStorage 持久化。
  - 在原理图下方构建停靠式实时 Canvas2D 多通道逻辑分析仪示波器，绘制锐利数字方波、上升沿触发标记并提供暂停/缩放控件。
  - 提供真正离线导出功能：清晰原理图 `.svg` 下载、高 DPI `.png` 渲染图及网表 `.json` 保存/加载。遵循 prefers-reduced-motion 并保证在 1440x900 与 390x844 下零控制台报错、零水平溢出。

## 变量
- [BRAND] — 逻辑实验室品牌名（默认：「门阵实验室」）。虚构数字硬件工作台名称
- [CIRCUIT_NAME] — 默认电路标题（默认：「4 位计数器与十六进制显示」）。初始实时运行的原理图预设
- [CLOCK_HZ] — 默认时钟频率标签（默认：「2.0 Hz」）。初始振荡器频率指示
- [VOLTAGE] — 逻辑电平规格徽标（默认：「3.3V CMOS」）。顶栏硬件规格徽标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/digital-logic-circuit-simulator 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
