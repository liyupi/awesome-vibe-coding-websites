> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 年度回顾故事卡片工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个大胆、离线优先的年度回顾海报与故事卡片工作室，名为 [BRAND]，预置了一套 5 张卡片的赛季回顾卡组，用于 [SUBJECT_NAME]（[SUBJECT_HANDLE]），突出展示“[HERO_NUMBER] [HERO_UNIT]”。让用户自定义每一项统计数据、在 9:16 Story 与 1:1 Square 格式之间切换、切换 6 种鲜艳的设计师调色板，并通过 HTML5 Canvas 在本地导出真正的 2x PNG 作品。

- 受众：创作者、开发者、创始人、健身追踪用户，以及制作可病毒式传播的年度回顾图形的 SaaS 营销团队。
- 目标：在完全离线、无账号墙的情况下，数秒内生成鲜艳、出版级品质的 1080x1920（9:16）或 1080x1080（1:1）回顾卡片。
- 基调：高能量的庆祝式编辑风格——强烈的色彩对比、清晰而纪念碑式的数字、零企业式的平庸感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/bricolage-grotesque（500、600、700、800）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600），使 HTML5 Canvas 渲染保持 100% 本地且不受污染
  - 在 src/canvasExporter.ts 中构建一个专用的纯 HTML5 2D Canvas 渲染器，在 1080x1920（9:16）或 1080x1080（1:1）下准确渲染全部 5 种卡片模板（Headline Stat、Top 3 Ranked Bars、Rhythm Spark Chart、Streak Seal、Archetype Persona）的全部 6 种视觉风格，并通过 canvas.toBlob() 触发真实的 .png 下载
  - 将 5 张预填充的回顾卡片、6 个视觉主题预设和原型预设集中到 src/content.ts 中，以 [BRAND]、[SUBJECT_NAME]、[SUBJECT_HANDLE]、[HERO_NUMBER] 和 [HERO_UNIT] 为键，并支持 localStorage 草稿持久化

## 变量
- [BRAND] — 回顾工作室名称（默认："RecapPress"）。虚构的回顾卡片创建器名称
- [SUBJECT_NAME] — 创作者或团队名称（默认："Leo Navarro"）。显示在回顾卡片上
- [SUBJECT_HANDLE] — 创作者账号名（默认："@leoships"）。显示在卡片页脚
- [HERO_NUMBER] — 卡片 1 的标志性指标（默认："428"）。头条回顾数字
- [HERO_UNIT] — 卡片 1 指标标签（默认："Design Commits Merged"）。主统计数字下方的副标题
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/annual-recap-story-card-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/annual-recap-story-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
