> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 社交媒体轮播图幻灯片设计器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个快速、离线优先的视觉轮播图创作工作室，名为 [BRAND]，预载了一套由 [AUTHOR_NAME]（[AUTHOR_HANDLE]）围绕“[DECK_TOPIC]”精心制作的 6 页轮播图。让创作者可以编辑幻灯片文案、在 6 种各具特色的设计师调色板和 5 种结构化幻灯片布局之间切换、在 4:5 与 1:1 尺寸之间切换，并完全在浏览器中通过 HTML5 Canvas 导出清晰的 2x PNG 文件。

- 受众：创始人、独立开发者、开发者关系倡导者、B2B 营销人员和新闻通讯作者，他们在发布视觉轮播图时不想为臃肿的云端设计工具付费。
- 目标：让创作者从原始想法出发，在不到两分钟内完全离线地制作出清晰、可直接发布的 1080x1350（4:5）或 1080x1080（1:1）轮播图 PNG。
- 基调：利落的 studio utility（工作室实用工具）——触感十足的创意工具美学，作品舞台占据视觉中心。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/bricolage-grotesque（500、600、700、800）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600），以便 canvas 字体渲染 100% 在本地运行且不会污染
  - 在 src/canvasExporter.ts 中实现一个专用的纯 HTML5 2D Canvas 幻灯片渲染器，以精确的 1080x1350（4:5）或 1080x1080（1:1）分辨率忠实绘制每个幻灯片布局（Cover Hook、Big Stat、Split Comparison、Code Snippet、Closing CTA）、主题背景、装饰网格/点缀、换行排版、幻灯片计数器和作者页脚，并通过 canvas.toBlob() 下载真实的 .png
  - 在 src/content.ts 中存储基于 [BRAND]、[AUTHOR_NAME]、[AUTHOR_HANDLE]、[DECK_TOPIC] 和 [CTA_LABEL] 的初始 6 张幻灯片轮播 deck 和 6 个主题定义，并在 src/storage.ts 中实现 localStorage 草稿持久化

## 变量
- [BRAND] — Studio 应用名称（默认："SwipeCraft"）。虚构的轮播图工作室品牌
- [AUTHOR_NAME] — 创作者显示名称（默认："Maya Lin"）。显示在幻灯片页脚
- [AUTHOR_HANDLE] — 创作者账号名（默认："@mayabuilds"）。显示在幻灯片页脚
- [DECK_TOPIC] — 默认第 1 张幻灯片标题（默认："7 Pricing Page Tweaks That Doubled Conversions"）。预加载的封面幻灯片标题
- [CTA_LABEL] — 结尾幻灯片 CTA 文本（默认："Save this playbook & share with a founder"）。显示在最后的 CTA 幻灯片上
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/social-media-carousel-slide-designer（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/social-media-carousel-slide-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
