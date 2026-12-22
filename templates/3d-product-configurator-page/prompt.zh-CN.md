> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 产品配置器页面

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余所有规范保持不变。

## 简介
为 [BRAND] 的 [PRODUCT_NAME] [PRODUCT_TYPE] 打造的单页 3D 产品配置器。页面核心是一个固定在视口内的摄影棚级舞台，中央摆放大型程序化 3D 耳机模型：支持拖拽旋转，选择双色机身涂装、耳罩材质以及实时绘制到耳罩金属铭牌上的个性化镌刻文字；总价通过机械里程表式滚动数字实时重算。向下滚动时，舞台保持吸顶，耳机逐步拆解为八个带标注的独立部件，随后重新合拢；紧接着呈现核心亮点、分组规格表、用户评价、常见问题与实时配置摘要。点击「加入购物车」会打开侧边抽屉，并附上当前完整配置方案的实时画面快照。

- 受众：[AUDIENCE]，希望在支付 [BASE_PRICE] 或更高价格前，清晰看到所购产品的每一处细节并按个人喜好定制。
- 目标：引导访客定制一副专属耳机并加入购物车，同时通过爆炸拆解视图与详实规格表证明其做工品质与可维修性。
- 语气：冷静、精准、务实，如同一间标注清晰的工坊。短句表达、真实数字、杜绝浮夸修饰词；技术标签使用等宽字体，用户评价保留生活温度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react@18 + react-dom@18 (MIT)、three@0.169.0 (MIT)、@react-three/fiber@8.17（v8 分支，适配 React 18）(MIT)、@react-three/drei@9.121（Environment、Lightformer、ContactShadows、Html、Line、RoundedBox）(MIT)、gsap@3.12+ 搭配 ScrollTrigger（GSAP Standard License，免费且允许商用）、zustand@4.5 (MIT)、lucide-react (ISC)、tailwindcss@3.4 + postcss + autoprefixer (MIT)、vite@5 + @vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/instrument-serif (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。单页应用：项目根目录 `index.html`，入口为 `src/main.tsx`。`<title>` 为 `「[PRODUCT_NAME] · [BRAND] — 定制你的专属耳机」`。Favicon：`public/favicon.svg`，32×32 SVG，实心 `#17181B` 圆形内嵌距边缘 7px 的 3px `#F3F1EC` 圆环（无字母、无标志）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, chunkSizeWarningLimit: 1600 }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中以 kebab-case 扩展全部设计色板（`paper`、`stage`、`stage-edge`、`surface`、`surface-2`、`ink`、`muted`、`line`、`line-strong`、`footer`、`footer-text`），外加 `accent: 'rgb(var(--accent) / <alpha-value>)'`。`fontFamily`：`display` `['Bricolage Grotesque Variable', 'system-ui', 'sans-serif']`、`sans` `['Inter Variable', 'system-ui', 'sans-serif']`、`mono` `['JetBrains Mono', 'ui-monospace', 'monospace']`、`serif` `['Instrument Serif', 'Georgia', 'serif']`。`maxWidth` `container: '1200px'`。
  - `src/index.css`：引入 `@tailwind base/components/utilities`；`:root { --accent: 53 87 212; }`（石墨灰主题色，以空格分隔 RGB）；`body` 背景 `#F3F1EC`、文字 `#17181B`、字体 Inter、`-webkit-font-smoothing: antialiased`；`.tabular { font-variant-numeric: tabular-nums }`；拖拽提示与滚动引导的关键帧动画定义在此处；在 `@media (prefers-reduced-motion: reduce)` 块中禁用上述动画。
  - `src/fonts.ts` 导入 `@fontsource-variable/bricolage-grotesque`、`@fontsource-variable/inter`、`@fontsource/jetbrains-mono/400.css`、`@fontsource/jetbrains-mono/500.css`、`@fontsource/instrument-serif/400.css` 与 `@fontsource/instrument-serif/400-italic.css`；在 `src/main.tsx` 首行引入。
  - 目录结构：`src/content.ts`（带完整类型定义，收纳全部文案、选项、加价差额、规格行、部件标签、评价、FAQ 条目与页脚信息）、`src/lib/brand.ts`（`brandSlug` 将 `[BRAND]` 转为小写并把非字母数字字符替换为 `-`；支持邮箱 `email = 'care@' + brandSlug（去除连字符，若为中文则使用拼音或品牌英文代称）+ '.com'`；`basePrice` 为 `[BASE_PRICE]` 中的数字解析值）、`src/lib/price.ts`（根据当前配置计算总价与明细行）、`src/lib/useReducedMotion.ts`（`matchMedia` Hook）、`src/store/config.ts`、`src/store/cart.ts`、`src/store/scene.ts`、`src/three/`（`Headphones.tsx`、`parts/*.tsx`、`materials.ts`、`engravingTexture.ts`、`knitTexture.ts`、`StageCanvas.tsx`、`Labels.tsx`、`useDragRotate.ts`）、`src/components/`（`Header`、`Stage`、`ConfiguratorPanel`、`PriceOdometer`、`FeatureStrip`、`Specs`、`Reviews`、`Faq`、`BuildBand`、`Footer`、`CartDrawer`、`MobileBuyBar`）。
  - 使用 zustand 管理状态：`config` store `{ colorId: 'graphite', cushionId: 'leather', engraving: 'For long nights', engraveStyle: 'serif', setters }`；`cart` store `{ items: CartItem[], open: boolean, add(config, thumbnail), setQty(id, n), remove(id), openDrawer(), closeDrawer() }`，添加完全相同的配置（涂装、耳罩、镌刻文本与字体均一致）时递增数量而非新增一行；`scene` store `{ phase: 'configure' | 'inside' | 'after', setPhase }`，仅在阶段切换时写入。滚动进度 `p` 与爆炸系数 `e` **不作为** React 状态存储：保留在 `src/store/scene.ts` 的可变模块对象 `sceneRef = { p: 0, e: 0 }` 中，由 `ScrollTrigger` 写入、由 `useFrame` 读取。
  - 在 `src/main.tsx` 中注册一次 ScrollTrigger（`gsap.registerPlugin(ScrollTrigger)`）。字体加载完成后（`document.fonts.ready`）及窗口 resize 时调用 `ScrollTrigger.refresh()`；卸载时销毁全部触发器。
  - Canvas 配置：`<Canvas dpr={[1, 2]} gl={{ antialias: true, alpha: true, preserveDrawingBuffer: true }} camera={{ fov: 32, position: [0, 0.15, 6.2], near: 0.1, far: 50 }} onCreated>` 中设置 `gl.toneMapping = ACESFilmicToneMapping`、`toneMappingExposure = 1.0`、`outputColorSpace = SRGBColorSpace`。画布背景透明，舞台背景由 CSS 渲染。通过小型引用模块（`src/three/glRef.ts`）向「加入购物车」处理函数暴露 `gl`、`scene` 和 `camera`，以便在 Canvas 组件树外截取快照。
  - 严禁使用 drei 的 Environment 预设或外部 HDRI 文件（会从 CDN 下载）。布光仅使用「设计规范 → 图像与视觉」中描述的 Lightformer 灯光阵列与两盏基础光源。
  - `package.json` 脚本：`dev` 为 `'vite'`、`build` 为 `'tsc -b && vite build'`、`preview` 为 `'vite preview'`。

