> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# OpenGraph 社交预览横幅工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个离线的 2x PNG/SVG 1200x630 OpenGraph 社交预览横幅工作室，面向 [BRAND]，预置了 '[DEFAULT_TITLE]'（'[DEFAULT_EYEBROW]'、'[DEFAULT_HANDLE]'）。渲染清晰的矢量卡片，预览真实的 X/Slack/LinkedIn/iMessage 链接展开效果，并在本地下载可直接用于生产的 PNG 与 SVG 文件。

- 受众：独立 SaaS 创始人、开源维护者、开发者关系写作者、Substack/博客作者，以及发布新功能的产品营销人员。
- 目标：让任何人都能在 30 秒内制作出机构级 1200x630 OpenGraph 预览卡片，精确查看它们在各社交平台上的裁切效果，并离线导出清晰的 2x PNG + meta 标签。
- 基调：日光下的瑞士式创意精度——干净的工作室绘图桌、清晰的视觉层级、即时的所见即所得响应。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置（Setup）：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/instrument-serif（400）、@fontsource/inter（400、500、600、700）以及 @fontsource/jetbrains-mono（400、500、600）。
  - 通过确定性的纯 Canvas + 纯 SVG 双渲染器渲染主 1200x630 横幅，使导出的 2x PNG（2400x1260）、1x PNG（1200x630）和独立 SVG 在离线状态下与实时工作室画布逐像素一致。

## 变量
- [BRAND] — OpenGraph 工作室名称（默认："CardForge OG"）。虚构的设计工具名称
- [DEFAULT_TITLE] — 起始卡片上的默认主标题（默认："Shipping Sub-10ms SQLite Sync at the Edge"）。起始 OpenGraph 卡片主标题
- [DEFAULT_EYEBROW] — 起始卡片上的默认眉标标签（默认："RELEASE v2.4 · ENGINEERING BLOG"）。起始卡片徽标文字
- [DEFAULT_HANDLE] — 默认域名/作者标识（默认："journal.cardforge.dev"）。卡片和展开预览上显示的页脚域名
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/opengraph-social-preview-banner-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/opengraph-social-preview-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
