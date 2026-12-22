> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 开源仓库社交预览图工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一款极速、零后端的 1280x640 Open Graph 开源仓库社交横幅工作室，名为 [BRAND]，默认预置了 `[REPO_OWNER]/[REPO_NAME]`（「[REPO_TAGLINE]」，`$ [INSTALL_CMD]`）的精致社交预览卡片。支持开源维护者切换 6 套独具辨识度的开发者视觉美学、自定义元数据徽章与几何矢量徽标、实时预览聊天与社交平台链接展开效果，并完全在浏览器端通过 HTML5 Canvas 导出 2x 视网膜级（2560x1280）高清 PNG 图片。

- 目标受众：开源项目维护者、基础库作者、独立开发者以及负责发布版本公告与仓库社交预览图的 DevRel 团队。
- 核心目标：无需折腾无头浏览器截图服务，完全离线在 30 秒内生成锐利、高辨识度的 1280x640 Open Graph 社交横幅。
- 整体调性：开发者匠心精密感——锐利克制的字体排版、充裕的呼吸留白与即点即得的视网膜级导出体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，确保 HTML5 Canvas 文本导出全部使用本地打包字体而不发生跨域污染
  - 在 src/canvasExporter.ts 中实现专用的纯 HTML5 2D Canvas 导出引擎，精准还原全部 6 套视觉主题、背景点阵/网格/扫描线纹理、8 枚几何徽标、自动换行标语、CLI 安装命令胶囊以及统计徽章，支持精确 2560x1280（2x Retina）或 1280x640（1x OG）分辨率，并通过 canvas.toBlob() 触发真实 .png 下载
  - 将初始仓库配置、6 套视觉主题色值与 8 枚几何 SVG 徽标路径集中管理在 src/content.ts 中，以 [BRAND]、[REPO_OWNER]、[REPO_NAME]、[REPO_TAGLINE] 与 [INSTALL_CMD] 为键位，并自动保存草稿至 localStorage

## 变量
- [BRAND] — 工作室工具名称（默认值：「仓图工坊」）。虚构的 Open Graph 预览图工具名
- [REPO_OWNER] — 仓库组织或作者标识（默认值：「vektor-oss」）。显示于斜杠前缀处
- [REPO_NAME] — 仓库包名（默认值：「stream-kv」）。主视觉展示仓库名称
- [REPO_TAGLINE] — 精炼单行项目简介（默认值：「纯 TypeScript 实现的嵌入式事务型键值存储，支持零分配快照。」）。显示于仓库标题下方
- [INSTALL_CMD] — 包安装命令片段（默认值：「npm i @vektor/stream-kv」）。显示于底部 CLI 徽章内
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/open-source-repo-social-preview-studio（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
