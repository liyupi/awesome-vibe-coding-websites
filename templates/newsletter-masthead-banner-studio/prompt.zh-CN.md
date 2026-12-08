> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Newsletter Masthead Banner Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端离线 2x PNG 与矢量 SVG 编辑式新闻简报报头与期刊封面工作室（[BRAND]，示例出版物 '[SAMPLE_PUB]'、'[SAMPLE_ISSUE]'，标题 '[SAMPLE_HEADLINE]'）。跨 5 种报纸／专著印刷主题，制作像素级精准的 2400×800 邮件报头、2400×1260 期刊 OG 封面，以及 2160×2160 方形卡片。

- 受众：独立新闻简报作者、技术随笔作家、媒体创始人和发布每周通讯的研究分析师。
- 目标：让独立作者在离线状态下 20 秒内获得无可混淆的报纸级视觉报头和一致的每周期刊封面横幅。
- 基调：传统印刷大报工作室——温暖的非涂布新闻纸色调、利落的双线编辑几何、纪念碑式衬线报头，以及轻松的离线导出。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务器代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个共享的确定性 SVG 生成器（`src/lib/mastheadRenderer.ts`），处理经典报纸双线、居中与非对称编辑式报头、智能多行标题换行以及细微的版本记录徽标，使实时校对、独立 `.svg` 下载和离屏 2x HTML5 Canvas `.png` 导出在所有 3 种宽高比下 100% 一致。
  - 将保存的出版物报头持久化到 localStorage，并包含 6 种精选的入门出版物样式。

## 变量
- [BRAND] — 通讯刊头工作室名称（默认："GazetteHead"）。虚构的编辑视觉素材工作室
- [BRAND_SLUG] — 小写域名标识（默认："gazettehead"）。用于导出的 PNG/SVG 文件名
- [SAMPLE_PUB] — 默认出版物刊头标题（默认："THE QUIET COMPILER"）。可编辑的报纸刊头报名
- [SAMPLE_ISSUE] — 默认期号元数据条（默认："ISSUE #38 · WEEKLY ESSAY · 6 MIN READ"）。可编辑的日期栏，不含年份
- [SAMPLE_HEADLINE] — 默认特稿标题（默认："Designing Tools That Respect Human Attention"）。可编辑的期号封面标题
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/newsletter-masthead-banner-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/newsletter-masthead-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
