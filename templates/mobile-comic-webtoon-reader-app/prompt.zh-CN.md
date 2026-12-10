> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 移动端漫画 Webtoon 阅读器应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款零边框、移动优先的纵向滚动漫画与网络漫画阅读器 PWA，具备精选 Discover 目录、沉浸式纵向 Episode Reader（内含原创多格 SVG 图像小说画作）、点击切换 HUD、Midnight/Newsprint/Sepia 阅读模式、平滑 Auto-Scroll 巡航、基于 localStorage 的实时评论，以及持久化的阅读进度与书签。

- 受众：独立漫画艺术家、图像小说出版商，以及打造纵向阅读体验的移动优先娱乐产品团队。
- 目标：交付真实、有触感的纵向阅读流程，让原创图像分格看起来真正经过绘制，并让每一项阅读器控制都能在触屏或桌面上毫不费力地工作。
- 基调：电影感的独立漫画编辑风格——清晰的墨色对比、宽裕的分格间距，以及零通用线框占位符。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [BRAND] — 漫画平台名称（默认："KomaStrip"）。虚构的独立网络漫画与竖屏漫画应用
- [FEATURED_SERIES] — 主打漫画系列标题（默认："Signal Over Glass Harbor"）。精选连载竖屏漫画标题
- [CREATOR_HANDLE] — 主插画师账号名（默认："@kuroda_panels"）。虚构的创作者账号名
- [GENRE_FOCUS] — 精选编辑类型（默认："Sci-Fi & Quiet Mystery"）。主要目录类型徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/mobile-comic-webtoon-reader-app（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mobile-comic-webtoon-reader-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
