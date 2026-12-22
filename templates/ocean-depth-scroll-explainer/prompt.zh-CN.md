> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海洋深度滚动讲解页

严格按照以下说明构建此网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造一个名为 [TITLE] 的单页交互式科普讲解网站：通过一次超长的垂直滚动，带领读者穿越 [SUBJECT]，从 0 m 的海面一直下潜至 [ZONES] 最后一个分带的底部。首屏全屏导览展示海面水线。随后进入下潜主体区块，将滚动进度直接映射为深度：[ZONES] 中的每个分带均分相同的滚动距离，且每个分带内部按线性计算深度。固定定位的深度仪实时显示米数读数、分带名称、光照、水压与温度。页面背景色根据深度从阳光通透的青蓝色平滑插值至近乎纯黑。每个分带包含两段简短的衬线体章节文案，交替在页面两侧淡入淡出。前三个分带穿插六张真实的 NOAA 公有领域照片作为装裱图版，并随海水变暗逐步降低饱和度与亮度。画布实时绘制海雪、水面光柱、水母、灯笼鱼群、会对光标作出反应的鮟鱇鱼，以及底部的海底地形。页面终章落在海底，展示一只发光生物，访客按住屏幕任意位置即可让它迸发光芒，随后显现参观信息与返回海面的按钮。纯静态网站，无后端，无音频。

- 目标受众：小型海洋科学中心的访客、9–14 岁的学校班级及教师，以及使用手机或电脑浏览的好奇成年人；也适合希望将分层主题（海洋、大气层、岩层）呈现得更具实体感的科学中心、博物馆、教师与科普作者。
- 核心目标：让读者「感受到」而非仅仅「读到」海洋的尺度——读完后能记住各个海洋分带的名称、大致深度范围以及每个分带一条令人难忘的科学事实，并萌生亲临 [BRAND] 深海展厅参观的意愿。
- 语气风格：克制、精准、略带诗意。使用简短的陈述句和真实数据，不用感叹号，不做夸张渲染。标题如优秀博物馆的展签，正文则是平实准确的一两句科普。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：原生 CSS，CSS 自定义属性
- 依赖库：gsap 3（core + ScrollTrigger）（GSAP Standard 'no charge' license）、lenis（MIT）、vite（MIT）、typescript（Apache-2.0）、@fontsource-variable/fraunces（OFL-1.1）、@fontsource-variable/manrope（OFL-1.1）、@fontsource/dm-mono（OFL-1.1）
- 构建命令：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `vanilla-ts` 模板初始化项目。不引入任何 UI 框架。单页结构：`index.html` 与 `src/main.ts`。
  - `vite.config.ts`：`base: './'`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 目录结构：`src/content.ts`（所有文案、ZONES 列表、章节、图版、署名信息）、`src/depth.ts`（滚动→深度映射、色彩色标、光照/水压/温度计算函数）、`src/scene/`（`Ocean.ts` 画布循环、`Snow.ts`、`Shafts.ts`、`Jelly.ts`、`Lanternfish.ts`、`Angler.ts`、`Seafloor.ts`、`Glow.ts`）、`src/ui/`（`Intro.ts`、`Gauge.ts`、`Chapters.ts`、`Plates.ts`、`Finale.ts`、`Cursor.ts`）、`src/styles.css`。
  - 字体配置：在 `src/main.ts` 中导入 `'@fontsource-variable/fraunces'`、`'@fontsource-variable/fraunces/wght-italic.css'`、`'@fontsource-variable/manrope'`、`'@fontsource/dm-mono/400.css'` 与 `'@fontsource/dm-mono/500.css'`。CSS 字体族设为 `'Fraunces Variable'`、`'Manrope Variable'`、`'DM Mono'`，分别搭配 `serif` / `sans-serif` / `monospace` 回退字体。
  - 平滑滚动：`new Lenis({ lerp: 0.085, wheelMultiplier: 0.9, smoothWheel: true })`；`lenis.on('scroll', ScrollTrigger.update)`；`gsap.ticker.add(t => lenis.raf(t * 1000))`；`gsap.ticker.lagSmoothing(0)`；`gsap.registerPlugin(ScrollTrigger)`。在 `prefers-reduced-motion` 下不创建 Lenis，改用原生滚动。
  - `src/content.ts` 中的 ZONES 解析：按 `', '` 拆分 `[ZONES]`，每项格式为 `'Name start–end'`（支持短横线或连接号），解析为以米为单位的 `{ name, start, end }`。校验各分带首尾连续且从 `0` 开始；`MAX` 为最后一个分带的 `end`。页面支持 3 至 6 个分带。
  - 区块高度在加载时按 `window.innerHeight` 设为像素值，且仅在视口宽度变化时重新计算（避免移动端地址栏伸缩导致页面跳动）：`#intro = 1 × vh`，`#dive = N × 3.6 × vh`（`N` 为分带数量），`#finale = 1.8 × vh`。
  - 照片存放于 `public/images/`，文件名严格遵循「素材」一节规定，并以相对路径引用（`'./images/plate-1-kelp-canopy.jpg'`）。构建前在项目根目录生成 `ASSETS.md`。
  - 所有颜色均定义为 `src/styles.css` 中 `:root` 的 CSS 自定义属性，并在 `src/depth.ts` 中镜像一份供画布绘制与颜色插值使用。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、`woff2` 字体文件、`favicon.svg` 及六张照片（总计约 3 MB），整体控制在 20 MB 以内。

## 变量
- [BRAND] — 机构或项目名称（默认：「潮井海洋实验室」）。显示在左上角、首屏眉标、终章文案及 `<title>` 中。
- [TITLE] — 下潜主题标题（默认：「六千米 深海」）。2 至 4 个词；首屏展示时最后一个词单独换行并设为斜体。
- [SUBJECT] — 读者穿越的下潜对象（默认：「公海大洋」）。嵌入句子中使用的短语，例如「深海海沟」。
- [ZONES] — 从上至下的海洋分带及米制深度范围（默认：「透光带 0–200, 暮光带 200–1000, 午夜带 1000–4000, 深渊带 4000–6000」）。3–6 个连续分带，首带从 0 开始，末带终点即最大深度；每个分带撰写两段章节。
- [VISIT_LINE] — 实用参观信息：地点、开放时间、票价（默认：「深海展厅，哈尔登港盐水码头 14 号 · 周二至周日 10:00–17:30 · 成人 14 美元，16 岁以下免费」）
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/ocean-depth-scroll-explainer 的小号「Template by VibeFather」署名链接（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按新的主题重写所有标题、段落、标签与图片说明——保持相近的长度、语气与结构；布局、配色、字体与动效规范保持不变。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ocean-depth-scroll-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
