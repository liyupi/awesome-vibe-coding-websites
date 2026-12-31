> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 阿尔卑斯模型铁路微缩沙盘

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局、机械动效与交互细节保持不变。

## 简介
为虚构模型铁路工坊 `[BRAND]` 打造一座令人沉醉的博物馆级 Three.js 3D 桌面瑞士阿尔卑斯模型铁路沙盘与实时黄铜调度节流台，完整呈现虚构高山铁路线 `[LINE_NAME]`。访客可自由鉴赏安放于胡桃木展台上的立体微缩雪山景观：层叠积雪岩峰、阶梯云杉林、横跨冰川溪谷的多孔石砌高架桥、花岗岩隧道洞口，以及灯光温暖的木构山村车站 `[STATION_NAME]`。一列铰接式复古蒸汽机车（`[LOCOMOTIVE_NAME]`）牵引三节客车车厢，沿着弯曲环线与可切换避让支线平顺滑行，烟囱持续升腾程序化白雾蒸汽。访客可在暖纸触感调度台上操纵实时黄铜节流阀杆（前进 / 空挡 / 倒车与调速）、扳动道岔与臂板信号机、拉响黄铜蒸汽汽笛、丝滑切换「阿尔卑斯晨曦 / 金色晴日 / 星空灯火夜」三种光影氛围（夜间自动点亮机车探照灯光束与木屋暖窗），并在「高架桥全景」、「司机室第一人称」、「山村车站」与「自由环视」机位间穿梭，聆听纯代码 Web Audio 蒸汽节奏与汽笛拟音，自定义车站搪瓷站牌，并离线导出高清 3D 沙盘明信片 PNG。

- 目标受众：钟爱触感 3D 叙事与动态 Web Audio 工艺的设计师、创意开发者、微缩模型铁路爱好者与好奇访客。
- 核心目标：以充裕构图留白呈现一打开即鲜活驰骋的桌面级阿尔卑斯铁路视觉奇观，并配以清晰直观的调度台，全程零遮挡浮层、零外部素材依赖。
- 气质基调：温润传世手作匠心、怀旧瑞士高山旅行海报韵味与俐落精准的调度台质感——灵动而克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 配置 `vite.config.ts`：`base: './'`、`build.sourcemap: false`、`minify: 'esbuild'`。
  - 将所有可编辑铁路名称、站牌文字、机车信息、氛围光影描述、机位预设元数据与明信片副标题集中保存在单一 `src/content.ts` 文件中。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：`Fraunces`（500、600、700）、`Plus Jakarta Sans`（400、500、600、700）与 `JetBrains Mono`（400、500、600）。
  - 初始化 Three.js `WebGLRenderer`：`{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }`，DPR 上限为 `Math.min(window.devicePixelRatio, 2)`，启用 `THREE.SRGBColorSpace`、`THREE.ACESFilmicToneMapping`（`exposure 1.12`）与 `THREE.PCFSoftShadowMap`。
  - 关键 WebGL 兼容性红线：严禁使用 `PMREMGenerator`、`HalfFloatType`/`FloatType` 渲染目标、`EffectComposer` 后处理或 `MeshPhysicalMaterial.transmission` 折射通道（在软件 WebGL / SwiftShader 下极易黑屏）。严格通过程序化 `CanvasTexture` 贴图、夜间自发光强度、柔和叠加体积光锥与多光源影棚布光来呈现石砌拱桥、木构墙面、拉丝黄铜、深红漆面、积雪光泽、冰川溪流与温暖夜窗。
  - 构建确定性 `CatmullRomCurve3` 轨道样条（主环线 + 平滑分岔山村避让支线）并采用弧长参数化，确保机车与 3 节挂接车厢在弯道、石砌高架桥、隧道口与道岔交汇处严丝合缝地顺滑摆动，绝不脱轨或穿模。
  - 在 `src/audio/railwayAudio.ts` 中纯代码使用 Web Audio API 合成随车速同步的蒸汽喷吐节拍、怠速锅炉嘶鸣、轨缝敲击声、道岔切换咔哒声与双音黄铜汽笛；仅在首次用户交互后惰性创建或恢复 `AudioContext`，确保页面首屏加载零控制台报错或自动播放警告。
  - 组件卸载时妥善释放所有 Three.js 几何体、材质、程序化贴图、`ResizeObserver` 与动画帧循环，并严格响应 `prefers-reduced-motion`。

## 变量
- `[BRAND]` — 工坊名称（默认：「雪峰铁道模型坊」）。展示于顶栏、胡桃木底座黄铜铭牌与明信片导出的虚构微缩铁路工坊名。
- `[LINE_NAME]` — 铁路线路名（默认：「云脊窄轨山口线」）。展示于调度台标题与轨道示意图的虚构高山铁路线。
- `[STATION_NAME]` — 山村车站名（默认：「桦谷村站」）。绘制于 3D 木构车站搪瓷站牌与轨道简图上的虚构山村地名。
- `[LOCOMOTIVE_NAME]` — 蒸汽机车名（默认：「7 号雪绒花蒸汽机车」）。不含任何公历年份的虚构复古蒸汽机车编号与名称。
- `[POSTCARD_CAPTION]` — 明信片副标题（默认：「桌面阿尔卑斯铁路与石砌高架桥 — 1:87 微缩比例」）。印制于导出纪念明信片底部的副标题。
- `[CREDIT]` — 在页脚保留一行精巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-alpine-model-railway-diorama（默认保留；删除此行即可移除）。

下方「页面与区块」中的文案均按上述默认值编写。如果你修改了变量，请按相同篇幅、语气与结构重写所有标题、段落、标签与画面铭文，同时完整保留布局、配色、字体与动效。
请将所有文案、资源路径与链接统一保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-miniature-alpine-model-railway-diorama?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
