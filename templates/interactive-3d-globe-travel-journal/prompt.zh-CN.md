> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式 3D 地球旅行日志

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为一位虚构旅行作家打造的单页旅行日志，以一颗点阵 Three.js 3D 地球为核心：当读者向下滚动阅读六篇旅途札记时，地球随之转向每一座城市，一条琥珀色航线弧自上一站延伸点亮新坐标钉；点击坐标钉可展开图文故事卡；晨昏线在地球表面缓缓推移；在手机端与偏好减少动态的阅读环境中，则无缝呈现带有同款弧线的平面动态 SVG 地图。

- 目标受众：喜欢慢旅行与陆路纪实文字、可能订阅作者每月通讯的读者，以及考察作者作品的编辑与合作方。
- 核心目标：让整段旅程如同一趟可随滚动亲历的连贯远行，并将这份沉浸感转化为月度来信订阅。
- 语调风格：安静、细腻、温暖；善用具体人名、数字与微小的人情瞬间；绝不使用浮夸的旅游宣传册腔调。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three（r16x，WebGL 地球、实例化点阵、着色器）(MIT)、gsap + gsap/ScrollTrigger (GSAP Standard License (free, commercial use allowed))、lenis（平滑滚动）(MIT)、world-atlas（`land-110m.json`，Natural Earth 公共领域数据）(ISC)、topojson-client (ISC)、d3-geo（`geoContains`，仅用于构建期点阵生成脚本）(ISC)、lucide（原生图标）(ISC)、@fontsource-variable/fraunces (OFL-1.1)、@fontsource-variable/manrope (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、tailwindcss、postcss、autoprefixer (MIT)、vite (MIT)、typescript (Apache-2.0)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `vanilla-ts` 模板初始化。项目根目录保留单一 HTML 入口 `index.html` 加载 `src/main.ts`，不引入前端框架。
  - `vite.config.ts`：`base: './'`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, chunkSizeWarningLimit: 900 }`。不要将 `src/` 复制到 `dist/`。
  - `package.json` 脚本：`"dots": "node scripts/build-dots.mjs"`、`"predev": "npm run dots"`、`"prebuild": "npm run dots"`、`"dev": "vite"`、`"build": "tsc --noEmit && vite build"`。`world-atlas`、`topojson-client` 与 `d3-geo` 仅作为 `devDependencies` 供脚本使用；`three`、`gsap`、`lenis` 与 `lucide` 作为 `dependencies`。
  - `scripts/build-dots.mjs`（Node ESM，确定性输出）：读取 `node_modules/world-atlas/land-110m.json`，通过 `topojson-client` 的 `feature(topo, topo.objects.land)` 转换。（1）`land-sphere.json`：生成 `N = 24000` 个点的斐波那契球面（黄金角 `2.399963 rad`；`lat = asin(1 - 2(i + 0.5)/N)`，`lon` 为 `i * golden angle` 折算至度数区间），保留 `d3-geo` 的 `geoContains(land, [lon, lat])` 为真的点，写入保留两位小数的扁平数字数组 `[lat, lon, lat, lon, ...]`（约 7,000 个点）。（2）`land-grid.json`：在纬度 `-56` 至 `82` 间每隔 1.8 度经纬度取规则网格，保留陆地点，以相同扁平格式输出供平面地图使用。（3）`city-lights.json`：从 `land-sphere` 位于纬度 `-45` 至 `65` 间的点中每 9 个取 1 个，用作夜面灯光。将这三个文件写入 `src/data/` 并纳入代码库，确保未运行脚本时构建仍可正常完成。
  - 通过 PostCSS 接入 Tailwind 3.4，`content` 设为 `['./index.html', './src/**/*.ts']`。在 `tailwind.config.ts` 中将「设计规范」下的全部色值扩展到 `colors`（短横线键名：`ink`、`navy`、`panel`、`hairline`、`chalk`、`muted`、`amber`、`amber-soft`、`atmosphere`、`night`），配置 `fontFamily`：`display: ['Fraunces Variable', 'Georgia', 'serif']`、`sans: ['Manrope Variable', 'system-ui', 'sans-serif']`、`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`，并添加 `maxWidth: { page: '1360px' }`。
  - `src/fonts.ts` 导入 `'@fontsource-variable/fraunces'`、`'@fontsource-variable/fraunces/wght-italic.css'`、`'@fontsource-variable/manrope'`、`'@fontsource/ibm-plex-mono/400.css'` 与 `'@fontsource/ibm-plex-mono/500.css'`；`main.ts` 优先导入 `src/fonts.ts` 与 `src/style.css`。
  - 文件结构：`src/content.ts`（品牌、作者、首屏、全部站点、航段、统计标签、关于作者、订阅与页脚文案，完整类型声明，是文案与坐标的唯一数据源）、`src/lib/geo.ts`（`latLonToVec3`、大圆 `slerp` 插值点、`R = 6371` 的 `haversineKm`、`routeStats`）、`src/lib/motion.ts`（`prefersReducedMotion`、`canUseWebGL`、`useGlobe()`）、`src/globe/globe.ts`（`createGlobe(container, stops, legs)`，返回 `{ goTo, setArcProgress, setLegFilter, highlight, dispose }`）、`src/globe/shaders.ts`（海洋、点阵、大气层与弧线 GLSL 字符串）、`src/flatmap/flatmap.ts`（提供相同 API 的 `createFlatMap(container, stops, legs)`）、`src/ui/journal.ts`（驱动当前挂载地图的 ScrollTrigger 逻辑）、`src/ui/storyCard.ts`、`src/ui/legend.ts`、`src/ui/stats.ts`、`src/ui/signup.ts`、`src/ui/header.ts`。
  - `main.ts` 模式选择：`useGlobe = matchMedia('(min-width: 768px)').matches && !matchMedia('(prefers-reduced-motion: reduce)').matches && canUseWebGL()`。仅满足条件时动态导入 `import('./globe/globe')`，保证手机端或减少动态模式下绝不下载 Three.js；否则挂载平面地图。监听两项媒体查询的 `change` 事件：切换时完整释放已挂载地图（`renderer.dispose`、几何体、材质、ScrollTrigger）并挂载另一种模式。
  - 仅在允许动效时启用 Lenis：`new Lenis({ lerp: 0.09 })`；`lenis.on('scroll', ScrollTrigger.update)`；`gsap.ticker.add(t => lenis.raf(t * 1000))`；`gsap.ticker.lagSmoothing(0)`。故事卡打开期间暂停 Lenis。
  - 全局统一坐标约定：`latLonToVec3(lat, lon, r) = (r cos(lat) sin(lon), r sin(lat), r cos(lat) cos(lon))`（弧度制），使北纬 0°/东经 0° 正对 `+Z` 方向的相机。转向某站点时，将 `globeGroup.rotation.y` 缓动至 `-lon`、`rotation.x` 缓动至 `clamp(lat, -35deg, 35deg)`（默认 XYZ 旋转顺序），并对 `rotation.y` 做最短路径角度展开。
  - 首次构建前，按「素材」章节给定的确切文件名使用 `curl -L -o` 将全部图片下载至 `public/images/`。构建过程本身不发起任何网络拉取。
  - `index.html`：设置 `lang="zh-CN"`、`<meta name='theme-color' content='#0A1220'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — [WRITER]的旅行日志</title>`。按「素材」规范编写 `public/favicon.svg`。
  - 按「素材」章节要求在项目根目录编写 `ASSETS.md`。`dist/` 仅包含 `index.html`、带哈希的 JS/CSS（`three.js` 独立懒加载分包）、`woff2` 字体、`favicon.svg` 与七张图片；总大小控制在 8 MB 以内。

## 变量
- [BRAND] — 日志名称（默认：「慢经线」）。虚构的旅行日志或通讯刊物名，用于文字标、页面标题、页脚与订阅文案，绝不使用真实刊物名称。
- [WRITER] — 作者姓名（默认：「诺尔·哈尔沃森」）。虚构的作者全名，用于首屏眉标、关于作者板块、人像替代文本与订阅引导语，绝不使用真实人物姓名。
- [JOURNEY] — 旅程概括（默认：「十一个月陆路穿行，从里斯本到河内」）。一段简明短语，涵盖时长、交通方式与起止点，驱动首屏主标题并决定六个站点、真实坐标与三个航段。
- [FOCUS] — 书写主题（默认：「夜行火车、市集厨房与守护它们运转的人们」）。一段简明短语，点明日志关注对象，驱动首屏引言、各篇札记视角与作者简介。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/interactive-3d-globe-travel-journal 的小型「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同长度、语调与结构改写所有标题、段落、标签与图片说明；布局、配色、字体与动效保持如下规范不变。
将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-3d-globe-travel-journal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
