> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 等距智慧工厂数字孪生

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与技术规范保持不变。

## 简介
面向 [BRAND] 打造的 B2B Three.js 3D 等距智慧工厂数字孪生与车间实时遥测指挥中心，用于全面监控 [PLANT_NAME]（[SHIFT_CODE]）。内置纯程序化构建的动态自动化制造车间：包含多轴铰接机械臂、循环运行装配输送带、自主导航 AGV 车队、顶部龙门行车与实时发光状态信标；支持「标准工业 PBR / 红外热力图 / 线框 X-Ray 透视」三种视觉模式瞬时切换；支持点击任意生产单元下钻查看实时 OEE、节拍周期、不良率 PPM 与 kWh 能耗遥测图表；支持交互式注入故障告警并实时观察 AGV 自动绕行调度，配备 Web Audio 工业拟音与纯离线 JSON/CSV 班次遥测报告导出。

- 目标受众：工业物联网 SaaS 创始人、智能制造运营总监、机器人自动化工程团队及展示实时 3D 遥测产品的前端架构师。
- 核心目标：交付零后端的触感 B2B 工业数字孪生工作台，让访客直观检视 3D 车间联动运行、切换热力图与 X-Ray 透视、下钻单元 OEE 遥测指标、模拟故障触发 AGV 旁路重路由，并一键导出 JSON 或 CSV 班次遥测报告。
- 气质与语调：精密暗黑工业工程指挥中心——冷静、高信噪比、克制的未来主义极简风格，配锐利等宽遥测数据，杜绝浮夸营销文案。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无任何外部 API。
- 环境配置：
  - 配置 `vite.config.ts`：`base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分至独立 vendor chunk。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：`@fontsource/space-grotesk` (500, 600, 700)、`@fontsource/inter` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (400, 500, 600)。严禁任何 CDN 字体链接。
  - 将全部可编辑品牌变量、工厂元信息、6 大生产单元规格、基线 OEE/节拍/PPM/kWh 遥测档案、故障模拟场景、AGV 车队定义与龙门行车参数统一维护在单一文件 `src/content.ts` 中。
  - 使用 `THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' })` 初始化 Three.js，设置 `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`、`THREE.ACESFilmicToneMapping`、曝光度 `1.12` 与 `THREE.SRGBColorSpace`。
  - 严禁使用 `PMREMGenerator`、`HalfFloatType` 渲染目标、`RoomEnvironment`、外部 HDRI 链接或 `EffectComposer` 后处理通道（这些方案在无头 Chromium 或软件 WebGL 下易引发黑屏崩溃）。应改为在离屏画布生成程序化 512x256 `CanvasTexture` 工业厂房天窗反射贴图（设置 `THREE.EquirectangularReflectionMapping` 与 `THREE.SRGBColorSpace`），并搭配锐利的四灯建筑布光体系（冷调 `HemisphereLight`、带柔和 PCF 阴影贴图的等距方向主光、电光青轮廓 `DirectionalLight` 与工业暖调车间点光源 `PointLight`）。
  - 采用窄视场角等距感 `PerspectiveCamera`（`fov: 28`，初始等距 3/4 构图将全部 6 个单元、中央输送带、AGV 环路及顶部龙门行车工整居中），支持阻尼指针轨道旋转、缩放限位、射线点击选中单元及丝滑机位聚焦过渡。
  - 将全部细腻的工业遥测轻响、模式切换提示音、故障告警脉冲与恢复确认音统一封装于 `src/audio/twinFoley.ts` 中通过 Web Audio API 合成，仅在首次用户交互手势后懒加载初始化，并受顶栏常驻静音开关控制。

## 变量
- [BRAND] — 数字孪生平台名（默认：「赫利俄斯孪生 OS」）。显示于指挥中心顶栏、导出报告与页脚的虚构工业数字孪生操作系统名称。
- [PLANT_NAME] — 被监控工厂名称（默认：「北欧精密智造四号工厂」）。显示于顶栏遥测上下文与班次报告表头的虚构智慧工厂名。
- [SHIFT_CODE] — 当前班次与产线代号（默认：「甲班 ALPHA · B 产线」）。显示于 HUD 与导出文件中的无日期班次产线标识（绝不使用公历日期）。
- [TARGET_OEE] — 工厂 OEE 目标阈值（默认：「92.5%」）。作为基准参考线绘制在遥测图表中的设备综合效率目标百分比。
- [ENERGY_BUDGET] — 班次峰值功率预算（默认：「420 kW」）。与实时功率负载并列展示的厂区能耗上限。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-isometric-smart-factory-digital-twin（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你修改变量值时，请按相同长度、语调和结构同步改写全部标题、段落、标签与文案；布局、配色、字体与动效规范保持不变。
请将全部页面文案、路径与链接统一收敛到单一内容文件（例如 `src/content.ts`），按区块键名组织，便于后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-isometric-smart-factory-digital-twin?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
