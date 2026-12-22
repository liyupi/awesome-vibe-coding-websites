> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑胶唱片封套与中心标签设计工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一款极具实体触感的 12 英寸黑胶 LP 唱片封套、日系侧腰封（Obi）与圆形盘心标签设计工作室，名为 [BRAND]，默认预载 [DEFAULT_ARTIST] 的专辑「[DEFAULT_ALBUM]」（[CATALOG_NO]）。内置 6 款程序化封面原型、实时半露旋转黑胶唱片预览、正面/背面/盘心标签三视图切换，以及真正的离线 2x HTML5 Canvas PNG 导出功能。

- 目标受众：独立音乐人、电子音乐制作人、DJ、歌单策展人以及编辑类平面设计师。
- 核心目标：让任何人在数秒内即可完全离线打造出极具收藏价值的 12 英寸黑胶唱片视觉、日系侧腰封与盘心贴纸，并一键下载印刷级 2x 方形高清 PNG。
- 整体调性：东京与苏黎世独立黑胶压片厂美学——富有质感的档案卡纸、奔放的胶印爵士双色工艺以及充满爱意的印刷细部。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（严禁使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/space-grotesk (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 实现真正的离屏 HTML5 Canvas 2x PNG 导出引擎（2000×2000 px 锐利方形 PNG），精准还原当前激活的任意视图（含可选侧腰封与细腻复古压环磨损效果的正面 12 英寸封套、背面曲目单封套，或圆形黑胶盘心标签）。

## 变量
- [BRAND] — 黑胶封面工作室名称（默认值：「纹压工坊」）。虚构的黑胶封套设计工具名
- [BRAND_SLUG] — 导出文件名前缀（默认值：「groovepress」）。下载 PNG 时的文件名前缀
- [DEFAULT_ARTIST] — 预载音乐人名称（默认值：「开罗室内乐团」）。虚构的爵士/氛围音乐艺人名
- [DEFAULT_ALBUM] — 预载专辑标题（默认值：「日光漂移录音集」）。虚构的 LP 专辑名称
- [CATALOG_NO] — 预载黑胶唱片编号（默认值：「编号 GP-037 · 立体声 33⅓ 转」）。不含公历年份的档案目录编号
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/vinyl-record-sleeve-label-studio（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vinyl-record-sleeve-label-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
