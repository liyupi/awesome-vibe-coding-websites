> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 地热微电网数字孪生平台

请严格按照下方规范构建本网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局、交互与技术约束保持不变。

## 简介
面向 B2B 能源调度场景的满屏 Three.js 3D 智慧可再生能源微电网与地热能源数字孪生指挥平台，为 [BRAND] 实时监测位于 [REGION] 的 [DISTRICT_NAME]（装机容量 [GRID_CAPACITY]，标称电网频率 [GRID_FREQUENCY]）。运维工程师可环绕检视程序化生成的海岸生态能源区，包含旋转风力发电机、单轴逐日光伏电站、带升腾蒸汽羽流的地热双循环换热电厂、配备实时荷电状态 LED 灯柱的模块化储能电池簇，以及沿高架输电弧线高速奔涌的发光电力流粒子。通过风速、云量、太阳高度与城市负荷滑块以及一键「电网断网压力测试」，实时观察主网跳闸后的全自动电池孤岛运行、24 小时堆叠兆瓦调度曲线、实时减碳遥测，并支持本地离线导出 CSV、JSON 与 PNG 场景报告。

- 目标受众：电力公用事业高管、微电网系统工程师、气候科技 SaaS 采购方、市政能源韧性规划师与工业数字孪生研发团队。
- 目标：交付一款极具工业工艺精度的实时 3D 可再生微电网数字孪生指挥台，让每一次气象滑块调节与断网压力测试都即时重塑三维电网粒子流向与调度遥测。
- 语气与气质：精密工业能源遥测风格——深邃、利落、沉稳、权威、高对比，立足扎实的兆瓦、兆瓦时、赫兹与碳减排工程数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保静态产物在任意子路径下正确加载且不含 source map。
  - 在 `src/main.tsx` 中直接引入自托管字体字重：`@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily`：display（'Space Grotesk', sans-serif）、sans（'Inter', sans-serif）与 mono（'JetBrains Mono', monospace），并定义火山曜石黑、电网青、地热熔岩橙、储能翡翠绿与光伏暖金色彩令牌。
  - 将全部品牌变量、园区信息、微电网分区参数、场景预设、初始滑块值及导出格式化逻辑集中收口到单一 `src/content.ts` 模块。
  - 将确定性微电网物理仿真与 24 小时调度计算引擎独立放在 `src/simulation.ts` 中（含三次方风电出力曲线、太阳高度角与云量衰减、地热基荷与孤岛应急增容、电池 SoC 充放电平衡、电网频率偏差模型与碳减排计算）。
  - 初始化 `THREE.WebGLRenderer` 时开启 `antialias: true`、`alpha: false`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`、`outputColorSpace = THREE.SRGBColorSpace`、`toneMapping = THREE.ACESFilmicToneMapping`、`toneMappingExposure = 1.15` 与 `PCFSoftShadowMap`。严禁使用 `PMREMGenerator`、`RoomEnvironment`、`HalfFloatType` 渲染目标、`EffectComposer`、`UnrealBloomPass` 或 `MeshPhysicalMaterial` 折射管线，确保在无头 Chromium 环境下流畅渲染且绝不黑屏。
  - 全部程序化材质均通过离屏 `HTMLCanvasElement` 生成 `CanvasTexture`（玄武岩地形等高线网格、带银色汇流条的光伏电池阵、生态城区发光建筑立面窗格、带肋冷却塔外壳与储能集装箱百叶），并采用加法混合发光粒子精灵表现电力脉冲，以径向渐变软粒子渲染升腾的地热蒸汽。
  - 在桌面端（`1440x900`）精准校准默认「全域总览」镜头取景，使整个海岸能源半岛落于右侧 `360px` 指挥舱左侧、顶部 `64px` 导航栏下方的无遮挡视口区域内，确保最高风机叶尖、地热冷却塔、港湾与城区天际线四周均保留不少于 `24px` 呼吸边距且绝不被顶栏裁切。

## 变量
- [BRAND] — 平台品牌名称（默认：「脉网孪生 GridPulse」）。虚构 B2B 能源数字孪生平台名称
- [DISTRICT_NAME] — 微电网园区名称（默认：「北峡海岸生态能源区」）。数字孪生监测的虚构滨海生态城区
- [REGION] — 海岸地理区域（默认：「北大西洋火山海岸」）。显示在园区标题旁的区域标识
- [GRID_CAPACITY] — 额定装机容量（默认：「122 MW」）。可再生能源与地热联合装机容量
- [GRID_FREQUENCY] — 标称电网频率（默认：「60 Hz」）。交流电网标称运行频率（60 Hz 或 50 Hz）
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」署名链接并指向 https://vibefather.ai/t/3d-geothermal-microgrid-energy-twin（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步改写所有标题、段落、标签与说明文字，保持相同篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-geothermal-microgrid-energy-twin?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
