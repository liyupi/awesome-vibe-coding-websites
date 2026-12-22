> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 年度回顾数据卡片生成器

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余所有规范保持不变。

## 简介
一款名为 [STUDIO_BRAND] 的交互式年度里程碑与年终回顾视觉卡片生成器，预载了 [PERSON_NAME]（[PERSON_HANDLE]）的「[RECAP_TITLE]」及头条专注数据「[HEADLINE_METRIC]」。整体包含左侧实时编辑面板（内置 3 套一键人设预设：开发者年度、创始人年度、创作者年度；4 套鲜明艺术主题皮肤，默认采用暖色调孔版印刷海报；支持实时编辑数据指标、技能、常用工具与高光成就）、居中的双模式预览舞台（可在 3:4 可分享总结海报与交互式可点击 5 卡故事画册播放器间自由切换），以及原生基于 HTML5 Canvas 渲染、零跨域污染的 2 倍高清 PNG 海报导出功能——所有编辑状态均持久化保存在 `localStorage` 中。

- 目标受众：希望制作可分享年终盘点里程碑海报与故事卡片的开发者、独立创始人、创作者、设计师与产品团队。
- 核心目标：为所有人提供一个即开即用、趣味十足、免登录的浏览器海报工坊，轻松设计并导出清晰锐利的编辑级年度回顾卡片。
- 语调风格：俏皮又不失艺术指导质感，富有明快的平面印刷活力与扎实的触感控件体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/syne`（700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 编写干净独立的原生 HTML5 Canvas 渲染器（`src/exportPoster.ts`），直接将当前所选主题背景、几何网点/孔版印刷肌理、排版文字、12 个月产出柱状折线图、环形专注度仪表盘、技能标签胶囊与高光成就绘制导出为 `1080×1440`（2 倍 3:4）PNG Blob 下载——零外部资源依赖，确保 `canvas.toBlob` 永不触发跨域污染（taint）。
  - 将 3 套趣味人设预设（开发者年度、创始人年度、创作者年度）、4 套视觉主题与 5 页故事卡片定义集中存放在 `src/content.ts` 中，并将当前编辑内容持久化至 `localStorage`。

## 变量
- [STUDIO_BRAND] — 生成器工具名称（默认：「岁印工坊」）。虚构的视觉回顾生成器名称
- [PERSON_NAME] — 默认创作者姓名（默认：「陆知行」）。虚构的开发者/创作者姓名
- [PERSON_HANDLE] — 社交账号标识（默认：「@luzhixing.dev」）。展示在海报底部的简短账号名
- [RECAP_TITLE] — 海报版本标题（默认：「开发者年度 · 特别版」）。海报顶部主标题标签
- [HEADLINE_METRIC] — 头条专注时长指标（默认：「2,140 小时」）。核心焦点时长指标
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/year-in-review-data-card-generator（默认：yes；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的篇幅、语调和结构改写每一条标题、段落、标签与画面信息。布局、配色、字体与动效保持原规范不变。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），并按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/year-in-review-data-card-generator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