## 变量
- [BRAND] — 品牌名称（默认："奥梵声学"）。虚构音频品牌。用于页眉文字标、`<title>`、页脚、客服邮箱（`care@` + 去除连字符的 `brandSlug` + `.com`，如 `care@orvane.com`）与购物车明细。严禁使用任何真实耳机或消费电子品牌。
- [PRODUCT_NAME] — 产品型号名（默认："轻鸥 Tern"）。简短的虚构型号名，一至两个词。作为舞台上的超大 H1 标题，并出现在价格摘要、购物车条目、部件拆解标题与配置汇总条中。严禁使用真实型号名。
- [PRODUCT_TYPE] — 产品类型（默认："无线头戴式耳机"）。驱动舞台眉标、画布 `aria-label` 与规格侧重点。3D 模型始终为头戴包耳式耳机，因此请保持为某类头戴式耳机（监听、游戏、儿童、差旅、DJ 等）。
- [BASE_PRICE] — 基础售价（默认："$329"）。带 `$` 符号的美元整数。解析为基础价，各项定制加价（涂装 `+$20`、耳罩 `+$15` / `+$25`、镌刻 `+$15`）在此基础上累加。仅在差额比例明显失调时调整加价幅度。
- [AUDIENCE] — 目标人群（默认："每天长时间佩戴耳机的人：剪辑师、夜班工作者与远程开发者"）。决定舞台副标题、亮点侧重点、三位评价者身份与 FAQ 回答口吻。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-product-configurator-page（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与描述，保持相近的篇幅、语气与结构；布局、色彩、字体与动效规范保持不变。
将全部文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块分键组织，便于日后不改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-product-configurator-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
