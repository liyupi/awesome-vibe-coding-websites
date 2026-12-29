> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 商业 3D 影视制作工作室官网

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程约束保持原样。

## 简介
为 [BRAND] 打造的暗黑战术感旗舰作品集官网——面向商业 3D 动效与产品影像制作公司，配备基于 Three.js 的实时程序化 WebGL 导演样片舞台（支持着色 / 白模 / 线框实时通道切换）、悬停逐帧搓擦商业案例库、分屏线框拆解实验室、四阶段制片管线示意图，以及交互式商业制片预算与周期估算器。

- 目标受众：品牌创意总监、硬科技与工业产品发布团队、创意代理商，以及筹拍旗舰级 3D 发布短片的制片人。
- 核心目标：在首屏即时展现硬核实时 3D 与材质光影功底，让制片人逐镜检视拓扑线框拆解，并在线测算真实的商业成片预算与排期。
- 语气风格：手术刀般精准、电影工业感、硬核战术遥测——纪律严明的制片工程美学，杜绝空洞的代理商辞藻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/syne`（600、700、800）、`@fontsource/space-grotesk`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600）。
  - 将工作室文案、3D 样片场景参数、4 部商业案例、制片管线阶段、报价系数与全球据点集中存放在 `src/content.ts`，并绑定 [BRAND]、[BRAND_SLUG]、[HEADLINE]、[PRIMARY_CTA] 与 [CONTACT_EMAIL]。
  - 在 `src/components/DirectorReelStage.tsx` 中使用 `THREE.WebGLRenderer({ antialias: true, alpha: false, powerPreference: 'default' })` 初始化渲染器——**严禁传入 `failIfMajorPerformanceCaveat: true`**——并用 `try/catch` 包裹上下文创建，一旦 WebGL 不可用自动降级至程序化 2D Canvas 3D 投影线框/着色渲染器，确保软件渲染环境下首屏画布绝不空白。
  - 组件卸载时完整释放 Three.js 几何体、材质与渲染器资源，并将 `pixelRatio` 限制在 `Math.min(window.devicePixelRatio, 2)`。

## 变量
- [BRAND] — 工作室名称（默认："隼动影像"）。虚构的商业 3D 影视制作工作室名称。
- [BRAND_SLUG] — 工作室标识（默认："kestrel-kinetics"）。用于样片编号与导出需求单页眉的小写标识符。
- [HEADLINE] — 首屏主标题（默认："为高规格产品发布，逐帧锻造触感级 3D 商业影像。"）。锚定于首屏遥测框内的展示主标。
- [PRIMARY_CTA] — 主行动按钮（默认："估算制片预算"）。导航栏与首屏的高亮荧光绿按钮文案。
- [CONTACT_EMAIL] — 制片人邮箱（默认："booking@kestrelkinetics.example"）。预算单导出与页脚展示的制片联络邮箱。
- [CREDIT] — 在页脚保留一行小字 "Template by VibeFather" 并链接至 https://vibefather.ai/t/commercial-3d-film-production-house（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与图示内容，保持相近篇幅、语气与信息结构；版式、色彩、排版与动效规则严格按规范保留。
请将全部文案、素材路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/commercial-3d-film-production-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
