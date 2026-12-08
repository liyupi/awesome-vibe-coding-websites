> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 黑胶唱片封套标签工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个触感十足的 12 英寸黑胶唱片封套、日式 obi 条（侧标）与中心圆盘标签工作室，面向 [BRAND]，预置 '[DEFAULT_ALBUM]'（[DEFAULT_ARTIST]，[CATALOG_NO]）。包含 6 种程序化封套原型、实时探出旋转黑胶预览、正面/背面/标签视图，以及真实的离线 2x HTML5 Canvas PNG 导出。

- 受众：独立音乐人、电子音乐制作人、DJ、歌单创作者和编辑类平面设计师。
- 目标：让任何人都能在几秒内制作出标志性、收藏级的 12 英寸黑胶唱片视觉作品、obi 条和圆盘标签，并完全离线下载可打印的 2x 方形 PNG。
- 基调：东京与苏黎世独立唱片压制工坊——触感十足的档案纸板、大胆的胶印爵士色彩工艺、充满爱意的印刷细节。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/space-grotesk（500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个真正的离屏 HTML5 Canvas 2x PNG 导出引擎（2000×2000 px 清晰方形 PNG），忠实渲染当前激活的视图（Front 12" Sleeve 带可选 Obi Strip 和微妙的复古环形磨损、Back Tracklist Sleeve 或 Circular Center Vinyl Label）。

## 变量
- [BRAND] — 黑胶唱片封套工作室名称（默认："GroovePress"）。虚构的唱片封套设计工具
- [BRAND_SLUG] — 导出文件名前缀（默认："groovepress"）。下载 PNG 的文件名前缀
- [DEFAULT_ARTIST] — 预载艺术家名称（默认："KAIRO ENSEMBLE"）。虚构的爵士/氛围音乐艺术家
- [DEFAULT_ALBUM] — 预载专辑标题（默认："SOLAR DRIFT SESSIONS"）。虚构的 LP 专辑标题
- [CATALOG_NO] — 预载黑胶目录编号（默认："CAT. NO. GP-037 · STEREO 33⅓"）。不使用日历年；为档案式目录编号
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/vinyl-record-sleeve-label-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/vinyl-record-sleeve-label-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
