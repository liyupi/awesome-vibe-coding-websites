> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 产品发布页

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的值；其余内容全部保持不变。

## 简介
为 [BRAND] 推出的 [PRODUCT_TYPE] [PRODUCT_NAME] 打造一个单页、深色、电影感的 3D 产品发布页。底层是一个全视口固定的 three.js 画布，以程序化几何体实时渲染一盏台灯。HTML 区块依次从其上滚动经过：首屏、四个文案左右交替排布的功能章节（专注 Focus、暖光 Warm、夜灯 Night、节律 Rhythm）、一份极细线技术规格表，以及一个预订行动区。页面滚动进度通过固定关键帧表实时驱动台灯底座旋转、灯臂姿态、灯头俯仰、镜头推拉与灯光色温。台灯拥有体积光锥、泛光光晕（bloom halo）、漂浮微尘粒子与地面光斑。页面中每一处 UI 强调色均随台灯当前灯光颜色同步变幻。

- 目标受众：正在考虑是否预订 [PRODUCT_NAME] 的访客，核心人群为 [AUDIENCE]。该模板本身适用于希望通过动态交互展示实体硬件形态的硬件创业团队、众筹项目与工业产品设计师。
- 核心目标：用屏幕上的实时机械运动直观诠释产品功能：每一章节都将台灯切换至新的姿态与光色，随后以严谨精准的规格参数表提供支撑，最终以冷静、低压力的预订登记收尾（纯静态界面）。
- 语气风格：静谧、自信、精确。简短的陈述式标题、具体可感的数值，禁用感叹号与浮夸营销词。整体气质应如同电影片头字幕与工程数据手册的融合。

## 技术栈
- 框架：Vite 5 + TypeScript + three.js
- 样式：Vanilla CSS
- 依赖库：three (含 three/examples/jsm: EffectComposer, RenderPass, UnrealBloomPass, OutputPass, RoomEnvironment) (MIT), gsap (core + ScrollTrigger) (GSAP Standard License (free, commercial use allowed)), lenis (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), typescript (dev) (Apache-2.0), vite (dev) (MIT)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `vanilla-ts` 模板初始化项目，再运行 `npm i three gsap lenis @fontsource/space-grotesk @fontsource-variable/inter @fontsource/jetbrains-mono` 与 `npm i -D @types/three`。
  - `vite.config.ts`：`base: './'`、`build.sourcemap: false`、`build.outDir: 'dist'`、`build.assetsInlineLimit: 0`。不得将 `src/` 复制到 `dist/`。
  - `package.json` 脚本：`dev: vite`，`build: tsc && vite build`，`preview: vite preview`。
  - 文件结构：`index.html`、`src/main.ts`（启动入口、Lenis 与 ScrollTrigger 绑定）、`src/content.ts`（全部文案与变量值集中导出于单个对象）、`src/styles.css`（全部 CSS、自定义属性 token 与全部 `@keyframes`）、`src/scene/stage.ts`（渲染器、相机、后处理合成器、灯光、地面与渲染循环）、`src/scene/lamp.ts`（程序化台灯模型）、`src/scene/beam.ts`（体积光锥着色器、光晕精灵、微尘粒子、地面光斑）、`src/scene/keyframes.ts`（关键帧表与状态对象）、`src/ui/hud.ts`（实时 HUD 读数与 `--light` CSS 变量）。
  - 启动时从 `src/content.ts` 将全部 HTML 文案渲染进各区块容器（使用模板字符串），确保替换变量只需改动该文件。若变量值不同于默认值，请改写 `content.ts` 中的每一条标题、正文、指标与规格行以契合新产品，同时保持相同的篇幅与结构。
  - 在 `main.ts` 中一次性导入字体：`@fontsource/space-grotesk/500.css`、`/600.css`、`@fontsource-variable/inter`、`@fontsource/jetbrains-mono/400.css`、`/500.css`。
  - 注册 GSAP 插件：`gsap.registerPlugin(ScrollTrigger)`。由 `gsap.ticker` 驱动 Lenis（`gsap.ticker.add(t => lenis.raf(t*1000))`、`gsap.ticker.lagSmoothing(0)`、`lenis.on('scroll', ScrollTrigger.update)`）。Lenis 配置：`duration: 1.15`，缓动 `t => Math.min(1, 1.001 - Math.pow(2, -10*t))`。
  - 添加 `public/favicon.svg`：32×32 的 `#07080B` 圆角正方形，中心绘制 `#FFB547` 圆环（`r=8`，描边 `3`）及 3px 中心圆点。`<title>` 设为 `[PRODUCT_NAME] — [BRAND]`。
  - 在项目根目录编写 `ASSETS.md`，说明本站未使用任何第三方图片、图标、3D 模型或贴图文件，所有视觉均为代码生成，字体来自 Fontsource（OFL-1.1）。

## 变量
- [BRAND] — 品牌名称（默认：「科瓦光研」）。显示在页眉字标与页脚中的虚构公司名称
- [PRODUCT_NAME] — 产品名称（默认：「Sola One」）。本次发布的产品名称
- [PRODUCT_TYPE] — 产品品类（默认：「智能台灯」）。用于行文描述中的名词短语
- [PRICE] — 预订价格（默认：「¥1,799」）
- [SHIP_WINDOW] — 发货窗口（默认：「2027 年 3 月」）。显示在首屏眉标与预订区块中的预计发货年月
- [AUDIENCE] — 目标人群（默认：「在同一张书桌上工作、阅读与放松休憩的人」）。用于补全「专为……而造」的短语
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-product-launch-page（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与画面描述——保持相同的篇幅、语气与结构。布局、色彩、字体与动效维持不变。
将全部文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-product-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
