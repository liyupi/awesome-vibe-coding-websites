> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 引言与播客封面 PNG 工作室

请严格按照以下规范构建本网站。请将所有 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款纯客户端离线的 2x PNG 与矢量 SVG 出版级引言卡片及播客单集封面工作室（[BRAND]，示例节目「[SAMPLE_SHOW]」，「[SAMPLE_EP]」，引言「[SAMPLE_QUOTE]」）。内置 5 套美术馆级布面装帧/曜石黑/新闻纸主题、生成式声波条、3 种社交与封面比例，以及像素级精准的离线 2x PNG 与独立 SVG 导出功能。

- 受众：播客制作人、Newsletter 作者、非虚构作家、创始人内容写作者以及音频叙事创作者。
- 目标：无需在千篇一律的社交模板中反复折腾，20 秒内即可制作出极具书籍编辑质感的引言卡片与锐利清晰的播客单集封面。
- 调性：温润的文学专著工作室气质——利落的衬线体引号装饰、沉静中性的校样台底色，以及外科手术般迅捷的离线导出体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 使用相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 以及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建共享的确定性 SVG 生成器（`src/lib/quoteRenderer.ts`），支持智能多行排版自动折行、精致的引号装饰以及基于随机种子的生成式声波条，确保实时预览、独立 `.svg` 下载以及离屏 2x HTML5 Canvas `.png` 导出在方形、宽屏与竖屏三种版式下 100% 一致且绝无文字裁切。
  - 使用 localStorage 持久化保存的卡片，并内置 6 张精选的一键起步示例卡片。

## 变量
- [BRAND] — 引言与封面工作室名称（默认：「印语工坊」）。虚构的出版级视觉资产工作室名称
- [BRAND_SLUG] — 小写域名标识（默认：「yinyu」）。用于导出的 PNG/SVG 文件名
- [SAMPLE_SHOW] — 默认播客或出版物标题（默认：「器物工艺通讯」）。可编辑的节目/刊物标题
- [SAMPLE_EP] — 默认单集/期号标签（默认：「第 34 期 · 38 分钟 · 第三季」）。不含年份的可编辑元数据胶囊
- [SAMPLE_QUOTE] — 默认主视觉引言文本（默认：「所谓品味，不过是懂得删去哪十处多余的细节，好让最关键的两处得以呼吸。」）。可编辑的核心引言
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/quote-podcast-cover-png-studio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同的篇幅、调性与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效须严格保持一致。
请将所有文案、图片路径和链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/quote-podcast-cover-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
