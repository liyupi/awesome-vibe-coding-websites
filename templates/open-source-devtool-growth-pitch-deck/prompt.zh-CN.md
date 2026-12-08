> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 开源 DevTool 增长路演幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 10 页 16:9 的交互式 A 轮投资者演示文稿，面向 [BRAND]（`[CLI_CMD]`，'[HERO_METRIC]'）。融合了清晰的浅色模式瑞士终端风格与三个实时交互模块（Open-Core PLG Conversion Funnel Simulator、Clickable Open-Core vs Commercial Cloud Boundary、Developer Seat Expansion ARR Model），并具备完整的键盘操作与 Print-to-PDF 人体工学体验。

- 受众：开发者工具领域的风险投资合伙人、开源种子轮/A 轮投资者，以及工程背景的创始人。
- 目标：展示自下而上的开发者采用如何可预测地转化为高 NDR 的企业云扩展，并配有实时交互式 PLG 建模。
- 基调：工程透明度——瑞士编辑式的清晰、等宽字体的精确、零企业套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 将所有 10 张幻灯片、PLG 漏斗数学、开源核心与云边界层、席位扩展 ARR 默认值以及演讲者备注集中到 src/content.ts 中，以 [BRAND]、[BRAND_SLUG]、[CLI_CMD]、[ROUND_LABEL] 和 [HERO_METRIC] 为键
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 UI 栏/模态框/备注，并以精确的 16:9 横向尺寸和 break-after: page 输出所有 10 张幻灯片

## 变量
- [BRAND] — 开源核心（Open-core）开发工具名称（默认："ForgeKit"）。虚构的开发工具品牌
- [BRAND_SLUG] — 小写 CLI/域名标识（默认："forgekit"）。用于电子邮件和安装命令
- [CLI_CMD] — 标志性 CLI 命令片段（默认："forgekit dev --cache"）。显示在封面终端框中
- [ROUND_LABEL] — 融资阶段眉标（默认："Series A · Open-Core Developer Platform"）。机密演示文稿徽章
- [HERO_METRIC] — 标题采用率与 NDR 声明（默认："34k Stars · 152% Net Dollar Retention"）。封面幻灯片上的锚点证明
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接至 https://vibefather.ai/t/open-source-devtool-growth-pitch-deck（默认：是；删除此行以移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便之后无需触碰组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/open-source-devtool-growth-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
