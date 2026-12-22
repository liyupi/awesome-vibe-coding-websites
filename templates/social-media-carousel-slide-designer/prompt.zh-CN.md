> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 社交媒体轮播图设计器

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款疾速、离线优先的可视化轮播图创作工作室 [BRAND]，预置一套由 [AUTHOR_NAME]（[AUTHOR_HANDLE]）创作、主题为“[DECK_TOPIC]”的精致 6 页轮播卡片。创作者可自由编辑每页文案、在 6 套风格鲜明的设计师配色方案与 5 种结构化版式间随心切换、一键切换 4:5 与 1:1 画幅，并通过纯浏览器 HTML5 Canvas 离线导出锐利的 2x 高清 PNG 图片。

- 目标受众：创业者、独立开发者、开发者布道师、B2B 营销人员与专栏作者——希望无需为臃肿的云端设计工具付费，即可高效产出高质感图文轮播。
- 目标：完全离线状态下，让创作者在两分钟内从原始想法快速产出可直接发布的 1080x1350（4:5）或 1080x1080（1:1）出版级轮播 PNG。
- 语气与调性：利落的工作室实用美学——富有触感的创意工具质感，让中央画面舞台牢牢占据视觉焦点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对路径 ./assets/... 资源引用
  - 在 src/main.tsx 中导入 @fontsource/bricolage-grotesque (500, 600, 700, 800)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，确保 Canvas 字体渲染 100% 本地完成且绝不触发跨域画布污染
  - 在 src/canvasExporter.ts 中实现专属纯 HTML5 2D Canvas 幻灯片渲染器，精准还原每一种版式（封面吸睛钩子、核心大数字、前后对比分栏、代码/框架卡片、收尾行动号召）、主题背景、装饰网格/点缀、自动换行排版、页码计数及作者页脚，严格按 1080x1350（4:5）或 1080x1080（1:1）分辨率渲染，并通过 canvas.toBlob() 下载真实 .png 文件
  - 在 src/content.ts 中基于 [BRAND]、[AUTHOR_NAME]、[AUTHOR_HANDLE]、[DECK_TOPIC] 与 [CTA_LABEL] 存放初始 6 页轮播图组与 6 套主题定义，并在 src/storage.ts 中实现 localStorage 草稿自动持久化

## 变量
- [BRAND] — 工作室应用名称（默认：“滑卡工坊”）。虚构的轮播图工作室品牌
- [AUTHOR_NAME] — 创作者显示名称（默认：“林玛雅”）。显示在每页底部作者栏
- [AUTHOR_HANDLE] — 创作者账号标识（默认：“@mayabuilds”）。显示在每页底部作者栏
- [DECK_TOPIC] — 默认第 1 页封面标题（默认：“让转化率翻倍的 7 个定价页微调”）。预加载封面页标题
- [CTA_LABEL] — 尾页行动号召文案（默认：“收藏这份增长手册并转发给创业伙伴”）。显示在最终 CTA 页
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/social-media-carousel-slide-designer（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/social-media-carousel-slide-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
