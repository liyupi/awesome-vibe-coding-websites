> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 玻璃浏览器舞台揭示动效

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局、动效与工程约束保持原样。

## 简介
面向 [BRAND] 打造的独立原子化 60fps 动效工作室，纯粹聚焦于单一标志性的 3D 半透明玻璃浏览器揭示动效。页面加载后，承载 [VIEWPORT_URL] 与 [STAGE_HEADLINE] 的无边框光学玻璃视口即刻以 60fps 穿越 3D 透视空间顺滑升起，伴随对角镜面高光扫掠、分层视差 UI 卡片以及柔和的地面焦散光影。用户可实时切换视口内 UI 场景、编辑文案、调校玻璃色散配色与 3D 运镜物理参数，离线一键导出 60fps WebM 视频或 2x 透明背景 PNG 画面，并复制干净的多引擎动效代码。

- 目标受众：为产品发布短片、社交平台预热视频及融资演讲制作 3D 玻璃浏览器揭示镜头的数字产品设计师、SaaS 创始人、动效创作者与独立开发者。
- 核心目标：提供开箱即用、确定性 60fps 的 3D 玻璃视口工作室，让创作者在数秒内完成运镜艺术指导、视口 UI 场景切换、离线透明 PNG 或 60fps WebM 导出以及多引擎代码提取。
- 视觉与文案气质：光学暗房级影院仪器——通透玻璃折射、利落精准的工作室人机交互、零冗余营销页堆砌。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/outfit (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 以及 `build: { sourcemap: false, minify: 'esbuild' }`，确保自包含静态 CDN 托管。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/outfit`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并等待 `document.fonts.ready` 就绪，确保离屏 UI 画布纹理精准渲染内置字体。
  - 将应用拆分为不少于 18 个模块化 TypeScript 与 React 文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/motion.ts`、`src/engine/easings.ts`、`src/engine/matrix3d.ts`、`src/engine/uiTexturePainter.ts`、`src/engine/glassShaders.ts`、`src/engine/webglGlassRenderer.ts`、`src/engine/canvasFallbackRenderer.ts`、`src/engine/exporter.ts`、`src/engine/codeGenerator.ts`、`src/engine/soundEngine.ts`、`src/hooks/useMotionClock.ts`、`src/components/TopBar.tsx`、`src/components/CinemaStage.tsx`、`src/components/TimelineScrubber.tsx`、`src/components/ParameterSidebar.tsx` 以及 `src/components/CodeDrawer.tsx`。
  - 在离屏 Canvas2D 缓冲层（`uiTexturePainter.ts`）绘制锐利 2x 半透明浏览器 UI 画面，再通过 WebGL2（初始化配置 `alpha: true, antialias: true, preserveDrawingBuffer: true`）渲染 3D 透视运镜、斜切色散玻璃边沿、对角镜面高光扫掠、Z 轴视差内层卡片及地面焦散微光；若运行环境不支持 WebGL2，自动切换至确定性 Canvas2D 3D 投影回退管线。
  - 全部视觉计算严格由归一化确定性进度 `t in [0, 1]` 驱动，保证 60fps 实时播放、时间轴手动拖拽、60fps WebM 实时录制与 2x 透明 PNG 截取完全逐帧一致。
  - 将所有默认文案、UI 场景预设与光学玻璃色板集中存放于 `src/content.ts`；所有锚点均使用 `href="#"`（严禁 `href="./"`），并确保应用源码及生成的代码片段中彻底杜绝任何外部 CDN URL 字符串。

## 变量
- [BRAND] — 工作室品牌名（默认值：「棱境舞台」）。显示于顶部工具栏几何棱镜徽标及 HTML 标题中
- [VIEWPORT_URL] — 玻璃浏览器地址栏标签（默认值：「app.prismstage.io/workspace」）。显示在 3D 视口顶部磨砂地址胶囊内的文字
- [STAGE_HEADLINE] — 视口内主标题（默认值：「数秒内部署空间级发布预览」）。渲染于 3D 半透明浏览器画布核心区域的主标题
- [STAGE_BADGE] — 视口内状态徽章（默认值：「实时构建引擎」）。位于视口主标题上方的精炼微标签
- [STAGE_SUBTITLE] — 视口内副标题（默认值：「零配置跨边缘节点即时预览分支构建」）。展示在玻璃浏览器主标题下方的说明文案
- [CREDIT] — 在页脚或代码抽屉底部保留小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-glass-browser-stage-reveal-motion（默认值：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与信息结构重写每一处标题、标签与说明文字；布局、色彩、字体与动效规范保持不变。
请将所有文案、资源路径与链接集中存放在单个内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-glass-browser-stage-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
