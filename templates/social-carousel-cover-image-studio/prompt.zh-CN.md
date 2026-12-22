> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 社交轮播封面图工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一款纯浏览器端运行的社交媒体封面与多图轮播创作工作室 [BRAND]，专为 [NICHE] 打造，默认预置一套逼真的 5 页轮播作品（作者 [AUTHOR_HANDLE] 创作的「[DEFAULT_SERIES]」）。左侧工作室属性检查器支持编辑多页卡片、文案、徽标、作者署名、6 套原创视觉主题、强调色与画幅比例（3:4、4:5、16:9）；右侧实时画布精准渲染当前卡片，并通过纯净 HTML5 Canvas 2D 直接导出锐利清晰的 2x 高 DPI PNG 图片，无需任何后端服务，杜绝外部图片污染画布。

- 受众：需要稳定产出风格统一的封面卡片与多图轮播笔记的创作者、技术博主、社媒运营及独立开发者。
- 目标：在一分钟内将零散笔记转化为排版统一、出版物级别的社交封面图与多页轮播图，并直接下载为高清 2x PNG 文件。
- 调性：专注沉静、专业创作工具般的精密感、视觉表现力出众且操作毫不费力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/newsreader (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（600、700）、`@fontsource/inter`（400、500、600）、`@fontsource/newsreader`（600）与 `@fontsource/jetbrains-mono`（400、500），借助 `document.fonts.ready` 确保 Canvas 2D 导出时严格使用本地打包字体。
  - 基于纯 HTML5 Canvas 2D 构建 `src/canvasExport.ts`（无外部图片、零 CORS 污染），以 2x 高清分辨率（例如 3:4 对应 2160x2880，4:5 对应 2160x2700，16:9 对应 2560x1440）精准复刻全部 6 套视觉主题、渐变背景、网格线、强调徽章、多行自动折行标题与正文、页码指示点及作者页脚，并触发真实的 `.png` Blob 下载。
  - 将 6 套主题配置、默认 5 页轮播（「[DEFAULT_SERIES]」）与快速模板预设集中存放于 `src/content.ts`；将编辑内容持久化至 `localStorage`，并提供干净的「重置画册」按钮。

## 变量
- [BRAND] — 工作室工具名称（默认：「叠帧印社」）。虚构的视觉创作工作室名称
- [AUTHOR_HANDLE] — 默认作者署名（默认：「@林澈设计」）。印刻在卡片页脚的创作者署名
- [DEFAULT_SERIES] — 示例轮播系列标签（默认：「界面打磨笔记 · 第 08 辑」）。印在默认示例卡片顶部的眉题标签
- [NICHE] — 内容聚焦领域（默认：「界面设计、字体排版与产品打磨」）。预置示例轮播的创作主题
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/social-carousel-cover-image-studio（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/social-carousel-cover-image-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
