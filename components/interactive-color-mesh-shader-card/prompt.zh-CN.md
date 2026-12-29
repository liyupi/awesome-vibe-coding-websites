> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互流彩网格着色器卡片

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局、交互与技术细节保持原样。

## 简介
为 [BRAND] 打造的纯粹极简暗场工作室舞台，铺展于全屏 `100dvh` 深邃玄黑曜石（`#040507`）画布之上，正中央以英雄级视觉比例（约 58% 焦点占比）悬浮呈现单个雕塑感 60fps 交互式 Canvas/WebGL 虹彩液态丝绸网格渐变卡片。卡片实时流畅响应指针速度平流牵引、点击/轻触绽放的扩散色散涟漪，以及带弹簧阻尼的 3D 光学高光棱边倾斜；卡面仅保留极度干净的排版读数（`[CARD_LABEL] · [SHADER_TAG]`）与位于卡片一角、轻点即可切换生成相位的种子微触发器。全屏无顶部导航栏、无常驻展开的参数/预设面板、无常驻代码栏、无页脚——仅在右下角静置一枚高度不超过 40px、默认收拢的暗色半透明悬浮胶囊（`Controls` + `Code`），点击展开玻璃态参数浮层（全站唯一统一的 4 套配色预设切换器、着色器流速/湍流/3D 倾斜滑块、手势解锁的 Web Audio 谐波音效开关）或右侧滑出的一键复制 TSX 代码抽屉，底层由干净解耦的独立 React 19 + Tailwind CSS 4 着色器组件驱动。

- 目标受众：需要在 React 中打造实时 WebGL/Canvas 交互着色器卡片、光学主视觉表面与触感生成式 UI 元素的前端创意开发者、设计工程师与产品团队。
- 核心目标：在纯净深黑曜石舞台正中央直呈 60fps 虹彩液态丝绸着色器卡片，让访客在首屏第一时间即可划动指针体验流速漩涡与 3D 光学棱边倾斜、任意点击激起扩散虹彩涟漪、轻点卡片角落切换生成种子、在收拢的玻璃浮层中实时调校预设与物理参数，并一键复制自包含的可复用 React TSX 模块。
- 视觉调性：美术馆级光学极简主义——深邃玄黑虚空、丝绒般流动的液态虹彩、刀锋般锐利的 1px 光学高光描边与零界面杂讯。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体均本地打包、零外部 CDN 请求。
  - 在 `src/index.css` 中定义 Tailwind CSS v4 `@import "tailwindcss";`、自定义 `@theme` 字体变量、深邃玄黑 `#040507` 基础舞台令牌、3D 透视卡片工具类、触控设备自动隐藏快捷键徽章的 `.kbd-chip` 规则（`@media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }`）以及 `prefers-reduced-motion` 降级样式。
  - 将项目清晰拆分为 20 个模块化 TypeScript 与 React 文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/shader.ts`、`src/data/palettes.ts`、`src/lib/glslShaders.ts`、`src/lib/webglRenderer.ts`、`src/lib/canvasFallbackRenderer.ts`、`src/lib/tiltPhysics.ts`、`src/lib/harmonicAudio.ts`、`src/lib/tsxGenerator.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useReducedMotion.ts`、`src/hooks/useShaderTelemetry.ts`、`src/components/ColorMeshShaderCard.tsx`、`src/components/StudioStage.tsx`、`src/components/FloatingStudioPill.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeSlideOverDrawer.tsx`。
  - 将独立可复用组件干净隔离在 `src/components/ColorMeshShaderCard.tsx` 中，提供完整 TypeScript 属性接口（`palette`、`seed`、`onCycleSeed`、`flowSpeed`、`turbulence`、`tiltDepth`、`rippleStrength`、`paused`、`label`、`shaderTag`、`seedLabel`、`onRipple`、`className`）且完全不含演示舞台外壳，方便开发者直接复制或导入使用。
  - 在 `src/lib/glslShaders.ts` 与 `src/lib/webglRenderer.ts` 中实现自定义 WebGL GLSL 片元着色器，包含多倍频域扭曲（domain-warped）液态丝绸平流算法、4 槽并发点击涟漪环形缓冲 Uniform、指针速度位移场以及细腻程序化光学胶片颗粒；同时在 `src/lib/canvasFallbackRenderer.ts` 中提供高 DPI 2D Canvas 流体网格自动回退渲染器，确保 WebGL 上下文不可用时视觉依然饱满流畅。
  - 将 [BRAND]、[CARD_LABEL]、[SHADER_TAG]、[SEED_LABEL]、[ACCENT_HEX] 以及 4 套精选色彩预设与 8 组确定性流场种子集中存放在 `src/content.ts` 与 `src/data/palettes.ts` 中，确保修改变量时实时着色器卡片与生成的复制 TSX 代码同步更新。

## 变量
- [BRAND] — 虚构着色器工作室品牌名（默认：「霓纬」）。用于页面文档标题与 TSX 接入示例中的简短虚构产品名。
- [CARD_LABEL] — 卡片表面排版主标题（默认：「霓纬流彩」）。锚定于雕塑感着色器卡片左下角表面的极简短标题。
- [SHADER_TAG] — 卡片表面帧率读数标签（默认：「60fps」）。紧邻 [CARD_LABEL] 显示的精炼技术读数（例如「霓纬流彩 · 60fps」）。
- [SEED_LABEL] — 卡片角落种子切换器前缀词（默认：「种子」）。与数字种子编号组合显示在卡片右上角可点击微触发器上的简洁标签。
- [ACCENT_HEX] — 主色瓣与主按钮强调色值（默认：「#3B82F6」）。应用于悬浮参数浮层激活态控件与复制 TSX 主按钮的电光强调色。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接指向 https://vibefather.ai/t/interactive-color-mesh-shader-card（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面描述；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/interactive-color-mesh-shader-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
