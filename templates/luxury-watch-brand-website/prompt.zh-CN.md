> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华腕表品牌网站

请严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余设计与结构均保持不变。

## 简介
为一家虚构独立制表品牌打造双页官网：采用近黑、冷钢与香槟金视觉体系；首屏呈现微距表盘大片；承接制表坊简介横带；工艺区块随页面滚动以代码绘制的机芯构造图分步拆解四大部件；三款系列腕表陈列网格；支持查询参数路由的表款详情页，内置随表盘与表带选项实时切换并计算示例售价的 SVG 腕表定制器；以及纯客户端运行的精品店品鉴预约表单。

- 目标受众：独立制表与配饰品牌、微众设计师品牌，以及承接品牌旗舰官网的设计工作室。
- 目标：引领访客从心动走入细节：沉醉于微距表盘，在四个滚动步骤中读懂制表工艺，选定心仪表款并自由定制配色表带，最终预约精品店上手品鉴。
- 语调：沉静、精准、从容不迫——宛如将精密规格表写成诗行；短促陈述句、等宽技术标注、全站零感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/marcellus (OFL)、@fontsource/jost (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 使用 `npm create vite@latest luxury-watch-brand-website -- --template react-ts` 初始化项目；添加 `tailwindcss@3.4`、postcss 与 autoprefixer 为开发依赖；安装 motion、lucide-react、`@fontsource/marcellus`、`@fontsource/jost` 与 `@fontsource/ibm-plex-mono` 为生产依赖。
  - `vite.config.ts`：设置 `base: './'`、`build.sourcemap: false`，并在 `build.rollupOptions.input` 中配置两个入口——`index.html` 与 `model.html`——确保单条命令即可构建双页面。
  - `tailwind.config.js`：扩展色板 onyx `#0A0A0B`、graphite `#151619`、rhodium `#2A2D33`、steel `#8A9096`、champagne `#C8A96A`、champagne-light `#E3CB96`、porcelain `#EDEDEA`；字体族 display `'Marcellus'`、sans `'Jost'`、mono `'IBM Plex Mono'`；默认圆角为 0（仅输入框允许 2px）。
  - `postcss.config.js`：配置 tailwindcss + autoprefixer。
  - `src/components/WatchSVG.tsx`：完全以 SVG 绘制的定制腕表，`viewBox 0 0 400 400`——表壳：两枚同心圆 `r=170`（填充线性精钢渐变 `#6E7379`→`#3E4348`）与 `r=156`（描边 `#20242A`，3px）；表盘：`r=140` 圆形，填充随所选表盘实时变化；时标：十二枚分布于整点位的 4×18 香槟金 `#C8A96A` 矩形条（12 点位为双条棒形时标），不设数字刻度；指针：时针 6×70 矩形、分针 4×100 矩形，均为瓷白色配 1px 缟玛瑙黑描边，秒针 2×110 香槟金色配 6px 中心圆帽；表带：表壳上下各一枚圆角矩形（120×150，圆角 20px），按所选表带实时填充——小牛皮选项内缩 6px 加饰两条 1px 缝线，精钢表链选项采用精钢渐变并绘三条拉丝链节线；props 接收 `dial` (`'charcoal'` `#23252B` | `'champagne'` `#C8A96A` | `'slate'` `#39505F`) 与 `strap` (`'black-calf'` `#1B1B1D` | `'chestnut-calf'` `#6B4A32` | `'steel'` 渐变)。
  - `src/components/MovementDiagram.tsx`：四幅纯 SVG 构造图——01 主发条（紧致阿基米德螺线路径）、02 传动轮系（三枚带齿齿轮圆与传动比连线）、03 擒纵机构（极简几何描绘的擒纵叉与两枚红宝石叉瓦）、04 摆轮游丝（带辐条轮缘与游丝螺线）——每幅均配两至三个等宽标注标签，经 1px 铑灰色引线相连。
  - `src/lib/motion.ts`：共用动效变体——`reveal`（opacity 0→1、y 24→0、800ms `cubic-bezier(0.16,1,0.3,1)`、错峰 100ms、`whileInView` 仅执行一次）、`drawLine`（`stroke-dashoffset` 1→0、600ms）——通过 `useReducedMotion` 降级为平滑的 200ms 纯透明度淡入。
  - 将所有面向用户的文案与数据集（品牌名、产地、表款数组 `{id, name, tagline, basePrice, dial 选项及差价, strap 选项及差价, spec 规格行}`、精品店列表、城市与预约文案）统一存放在 `src/content.ts`，两张页面共用读取，一处修改全局生效。
  - `model.html` 从 `location.search` 解析 `id`（例如 `?id=meridian`）并映射至表款数组；当缺少 `id` 或传入未知 `id` 时默认展示首款腕表，绝不出现空白页或 404 状态。跨页链接均使用文件名格式：`./model.html?id=meridian` 与 `./index.html#collection`。`index.html` 设置 `<title>[BRAND] — 机械腕表</title>`；`model.html` 动态设置为 `<title>[BRAND] — 子午线 39</title>`（随表款切换）；两页共用一枚代码绘制的 `favicon.svg`（缟玛瑙黑底细香槟金圆环）。

## 变量
- [BRAND] — 品牌名称（默认：「艾弗林」）。用于文字徽标、页面标题与全站文案的虚构独立制表品牌名。
- [ORIGIN] — 制表工坊小镇（默认：「格雷森」）。虚构工坊所在地，出现在首屏标注、制表坊简介与页脚行（「于 [ORIGIN] 手工组装」）。
- [PRICE_FROM] — 入门参考价（默认：「$4,900」）。基础款腕表的起步示例价格，用于首屏副文、系列卡片与定制器基准价。
- [WARRANTY] — 保养承诺期限（默认：「8 年」）。出现在制表坊事实栏与表款详情页服务条（「[WARRANTY] 养护承诺，随表流转亦不失效」）。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/luxury-watch-brand-website 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如你修改了变量值，请同步重写所有标题、段落、标签与图像说明，保持相同的篇幅、语调与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luxury-watch-brand-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
