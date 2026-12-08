> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 更新日志发布卡片 PNG 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端离线 2x PNG 和矢量 SVG SaaS 更新日志与发布说明公告卡片工作室（[BRAND]，示例 '[SAMPLE_PRODUCT]'、'[SAMPLE_VERSION]'、'[SAMPLE_METRIC]'）。让创始人策划带标签的 `NEW`/`IMPROVED`/`FIXED` 项目符号条目，切换 5 种建筑图形主题和 3 种社交宽高比，并离线导出像素级精准的 2x PNG + 独立 `.svg` 图形。

- 受众：独立 SaaS 创始人、DevRel 团队、开源维护者和发布每周更新日志的产品营销人员。
- 目标：在 30 秒内将纯 git 发布说明转化为机构级社交发布卡片，并保证离线获得清晰的 2x PNG 和 SVG 下载。
- 基调：瑞士平面编辑工作室——干净的校样背景、有力的发布排版、颜色编码的语义徽章，以及零臃肿的设计装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/fraunces（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/fraunces（500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个共享的确定性 SVG 生成器（`src/lib/changelogRenderer.ts`），具备智能多行文本换行功能，使实时预览、独立 `.svg` 下载和离屏 2x HTML5 Canvas `.png` 导出（`2400×1350`、`2160×2160`、`2160×2700`）逐像素一致，且零文本溢出。
  - 将保存的更新日志卡片持久化到 localStorage，并提供真正的 1 键复制 Markdown 更新日志功能。

## 变量
- [BRAND] — 更新日志卡片工作室名称（默认："ShipCard"）。虚构的视觉资产发布工作室
- [BRAND_SLUG] — 小写域名标识（默认："shipcard"）。用于导出的 PNG/SVG 文件名
- [SAMPLE_PRODUCT] — 卡片上的示例 SaaS 产品（默认："Meridian Edge API"）。可编辑的产品名称
- [SAMPLE_VERSION] — 示例发布版本标签（默认："Release v2.8 · Weekly Dispatch"）。可编辑的版本徽章，不含年份
- [SAMPLE_METRIC] — 示例主视觉性能指标（默认："-62% P99 Query Latency"）。可编辑的指标标注框
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/changelog-release-card-png-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/changelog-release-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
