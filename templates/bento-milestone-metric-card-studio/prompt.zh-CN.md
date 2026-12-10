> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Bento 里程碑指标卡片工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的模块化便当（bento）里程碑卡片工作室，预载了一套清晰的里程碑展示内容，用于展示“[DEFAULT_PRODUCT]”庆祝“[DEFAULT_METRIC]”（“[EXPORT_BADGE]”）。让创始人可以切换主题、预设、宽高比、磁贴可见性以及自定义文案/数字，然后离线导出清晰的 2x HTML5 Canvas PNG。

- 受众：独立 SaaS 创始人、开源维护者、产品营销人员和新闻通讯创作者。
- 目标：将原始收入、星标数或用户里程碑转化为令人驻足滑动的便当图形卡片，几秒内即可分享，无需打开笨重的设计软件。
- 基调：现代编辑设计工具——鲜明的色彩工艺、锐利的表格数字、轻松触达的质感打磨。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/bricolage-grotesque（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/bricolage-grotesque（600、700、800）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个真正的高分辨率 HTML5 Canvas 2x PNG 导出引擎，将当前激活的便当布局、所选主题调色板、圆角磁贴、主指标、迷你折线面积图、目标进度环、引言磁贴和微妙的背景颗粒离线渲染到一个真正可下载的 .png 文件中。

## 变量
- [BRAND] — 工作室工具名称（默认："BentoProof"）。虚构的视觉卡片工作室品牌
- [BRAND_SLUG] — 导出文件名前缀（默认："bentoproof"）。用于导出的 PNG 文件名
- [DEFAULT_METRIC] — 预加载的主视觉里程碑指标（默认："$15,400 MRR"）。初始标题里程碑数字
- [DEFAULT_PRODUCT] — 卡片上预加载的初创公司名称（默认："RelayDesk"）。卡片上展示的虚构 SaaS 产品
- [EXPORT_BADGE] — 页眉能力徽章（默认："2x Retina PNG · Zero Watermark"）。顶部栏质量胶囊标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/bento-milestone-metric-card-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bento-milestone-metric-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
