> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 大型木结构城市住宅演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一份 10 页、16:9 的温暖建筑体量木结构城市住房投资演示文稿，面向 [BRAND]（'[PROJECT_TAG]'、'[CARBON_METRIC]'、'[TARGET_YIELD]'）。将触感十足的黏土与木材专著工艺，与可交互的 6–18 Story CLT vs Concrete Carbon & Speed Simulator 以及可点击的 Mixed-Use Block Floorplan SVG 相结合。

- 受众：可持续房地产私募股权、城市住房基金、市政规划委员会和气候科技投资者。
- 目标：证明精密预制交叉层压木结构建造城市中层和高层住房，比传统浇筑混凝土更快、更清洁，并具有更高的风险调整后收益率。
- 基调：建筑设计专著与机构房地产承销相结合——温暖、扎实、结构严谨。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向尺寸输出全部 10 张幻灯片，使用 break-after: page。

## 变量
- [BRAND] — 木材开发平台名称（默认：“Sylva Urban”）。虚构的 mass-timber 住宅开发商名称
- [BRAND_SLUG] — 小写域名标识（默认：“sylvaurban”）。用于投资者联系邮箱
- [PROJECT_TAG] — 开发备忘录眉题（默认：“Urban Housing Fund · Prefab Mass-Timber”）。顶部 deck 眉题
- [CARBON_METRIC] — 核心气候与建造速度证明（默认：“-58% Embodied CO2 · 28% Faster Schedule”）。Hero 影响力行
- [TARGET_YIELD] — 核心承销目标（默认：“18.8% Target Net IRR · 6.4% Yield-on-Cost”）。Hero 财务证明
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/mass-timber-urban-housing-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按 section 作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mass-timber-urban-housing-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
