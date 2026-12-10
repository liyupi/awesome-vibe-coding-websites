> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 开源仓库社交预览工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个快速、零后端的 Open Graph 1280x640 仓库横幅工作室，名为 [BRAND]，预置了一张清晰的社交预览卡片，用于 `[REPO_OWNER]/[REPO_NAME]`（'[REPO_TAGLINE]'，`$ [INSTALL_CMD]`）。让维护者可以切换 6 种独特的开发者美学风格，自定义元数据胶囊标签和几何矢量徽章，查看实时聊天/社交展开预览模型，并完全在浏览器中通过 HTML5 Canvas 导出视网膜 2x（2560x1280）PNG。

- 受众：开源维护者、库作者、独立开发者和 DevRel 团队，他们需要发布启动公告和仓库社交预览。
- 目标：在 30 秒内完全离线生成清晰、明确无误的 1280x640 Open Graph 横幅，无需与无头截图服务器较劲。
- 基调：开发者工艺精度——清晰的排版、充裕的呼吸空间、即时视网膜导出。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600），使 HTML5 Canvas 文本导出使用本地打包字体而不会污染
  - 在 src/canvasExporter.ts 中实现一个专用的纯 HTML5 2D Canvas 导出器，以精确的 2560x1280（2x Retina）或 1280x640（1x OG）分辨率忠实渲染全部 6 个视觉主题、背景点/网格/扫描线图案、8 个几何徽章、自动换行的标语、CLI 命令胶囊和统计徽章，并通过 canvas.toBlob() 下载真实的 .png
  - 将起始仓库设置、6 个视觉主题令牌和 8 个几何 SVG 徽章路径保留在 src/content.ts 中，以 [BRAND]、[REPO_OWNER]、[REPO_NAME]、[REPO_TAGLINE] 和 [INSTALL_CMD] 为键，并将草稿保存到 localStorage

## 变量
- [BRAND] — 工作室工具名称（默认："RepoCard"）。虚构的 Open Graph 工作室名称
- [REPO_OWNER] — 仓库组织/所有者 slug（默认："vektor-oss"）。显示在斜杠之前
- [REPO_NAME] — 仓库包名（默认："stream-kv"）。主显示仓库名
- [REPO_TAGLINE] — 简洁的一行项目描述（默认："Embedded transactional key-value store with zero-allocation snapshots in pure TypeScript."）。显示在仓库标题下方
- [INSTALL_CMD] — 包安装片段（默认："npm i @vektor/stream-kv"）。显示在底部 CLI 徽章中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/open-source-repo-social-preview-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
