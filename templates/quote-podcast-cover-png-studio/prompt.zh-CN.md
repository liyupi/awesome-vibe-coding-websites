> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 引言与播客封面 PNG 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端离线 2x PNG 与矢量 SVG 编辑级引文卡片与播客单集封面工作室（[BRAND]，示例节目 '[SAMPLE_SHOW]'、'[SAMPLE_EP]'，引文 '[SAMPLE_QUOTE]'）。将 5 种博物馆级书布/黑曜石/新闻纸主题与生成式声波波形条、3 种社交/封面宽高比，以及像素级精准的离线 2x PNG + 独立 SVG 导出相结合。

- 受众：播客制作人、通讯作者、非虚构作家、创始人传播者，以及音频叙事者。
- 目标：在 20 秒内创建出鲜明的书籍编辑风格引文卡片和清晰的播客单集封面，无需与通用社交模板较劲。
- 基调：温暖的文学专著工作室——清晰的衬线引号、平静的校对台中性感，以及外科手术般的离线导出速度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个共享的确定性 SVG 生成器（`src/lib/quoteRenderer.ts`），具备智能多行排版换行、微妙的引号装饰和带种子的生成式波形条，使实时预览、独立 `.svg` 下载和离屏 2x HTML5 Canvas `.png` 导出在 Square、Widescreen 和 Portrait 布局下 100% 一致且零文本裁剪。
  - 将保存的卡片持久化到 localStorage，并包含 6 张精选的一键启动卡片。

## 变量
- [BRAND] — 引言与封面工作室名称（默认："PressQuote"）。虚构的编辑类视觉资产工作室
- [BRAND_SLUG] — 小写域名标识（默认："pressquote"）。用于导出的 PNG/SVG 文件名
- [SAMPLE_SHOW] — 默认播客或出版物标题（默认："The Material Craft Dispatch"）。可编辑的节目/出版物页眉
- [SAMPLE_EP] — 默认单集/期号标签（默认："Ep. 34 · 38 min · Season III"）。可编辑的元数据胶囊标签，不含年份
- [SAMPLE_QUOTE] — 默认精选引言文本（默认："Taste is simply knowing which ten details to remove so the essential two can breathe."）。可编辑的核心引言
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/quote-podcast-cover-png-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/quote-podcast-cover-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
