> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 游猎营地网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
为一家奢华野奢游猎营地构建单页营销网站：以黄金时刻电影感视觉为基调（赭石金、橄榄绿、炭黑与温润胶片颗粒），包含全出血暮色稀树草原首屏、杂志风保护区横幅带、晨昏光影下的帐篷套房画廊、纵贯营地一日生活的垂直时间轴、附带示例价格的游猎驱车与体验卡片、分季房价表以及纯前端预订咨询表单。

- 目标受众：野奢游猎营地、帐篷露营地、荒野隐居酒店及为其建站的设计工作室，以及生态摄影游猎与探险机构。
- 目标：先传递心境——金色落日、辽阔空间与静谧——再让行程规划笃定从容：浏览套房、沉浸体验营地一日、看清季节与房价，并留下出行意向。
- 语气风格：沉静、温暖、不疾不徐；像一本精准克制的野外考察笔记，用简短陈述句传达光影与留白之下的奢华，绝不使用堆砌浮夸的最高级形容词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：tailwindcss (MIT), motion (MIT), lucide-react (ISC), @fontsource/fraunces (OFL), @fontsource/work-sans (OFL)
- 构建：`npm run build` → 输出静态文件到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 `npm create vite@latest safari-lodge-website -- --template react-ts` 初始化项目；添加 `tailwindcss@3.4`、`postcss` 与 `autoprefixer` 为开发依赖；添加 `motion`、`lucide-react`、`@fontsource/fraunces` 与 `@fontsource/work-sans` 为运行时依赖。
  - `vite.config.ts`：配置 `base: './'`、`build.sourcemap: false`，输出至 `dist/`。
  - `tailwind.config.js`：扩展色彩 `charcoal: '#1C1A16'`、`charcoal-raised: '#26231D'`、`fieldline: '#3A372F'`、`ochre: '#C98A3B'`、`ochre-light: '#E4B36A'`、`olive: '#6E6F4C'`、`bone: '#EFE7D8'`、`sandmist: '#A79C88'`；设置 `fontFamily.display` 为 `'Fraunces'`、`fontFamily.sans` 为 `'Work Sans'`；将默认 `borderRadius` 设为 `2px`（`rounded-sm`）。
  - `postcss.config.js`：配置 `tailwindcss` + `autoprefixer`。
  - 温润胶片颗粒叠层：在 `src/index.css` 中定义 `.grain-overlay` 为 `fixed`、`inset-0`、`pointer-events-none` 图层，`opacity: 0.08`、`mix-blend-mode: soft-light`，使用内联 SVG data URI 构建平铺背景图（`feTurbulence` `type='fractalNoise'`、`baseFrequency='0.8'`、280px 瓦片）；在 `App` 中全局渲染一次，覆盖在页面与所有照片之上——这层温暖胶片颗粒是整站的标志性气质。
  - `src/lib/motion.ts`：集中定义 Motion 动效变体——`reveal`（`opacity: 0→1`、`y: 26→0`，700ms `cubic-bezier(0.16,1,0.3,1)`，90ms 错峰，`whileInView` 仅一次）、`hoverLift`（`y: -2px`，200ms）——并在 `useReducedMotion` 开启时降级为纯粹的 200ms 透明度淡入。
  - `src/components/Timeline.tsx`：营地一日垂直轨道——1px 旷野细线轨道上分布五个 10px 赭石金圆点，当对应节点越过视口 45% 位置时圆点顺滑填满（`IntersectionObserver`，每站触发一次，200ms）。
  - 将全部面向用户的字符串（品牌、保护区、套房、房价、时间轴节点、体验项目、咨询文案、联系邮箱）集中在 `src/content.ts` 中，由各区块读取，确保一处修改全局替换。
  - `index.html`：设置 `<title>[BRAND] — [REGION]游猎营地</title>` 及代码绘制的 `favicon.svg`（炭黑底上的简约赭石金金合欢树剪影）；无需其他元标签或 SEO 堆砌。

## 变量
- [BRAND] — 营地名称（默认值："莫帕尼河湾营地"）。虚构营地名称，用于文字标志、页面标题、营地一日标题及联系邮箱（`stay@mopanereach.com`，出自 `content.ts`）。
- [REGION] — 保护区名称（默认值："卡罗哈私人保护区"）。营地所在的虚构私人自然保护区——用于首屏标签、介绍文案及页脚。
- [SUITES] — 套房数量（默认值："8"）。首屏与保护区横幅带上的精品小体量承诺（「[SUITES] 间帐篷套房」）；画廊精选展示其中三间。
- [RATE_FROM] — 旺季起价（默认值："$740"）。旱季起订房价——用于首屏副行（「每套每晚 [RATE_FROM] 起」）与房价表的旱季一栏。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/safari-lodge-website 的小号 "Template by VibeFather" 链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述；布局、色彩、字体和动效保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/safari-lodge-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
