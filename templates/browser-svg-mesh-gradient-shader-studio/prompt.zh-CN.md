> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# WebGL 弥散网格渐变着色器工作台

请严格按照下方规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持一致。

## 简介
构建面向 [TARGET_AUDIENCE] 的零后端浏览器 60fps WebGL 动态极光弥散网格渐变与生成式背景着色器工作台 [BRAND]。首屏直接铺展全幅自定义 GLSL 片元着色器舞台并默认载入 [DEFAULT_PRESET] 色彩和谐预设，支持在实时画布上直接拖拽 6 枚光学色彩控制节点、透过深色磨砂玻璃控制面板实时调节流体湍流、扭曲尺度、色彩融合、胶片颗粒、丝绸高光与动态节拍、内置 12 套博物馆级色彩和谐预设与液态插值切换、提供带实时 WCAG 对比度检测的界面叠层预览模式，并支持浏览器本地一键导出 4K PNG、60fps 无缝循环 WebM 视频、纯 CSS 降级代码以及独立 GLSL/React 组件源码，同时具备 `localStorage` 本地自动持久化。

- 目标受众：产品设计师、品牌设计团队、视觉总监与创意前端工程师，用于打造高质感主视觉背景着色器、数字壁纸与动态氛围画布。
- 核心目标：无需配置任何服务器，在浏览器内提供触感流畅的实时弥散网格渐变雕塑体验以及开箱可用的生产级媒体与代码导出。
- 整体气质：电影级磨砂玻璃创意工坊——画廊级色彩克制感、半透黑曜玻璃控件、精密触觉交互，零冗余干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下正常加载且 `dist/` 不含 Source Map。
  - 在 `src/main.tsx` 中直接引入自托管字体 `@fontsource/syne`（600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（`Syne`）、`sans`（`Inter`）、`mono`（`JetBrains Mono`），并配置半透深色玻璃质感与细丝折射描边工具类。
  - 将所有可编辑文案、品牌元信息、12 套精选色彩和谐预设、界面叠层预览示例文本及控件标签集中维护在单一 `src/content.ts` 文件中，更换 [BRAND] 或预设仅需编辑该文件。
  - 在 `src/lib/` 下清晰拆分着色器与导出模块：`shaderTypes.ts`（节点、Uniform 与预设类型）、`webglEngine.ts`（自定义 WebGL2/WebGL1 渲染器，开启 `preserveDrawingBuffer: true`，内置周期性无缝循环单纯形域扭曲、丝绸高光辉映与胶片颗粒，并在无 WebGL 时自动降级至 Canvas 2D 弥散网格渲染）、`harmony.ts`（色彩理论和谐调色板生成与 WCAG 相对亮度对比度计算）与 `exporters.ts`（离屏 4K PNG 渲染器、60fps 循环 WebM `MediaRecorder` 录制器、纯 CSS 多层径向渐变降级生成器与独立 GLSL + React TSX 代码生成器）。
  - 使用基于 [BRAND_SLUG] 派生的键名（如 `<BRAND_SLUG>:studio:v1`）将工作台状态自动持久化至 `localStorage`，支持完整撤销/重做历史（最多 30 步快照）与一键重置。
  - 严格遵循 `prefers-reduced-motion`：当用户开启减弱动态效果时，默认以柔和静止或超缓节拍启动，同时保留全部节点拖拽、预设切换与导出功能。

## 变量
- [BRAND] — 工作台品牌名称（默认：「光网色研」）。显示于顶部磨砂玻璃栏与页面标题的虚构创意工具品牌。
- [BRAND_SLUG] — URL 与导出文件名标识（默认：`guangwang-lab`）。用于导出文件名与 `localStorage` 存储键的小写连字符标识。
- [DEFAULT_PRESET] — 默认色彩和谐预设（默认：「午夜极光」）。首屏首次渲染时激活的精选预设名称。
- [TARGET_AUDIENCE] — 核心创意受众（默认：「产品设计师与创意工程师」）。说明该着色器工作台服务的目标人群。
- [CREDIT] — 在底部保留精致小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/webgl-mesh-gradient-shader-studio（默认保留；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请同步改写所有标题、段落、标签与示例文案，保持同等篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需触碰组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-svg-mesh-gradient-shader-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
