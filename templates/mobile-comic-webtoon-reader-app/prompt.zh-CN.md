> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端漫画条漫阅读器应用

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款无边框移动优先的竖屏滚动漫画与条漫阅读器 PWA 应用，包含精选「发现」书单、配备原创多格 SVG 图像小说画作的沉浸式竖屏「剧集阅读器」、轻触显隐 HUD、午夜墨黑/新闻纸/复古棕褐三种阅读模式、丝滑自动滚动巡航、基于 localStorage 的实时评论区，以及持久化的阅读进度与书签功能。

- 受众：独立漫画作者、图像小说出版商以及打造竖屏阅读体验的移动优先娱乐产品团队。
- 目标：提供真实且富有触感的竖屏阅读流，让每一幅原创漫画分镜都宛如精雕细琢的插画作品，同时确保所有阅读控制项在触控端与桌面端均轻松顺手。
- 基调：电影感独立漫画编辑美学——锐利的黑白墨色对比、张弛有度的分镜留白节奏，以及零通用线框占位符。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置：
  - npm install

## 变量
- [BRAND] — 漫画平台名称（默认值：「格卷漫读」）。虚构的独立条漫与竖屏漫画应用
- [FEATURED_SERIES] — 主打漫画连载名称（默认值：「玻璃港上空的信号」）。精选竖屏连载漫画标题
- [CREATOR_HANDLE] — 主打画师账号（默认值：「@kuroda_panels」）。虚构的创作者账号名
- [GENRE_FOCUS] — 主打编辑品类（默认值：「科幻与静谧悬疑」）。主目录题材徽章
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/mobile-comic-webtoon-reader-app 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-comic-webtoon-reader-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
