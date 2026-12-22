> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 阅读记录与书籍高亮应用

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款无边框暖纸质感的移动优先 PWA 阅读记录与书摘高亮笔记应用（面向 [READER_NAME] 的 [BRAND]，每日目标「[DAILY_GOAL]」，习惯徽章「[STREAK_LABEL]」）。支持读者一键记录每日阅读页数、用彩色批注标签摘录书句、查看 12 周阅读连续热力图、管理精选书架，并将全部书摘一键导出为整洁的 Markdown——100% 持久化于 `localStorage`。

- 受众：热爱非虚构与文学作品的深度读者、研究者、读书会成员，以及设计高留存移动端消费级 PWA 的独立开发者。
- 目标：打造富有温润触感、静谧克制的移动阅读伴侣，打开即直达今日阅读进度与书摘记录，没有任何干扰元素或虚假的手机壳边框。
- 调性：温润文学亚麻静谧感——富有触感的棉纸色阶、精致衬线书名排版、宽裕的 48px 触控热区，零视觉杂音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/literata (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/literata`（400、500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建真正的零边框响应式移动 PWA：在 390x844 移动端呈现全屏贴边的原生质感布局与底部固定 4 标签栏（`在读`、`书摘`、`书架`、`统计`），在 1440x900 桌面端优雅延展为居中舒展的多栏桌面阅读画布，绝不套用虚假的手机样机外框或黑色边框。
  - 将全部书籍、已记录页数、阅读历史与摘录高亮持久化至 `localStorage`，并提供真实可用的一键 Markdown 书摘下载与复制。

## 变量
- [BRAND] — 阅读伴侣 PWA 名称（默认：「书签集 FolioMark」）。虚构的暖色调移动阅读应用
- [BRAND_SLUG] — 小写域名标识（默认：「foliomark」）。用于导出 Markdown 文件名
- [DAILY_GOAL] — 每日阅读页数目标文案（默认：「每日 30 页」）。显示在每日阅读进度环中
- [READER_NAME] — 读者名字（默认：「清禾」）。顶栏温暖问候语
- [STREAK_LABEL] — 当前连续阅读习惯徽章（默认：「连续阅读 14 天」）。顶部习惯标签
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/reading-log-book-highlights-app 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
