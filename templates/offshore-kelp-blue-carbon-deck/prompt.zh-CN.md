> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 近海海藻蓝碳演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 的水文图风格海上巨藻蓝碳农场推介演示文稿，面向 [BRAND]（'[OCEAN_SITE]'、'[RAISE_BADGE]'、'[YIELD_METRIC]'）。将“深大西洋深渊”（Deep Atlantic Abyss）与“航海象牙纸”（Nautical Ivory Paper）两种幻灯片交替排布，并配有一个交互式“水深营养上升流”SVG 探索器、一张水下张力腿阵列示意图，以及一个实时“双收入碳信用与生物刺激素 IRR 建模器”。

- 受众：气候基础设施投资者、海事项目融资方、企业 CDR 买家，以及可持续农业合作伙伴。
- 目标：展示由波浪驱动的深水营养上升流供能的海上自动化巨藻阵列，如何实现可规模化、可核证的蓝碳移除，并带来高利润的生物刺激素收入。
- 基调：水文测量专著风格——清晰的水深等深线、海事黄铜般的克制、海洋祖母绿般的澄澈，以及机构级的单位经济性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口严格锁定为零溢出的 16:9 演示舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。

## 变量
- [BRAND] — 离岸海带气候公司名称（默认："PelagicFrond"）。虚构的海洋蓝碳公司
- [BRAND_SLUG] — 小写域名标识（默认："pelagicfrond"）。用于投资者联系邮箱
- [OCEAN_SITE] — 离岸海域坐标与深度（默认："Faroe–Shetland Shelf · 59°N · 320m Depth"）。封面航海遥测信息
- [RAISE_BADGE] — 融资徽章（默认："Series A Climate Facility · $26M"）。封面胶囊标签，不含年份
- [YIELD_METRIC] — 头条生物量与碳指标（默认："165 t/ha Wet Kelp · 42 tCO₂e / ha / Cycle"）。核心农艺产出
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/offshore-kelp-blue-carbon-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/offshore-kelp-blue-carbon-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
