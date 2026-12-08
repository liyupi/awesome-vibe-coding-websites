> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 视频缩略图横幅工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的高速视觉资产工作室，帮助创作者和独立创始人完全离线地在浏览器中制作清晰的 16:9 视频缩略图（1280x720）、1:1 播客封面（1200x1200）和 Open Graph 分享横幅（1200x630）。在 1440x900 下首屏即打开，呈现锐利的分屏工作室：(1) 粘性 56px 顶部创作者栏，含播放帧几何徽标 + [BRAND]、格式切换胶囊按钮（16:9 缩略图 / 1:1 播客封面 / 1200x630 OG 横幅）、安全区网格开关（在预览中显示右下角时长胶囊区域和标题裁切参考线，但不烘焙进导出）、'Export Crisp PNG' CTA（通过非污染 HTML5 Canvas 2D 配合内置字体渲染精确的高 DPI 作品并立即下载），以及 'Presets (N)' localStorage 抽屉开关；(2) 左侧实时艺术指导栏（桌面端 410px，390px 移动端为 Edit/Preview 标签页），提供 6 个高点击率视觉风格预设（Split Metric Versus / Editorial Bold Type / Terminal Code Reveal / Neon Gradient / Documentary Band / Studio Minimal）、6 个精选配色主题、可编辑的 Eyebrow Badge（[DEFAULT_BADGE]）、主 Punchline 标题（[DEFAULT_HEADLINE]）、高亮强调词、对比指标胶囊（例如 '420ms -> 38ms' 或 '$0 -> $18K MRR'）、演讲者/频道标签（[CHANNEL_NAME]）、可选的本地照片上传拖放区（通过 FileReader 读取本地图片，让用户在画布上干净地切换圆形/带框抠图或背景混合——并默认使用清晰的代码绘制几何/UI 视觉锚点，因此无需上传即可在加载时呈现惊艳效果）；(3) 右侧实时画板预览舞台，显示精确缩放的作品 + 迷你 'Feed Context Preview' 开关（预览你的缩略图在信息流卡片尺寸下、紧邻深色/浅色 UI 框架时的效果）；(4) 滑入式已保存预设抽屉，预置 4 个不同的起始设计，持久化在 localStorage 中。

- 受众：视频创作者、技术教育者、播客主持人、开发者布道师和独立黑客，需要一致的高点击率缩略图和 OG 卡片，而无需重型设计工具。
- 目标：交付一个即时、可触的缩略图和社交横幅生成器，其实时画布预览和导出的高 DPI PNG 完全离线且逐像素一致。
- 语调：有力、高点击率、工作室级锐利、创作者优先——为速度和缩略图尺寸下不容错认的视觉清晰度而打造。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/bricolage-grotesque（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/bricolage-grotesque（600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（500、700）。
  - 实现 src/lib/renderBannerCanvas.ts，将全部 6 种视觉风格在 1280x720、1200x1200 和 1200x630 上直接绘制到 HTML5 Canvas 2D（通过 document.fonts.ready 使用打包字体，以及可选的 FileReader 本地图片），使预览和下载的 PNG 100% 一致且永不污染画布。
  - 将 6 种风格配置、6 种颜色主题和 4 个起始预设集中到 src/content.ts；将保存的横幅持久化到 localStorage。

## 变量（Variables）
- [BRAND] — 缩略图工作室名称（默认："Framehook"）。虚构的创作者缩略图工作室名称
- [CHANNEL_NAME] — 默认创作者或节目标签（默认："SYSTEMS WEEKLY"）。虚构的频道或播客名称
- [DEFAULT_BADGE] — 默认缩略图引导徽章（默认："DEEP DIVE · BENCHMARK"）。简短的大写注意力徽章
- [DEFAULT_HEADLINE] — 默认高点击率标题（默认："Why One SQLite File Beat Our Cluster"）。4-7 个单词的高点击率视频标题
- [DEFAULT_METRIC] — 默认对比胶囊指标（默认："420ms -> 19ms"）。醒目的前后对比或差值指标胶囊
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/video-thumbnail-banner-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/video-thumbnail-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
