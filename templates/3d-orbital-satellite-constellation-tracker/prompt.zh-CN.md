> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 低轨卫星星座测控系统

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的值；其余设计、布局、交互与技术细节保持不变。

## 简介
面向 [BRAND]（[CONSTELLATION_CODE]）打造的航天级 Three.js 3D 低地球轨道（LEO）卫星星座测控中心与星间激光链路（ISL）仿真器。全视口程序化 3D 地球仪包含昼夜光照、夜侧城市灯光、云层与 Fresnel 大气边缘辉光，由 96 颗 Walker-Delta 星座卫星环绕运行，具备展开式太阳翼、发光星间激光网格、光脉冲粒子以及 8 座可追踪地面站可视锥。用户可实时调节轨道高度（450-1,200 km）、轨道倾角、轨道面数量与时间倍速，动态观测全球延迟热力图、最短路径星间激光路由、链路预算 dB 遥测、过境时刻表并离线导出 CSV/JSON 遥测快照。

- 受众：航天系统爱好者、轨道通信网络架构师、创意技术工程师，以及评估实时 3D 地理空间遥测界面的技术团队。
- 目标：交付一套即开即用、高工艺水准的 3D 测控驾驶舱，让每个轨道滑块、相机预设、射线拾取选星、光路由与遥测导出均由确定性 60fps 轨道力学实时驱动。
- 语气：精密航天测控仪表风格：沉着、权威、信息密集但视觉克制，将严谨工程术语与电影级轨道光影融为一体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：Space Grotesk (500, 600, 700)、Inter (400, 500, 600) 与 JetBrains Mono (400, 500, 600)；严禁引用 Google Fonts 或任何外部 CDN。
  - 将全部文案、品牌名称、地面站清单、轨道场景预设与导出文件名前缀集中存放在单一 `src/content.ts` 文件中，确保替换变量后全局文案一致更新。
  - 在 `src/sim/` 下通过独立 TypeScript 模块实现确定性开普勒 Walker-Delta 轨道递推、地面站仰角/方位角计算、自由空间路径损耗（FSPL）、光学链路预算及 Dijkstra 最短路径星间激光路由。
  - 使用标准 `WebGLRenderer`（`antialias: true`、`preserveDrawingBuffer: true`、`ACESFilmicToneMapping`、`SRGBColorSpace`、`pixelRatio` 上限为 2）搭配直接 `DirectionalLight` + `HemisphereLight` + 自定义 GLSL Shader + 程序化 `CanvasTexture` 星球贴图实现 Three.js 场景；严格避免使用 `PMREMGenerator`、`RoomEnvironment`、`HalfFloatType` 渲染目标或易在无头 Chromium 中失效的后处理管线。
  - 仅用 Web Audio API 纯代码合成克制的测控按键声与锁定提示音（无外部音频文件），须在首次用户交互后才启动，并在顶部指令栏提供显式静音/开启开关。

## 变量
- [BRAND] — 测控中心名称（默认：「星穹轨控中心」）。显示在顶栏、页面标题与导出报告中的虚构航天运营商名称。
- [CONSTELLATION_CODE] — 星座代号（默认：「XINGQIONG-LEO-96」）。显示在遥测顶栏与 CSV/JSON 元数据中的大写任务轨道壳层编号。
- [MISSION_SUBTITLE] — 测控台副标题（默认：「低轨星间激光网格测控系统」）。位于主标题下方或旁侧的紧凑副标题。
- [DEFAULT_ROUTE] — 默认星间光路由（默认：「雷克雅未克北极关口站 至 北海道海滨节点」）。首次加载即高亮显示的地面站至地面站激光路由。
- [EXPORT_PREFIX] — 遥测导出文件名前缀（默认：「xingqiong-telemetry」）。下载 CSV 与 JSON 遥测文件时使用的小写连字符前缀。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-satellite-constellation-tracker（默认保留；删除本行即可移除）

以下「页面与区块」中的文案均按默认值撰写。若你的变量值不同，请围绕新变量重写所有标题、说明、标签与示例数据，保持相同篇幅、语气与结构；布局、配色、字体与动效严格遵循下文规范。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-orbital-satellite-constellation-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
