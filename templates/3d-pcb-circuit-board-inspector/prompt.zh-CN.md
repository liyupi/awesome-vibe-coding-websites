> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D PCB 电路板检测器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的交互式 Three.js 4 层 3D PCB 硬件检查器与热力实验室，用于展示 [BOARD_MODEL]（[BOARD_SPEC]，在 [CITY] 设计制造）。场景置于哑光黑曜石 ESD 工作台上，点缀 24k 沉金、拉丝铜平面与信号青色遥测，用户可环绕观察一块细节丰富的程序化 3D 电路板，其上包含雕塑感 QFN SoC、PMIC 稳压器、USB-C 连接器、功率电感、屏蔽 RF 模块、SMD 无源器件、金色过孔、丝印图例以及流动的动态信号脉冲。用户可拖动 0-100% 的 4-Layer Stackup Explode 滑块，切换实时 Thermal Heatmap Mode（由实时 Compute Load 1W–18W 滑块驱动，显示 28°C–78°C 红外热点），直接在 3D 中点击任意 IC 以查看参考位号、引脚图、热读数与 BOM 单价，切换 5 种阻焊颜色（Classic Emerald、Matte Obsidian、Royal Cobalt、Signal Red、Arctic White），并离线导出高 DPI 的 3D + BOM Fabrication Card PNG。

- 受众：硬件初创公司、嵌入式工程师、机器人/IoT 团队、devtool 公司以及硬件投资人/产品展示。
- 目标：交付一个令人惊叹、技术可信的 3D 电子检查工作室，具备真正的交互式多层堆叠、热物理与 BOM 导出能力。
- 基调：精密硬件工程——深色 ESD 工作台的优雅、外科手术式遥测、发光的金/铜工艺、零科幻杂乱感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，使相对资源 URL 可从任意子目录干净解析。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 初始化 WebGLRenderer，启用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供清晰的 Canvas2D 板布局回退——控制台零错误。
  - 为顶层阻焊层（Top Solder Mask）+ 沉金铜走线（Immersion-Gold Copper Traces）+ 清晰白色丝印（Crisp White Silkscreen，含 [BRAND] 和 [BOARD_MODEL] 图例）、内层 L2 接地铜皮（Internal L2 Ground Copper Pour）、内层 L3 分割电源轨（Internal L3 Split Power Rails）、底层铜 L4（Bottom Copper L4），以及根据组件功耗和实时 Compute Load 滑块计算出的动态红外热力图（Infrared Thermal Heatmap）CanvasTexture，生成高分辨率程序化 CanvasTextures。
  - 在 src/content.ts 中集中管理品牌变量、10 个可检查的 BOM 组件（U1 主神经网络 SoC、U2 PMIC 降压控制器、U3 LPDDR5 内存、U4 无线射频屏蔽罩、J1 USB-C PD 3.1 端口、J2 20 针 GPIO 排针、L1/L2 屏蔽功率电感、Y1 48MHz 石英晶体、D1 状态 RGB LED），包含引脚元数据、热阻和批量 BOM 定价。
  - 实现离线 2400x1350 制造规格与 BOM 卡片 PNG 导出，组合捕获的 3D PCB 渲染图、层叠结构标注、热峰值读数和结构化 BOM 表格。

## 变量
- [BRAND] — 硬件公司名称（默认："TraceCore"）。虚构的嵌入式/机器人硬件品牌
- [BOARD_MODEL] — 电路板型号代码（默认："EdgeCore R4"）。印在丝印和排针上的 PCB 型号标识
- [BOARD_SPEC] — 叠层与表面处理摘要（默认："4-Layer FR-4 · ENIG Gold · 1.6mm"）。显示在遥测栏中的制造摘要
- [CITY] — 硬件工程城市（默认："Austin"）。丝印和导出规格表上的工程实验室署名
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-pcb-circuit-board-inspector（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-pcb-circuit-board-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
