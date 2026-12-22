> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品功能对比卡片工作室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的离线 2x PNG/SVG 并排产品功能对比卡片设计工作室，预载主标题「[HEADLINE]」，默认对比「[HERO_PRODUCT]」与「[LEGACY_LABEL]」。支持创作者自由编辑对比行、切换视觉皮肤、调整画幅比例，并在本地导出锐利的 Retina PNG 与 SVG 矢量图形。

- 目标受众：SaaS 创始人、产品营销经理、开发者关系（DevRel）作者，以及筹备发布长推、路演演示文稿与功能对比页的独立开发者。
- 核心目标：30 秒内离线产出吸睛且排版均衡的产品对比视觉图——即刻适用于 X、LinkedIn、Product Hunt 或投资人路演 Deck。
- 视觉基调：日光瑞士风编辑级清晰美学——干净的制图舞台、利落的勾选与指标徽章，拒绝廉价庸俗的套模板渐变。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 通过确定性的纯 Canvas + 独立 SVG 双渲染引擎输出对比图，确保离线下载的 2x Retina PNG、1x PNG 与 SVG 与实时制图舞台逐像素一致。

## 变量
- [BRAND] — 对比卡片工作室名称（默认：「矩阵工坊」）。原创设计工具名称
- [HERO_PRODUCT] — 默认高亮推荐产品名（默认：「脉流引擎」）。显示在高亮胜出列中的原创产品名
- [LEGACY_LABEL] — 默认对比基线标签（默认：「传统自动化方案」）。通用类别基线（不含真实品牌）
- [HEADLINE] — 默认对比卡片主标题（默认：「为现代团队打造的零延迟工作流」）。导出对比图顶部的主标题文案
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/product-feature-comparison-card-studio（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/product-feature-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
