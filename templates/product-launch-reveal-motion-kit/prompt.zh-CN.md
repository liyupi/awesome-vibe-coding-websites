> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品发布预告动效套件

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余规范保持不变。

## 简介
构建一套高冲击力的 **12 场景产品发布视频动效套件**，全方位呈现「[PRODUCT_NAME]」（核心主张「[HERO_CLAIM]」，关键实证「[METRIC_BADGE]」）。界面采用三栏式导演工作站布局，并在底部叠加 **多场景成片序列编排器（Multi-Scene Reel Sequencer）**，用户既可单独检视任意场景，也可将 3–4 个场景串联为 12 秒无缝转场发布预告片。内置 **12 个确定性 60fps 程序化 Canvas 场景**（纯程序绘制锐利的模拟应用窗口、数据仪表盘、移动端画框、光标动画与动态排版，杜绝破图）：(1) **3D 透视浏览器推镜入场（3D Perspective Browser Dolly-In）**；(2) **三机移动端扇形展开（Three-Phone Mobile Fan-Out）**；(3) **磁吸光标点击与功能聚光缩放（Magnetic Cursor Click & Feature Spotlight Zoom）**；(4) **Bento 功能网格级联浮现（Bento Feature Grid Cascade）**；(5) **分屏前后速度对比（Split Before/After Speed Comparison）**；(6) **超大实证指标重击落位（Big Metric Proof Slam）**（突出展示 `[METRIC_BADGE]`）；(7) **命令面板键入演示（Command Palette Typing Demo）**；(8) **全球边缘网络脉冲地图（Global Edge Network Pulse Map）**；(9) **用户评价引述动态卡片（Testimonial Pull-Quote Kinetic Card）**；(10) **生态集成轨道环（Integration Orbit Ring）**；(11) **定价方案卡片扫光呈现（Pricing Reveal Card Sweep）**；(12) **品牌标识与网址落版定格（Logo & URL End-Card Lockup）**。支持产品名称/主标语/强调色实时定制、`16:9 / 9:16` 画幅切换、可选 Web Audio 合成的呼啸/低音转场音效、**导出 60fps WebM**、**导出 2x PNG**，以及 **HTML+GSAP / Remotion TSX / AI 提示词** 一键复制。

- 受众：独立开发者、新品发布团队、SaaS 营销人员与动效工程师。
- 目标：让任何创始人都能快速生成精致且高转化的发布预告片，或将确定性场景代码直接导入 Remotion/HyperFrames。
- 语气：硅谷发布会预告片级精密度——深邃曜黑丝绒底色、利落的翠绿与钴蓝聚光扫影、锐利精致的 UI 样机展示。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 架构拆分为 18 个以上模块化文件，覆盖 `src/scenes/`（`launchScenes.ts` 12 个纯确定性 `renderSceneAt(ctx, w, h, t, cfg)` 渲染器，内置丰富的矢量 SaaS/移动端/仪表盘图形；`reelSequencer.ts` 多场景交叉叠化引擎；`codeExport.ts` GSAP 与 Remotion 生成器）、`src/audio/`（`trailerSfx.ts` 克制的 Web Audio 上升音与点击音效）、`src/export/`（`webmExport.ts`）以及 `src/components/`（`SceneRack.tsx`、`DirectorMonitor.tsx`、`SequencerStrip.tsx`、`BrandInspector.tsx`）。
  - 初始默认编排好 3 个场景序列，并将播放头停在场景 1 的入场中段（`t=0.55`），使首屏视口即刻呈现旗舰级 SaaS 预告片观感。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用干净的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），绝不在源码任何位置写入外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零受保护商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式布局。

## 变量
- [PRODUCT_NAME] — 产品名称（默认：「极速边云」）。贯穿全部 12 个发布场景展示的品牌名
- [HERO_CLAIM] — 核心发布主张（默认：「数秒部署边缘应用」）。预告片主标语
- [METRIC_BADGE] — 核心实证指标（默认：「构建提速 10 倍」）。重点性能数据徽标
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/product-launch-reveal-motion-kit（默认：是；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如你替换了变量值，请按同等篇幅、语气与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/product-launch-reveal-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
