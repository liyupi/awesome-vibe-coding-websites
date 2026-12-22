> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D PCB 电路板检视器

请严格按照下方说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一套交互式 Three.js 四层 3D PCB 硬件检视器与热仿真实验室，聚焦展示 [BOARD_MODEL]（[BOARD_SPEC]，研发于 [CITY]）。整机陈列在哑光黑曜石防静电（ESD）工作台上，点缀 24K 沉金焊盘、拉丝覆铜平面与信号青色遥测读数。用户可 360 度旋转观察细节丰富的程序化 3D 电路板，涵盖精雕 QFN 主控 SoC、PMIC 稳压器、USB-C 接口、功率电感、金属屏蔽射频模块、贴片阻容器件、沉金过孔、清晰丝印字符与流动的动态信号脉冲。用户可自由拖动 0–100% 四层叠层爆炸拆解滑块、切换实时红外热力图模式（由实时 1W–18W 算力负载滑块驱动，动态呈现 28°C–78°C 红外热点）、在 3D 场景中直接点选任意芯片查看位号（RefDes）、引脚定义图、结温读数与 BOM 单件成本、切换 5 种阻焊层配色（经典翠绿、哑光黑曜、皇家钴蓝、信号红、极地白），并支持离线导出高分辨率 3D + BOM 制板规格卡 PNG。

- 受众：硬件初创团队、嵌入式工程师、机器人/物联网研发团队、硬件开发者工具企业以及硬件路演与产品展示方。
- 目标：打造令人震撼且技术写实的 3D 电子硬件检视工作室，具备真实的多层叠层拆解、热力学交互与 BOM 导出能力。
- 语调：精密硬件工程美学——深色防静电工作台质感、手术级遥测精度、璀璨金铜工艺，杜绝浮夸科幻堆砌。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对资源路径在任意子目录下均能正常解析。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 使用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping 初始化 WebGLRenderer，并在 WebGL 不可用时提供清晰的 Canvas2D 板卡布局兜底渲染——确保零控制台报错。
  - 生成高分辨率程序化 CanvasTexture 贴图，覆盖顶层阻焊油墨 + 沉金铜箔走线 + 清晰白色丝印（印有 [BRAND] 与 [BOARD_MODEL] 标识）、内层 L2 接地覆铜层、内层 L3 分割电源层、底层 L4 覆铜，以及基于器件功耗与实时算力负载滑块计算生成的动态红外热力图 CanvasTexture。
  - 在 src/content.ts 中集中维护品牌变量、10 个可点选检视的 BOM 核心器件（U1 主神经计算 SoC、U2 PMIC 降压控制器、U3 LPDDR5 内存、U4 无线射频屏蔽罩、J1 USB-C PD 3.1 接口、J2 20-Pin GPIO 排针、L1/L2 屏蔽功率电感、Y1 48MHz 石英晶振、D1 状态 RGB LED），附带引脚元数据、热阻参数与阶梯批量 BOM 报价。
  - 实现离线 2400x1350 制板规格与 BOM 卡 PNG 导出功能，将捕获的 3D PCB 渲染画面、叠层结构标注、峰值温度读数与结构化 BOM 清单合成为单张高清图。

## 变量
- [BRAND] — 硬件品牌名称（默认：「迹核硬件」）。虚构的嵌入式/机器人硬件品牌名
- [BOARD_MODEL] — 电路板型号代号（默认：「EdgeCore R4」）。印制在丝印与顶栏中的 PCB 型号标识
- [BOARD_SPEC] — 叠层与表面工艺摘要（默认：「4 层 FR-4 · 沉金 ENIG · 1.6mm」）。展示在遥测条中的制板参数摘要
- [CITY] — 硬件研发城市（默认：「深圳」）。印于丝印与导出规格单中的工程实验室署名
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接并指向 https://vibefather.ai/t/3d-pcb-circuit-board-inspector（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写每一处标题、段落、标签与图示说明；布局、色彩、排版与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
