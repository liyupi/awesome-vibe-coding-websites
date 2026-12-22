> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 游艇租赁网站

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一个具有利落航海视觉标识的双页游艇租赁网站——深海藏青底色、纯白纸感面板、黄铜细线与甲板灰等宽标签：包含明亮海光下的抛锚游艇首屏、带布局动画的可筛选四艘船队网格、通过查询参数路由的游艇详情页（含规格表与 SVG 甲板平面图）、附带编号停靠点的插画式航线海图示例行程，以及仅保存于本地的报价请求表单。

- 目标受众：配船员租赁船务行、游艇经纪人与精品船队，以及为他们建站的设计工作室。
- 核心目标：带领访客从明信片般的海景走进航行计划：浏览船队、按同行人数筛选、细看甲板平面图、构想航线并提交本地报价请求——且每项价格与航线均坦诚标注为示例数据。
- 语气风格：如海图桌般精准而带海盐气息：简短陈述句、等宽数字，不靠堆砌形容词抢夺摄影风头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/archivo (OFL)、@fontsource/roboto-mono (Apache-2.0)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest yacht-charter-website -- --template react-ts` 脚手架初始化；安装 `tailwindcss@3.4`、`postcss` 与 `autoprefixer` 为 devDependencies；安装 `motion`、`lucide-react`、`@fontsource/archivo` 与 `@fontsource/roboto-mono` 为 dependencies。
  - vite.config.ts：设置 `base: './'`、`build.sourcemap: false`，并在 `build.rollupOptions.input` 中配置两个入口——`index.html` 与 `yacht.html`——一次构建同时输出双页。
  - tailwind.config.js：扩展色彩 `navy #12263A`、`navyraised #1B3350`、`white #FCFBF7`、`deckline #D8DCE0`、`deckgray #8C959D`、`brass #B98F4E`、`brasslight #D3AC6C`、`ink #1B2B3A`、`haze #9FB4C2`；字体 `sans 'Archivo'`、`mono 'Roboto Mono'`；圆角 `panel 6px` 与 `pill 999px`。
  - postcss.config.js：配置 tailwindcss + autoprefixer。
  - src/components/FleetGrid.tsx：可筛选船队网格——三组等宽胶囊筛选器（船型：全部/帆船/动力艇 · 载客：全部/8 人及以下/9–12 人 · 客舱：全部/4 舱+/6 舱+）；匹配的游艇渲染在 Motion 的 AnimatePresence 中并启用 layout 动画，使卡片清晰流畅重排（350ms）；被滤除的卡片缩小淡出。
  - src/components/RouteMap.tsx：在白色面板上以 SVG 绘制的插画式海图（viewBox `0 0 800 460`）——左上角为甲板灰填充的通用虚构海岸陆地、四座小岛、淡蓝灰海面底色（5% deckgray）、淡淡的 40px 经纬网格，以及当前行程的黄铜虚线航线（`stroke-dasharray 2 8`）与带编号的黄铜停靠圆点；停靠点坐标读取自 content.ts；切换行程时航线在 300ms 内交叉淡变并重新绘制虚线路径。
  - src/components/DeckPlan.tsx：在白色面板上以 SVG 绘制的俯视甲板平面图（viewBox `0 0 720 220`）——修长圆角船体轮廓（ink 描边 2px，white 填充）、船尾游泳平台、带甲板灰底色与 deckline 描边的驾驶舱/沙龙/厨房矩形区、四间 90×70 客舱矩形（左舷两间、右舷两间）以及船首主人套房；每个区域均以 11px Roboto Mono 标注并配 1px 黄铜引出线；客舱数量作为 prop 传入，使每艘游艇按真实舱数渲染（旗舰几何构型作为固定参考基准）。
  - src/lib/motion.ts：克制的动效变体——`reveal`（opacity 0→1，y 20→0，700ms `cubic-bezier(0.16,1,0.3,1)`，100ms 错峰，`whileInView` 仅触发一次）——配合 `useReducedMotion`，在减弱动态模式下使网格重排瞬时完成、航线切换变为纯淡入淡出。
  - 将全部面向用户的文案与数据（品牌、海域、母港、起步周租价、船队数组 `{id, name, type, meters, guests, cabins, rate, photo, blurb}`、行程数组 `{id, title, nights, stops[{n, name, line, at{x,y}}], path}`、报价文案、联系方式）统一存放在 `src/content.ts`；两个页面共同读取，实现一处替换全局联动。
  - `yacht.html` 从 `location.search` 读取 `id`（如 `?id=aletia`）并映射至船队数组；若缺失 id 或 id 未知则展示第一艘游艇（旗舰），绝不呈现空白页或 404 状态。跨页链接一律指向真实文件名：`./yacht.html?id=aletia` 与 `./index.html#quote`。`index.html` 标题为 `<title>[BRAND] — [WATERS]配船员游艇租赁</title>`；`yacht.html` 标题动态设为 `<title>[BRAND] — 游艇名称</title>`；共用一枚代码绘制的 `favicon.svg`（藏青底上的极简无锚黄铜圆点与线条徽标）。

## 变量
- [BRAND] — 船务行名称（默认：「盐冠游艇会」）。虚构的游艇租赁品牌，用于字标、页面标题与联系邮箱（读取自 content.ts）。
- [WATERS] — 航行海域（默认：「维拉群岛」）。虚构的巡航海域——用于首屏标签、行程导语与页脚（「[WATERS]」为虚构群岛，绝非真实海岸线）。
- [PORT] — 母港（默认：「塞勒涅港」）。虚构的起航基地港口，所有包船与行程均由此登船启程。
- [WEEK_FROM] — 起步周租价（默认：「€38,000」）。旗舰游艇的示例周租价——用于船队卡片、游艇详情价签与首屏副标（「每周 [WEEK_FROM] 起，一价全包——示例费率」）。
- [CREDIT] — 在页脚保留一枚小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/yacht-charter-website（默认：yes；删除此行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签与画面描述。布局、色彩、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块键值组织，便于日后在不改动组件代码的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/yacht-charter-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
