> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 产品功能对比卡片工作室（Product Feature Comparison Card Studio）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个离线的 2x PNG/SVG 并排产品功能对比卡片工作室，面向 [BRAND]，预载 '[HEADLINE]'，对比 '[HERO_PRODUCT]' 与 '[LEGACY_LABEL]'。让创作者编辑行、挑选皮肤、切换宽高比，并在本地下载清晰的 Retina PNG 和 SVG 图形。

- 受众：SaaS 创始人、产品营销经理、DevRel 作者，以及发布上线推文串、路演幻灯片和对比页面的独立创作者。
- 目标：在离线状态下 30 秒内产出令人驻足、排版均衡的产品对比图形——可直接用于 X、LinkedIn、Product Hunt 或投资人演示文稿。
- 基调：日光下的瑞士编辑式清晰感——干净的制图台、利落的勾选/指标徽章、零俗气的库存渐变。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 通过确定性的纯 Canvas + 独立 SVG 双渲染器渲染对比图，使 2x Retina PNG、1x PNG 和 SVG 下载在离线状态下与实时舞台逐像素一致。

## 变量
- [BRAND] — 对比卡片工作室名称（默认："MatrixCraft"）。虚构的设计工具名称
- [HERO_PRODUCT] — 入门版突出显示的产品名称（默认："PulseFlow Engine"）。在突出显示列中展示的虚构产品
- [LEGACY_LABEL] — 入门版对比基准标签（默认："Legacy Automation"）。通用类别基准（无真实品牌）
- [HEADLINE] — 入门版对比卡片标题（默认："Zero-Latency Workflows Built for Modern Teams"）。导出的对比图顶部标题
- [CREDIT] — 在页脚保留一个小型"Template by VibeFather"链接，指向 https://vibefather.ai/t/product-feature-comparison-card-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/product-feature-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
