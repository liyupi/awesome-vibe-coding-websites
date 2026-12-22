> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 设计系统规范演示文稿

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND]（[SYSTEM_VERSION]）的 12 页 16:9 瑞士建筑风视觉识别与 UI 设计系统演示文稿，由 [LEAD_AUTHOR] 执笔。幻灯片内嵌实时可交互的设计标本：点击即复制的色彩 Token 及实时 WCAG 对比度读数、实时字阶字重切换器、间距/圆角标尺、交互式组件状态展示、SVG 动效缓动曲线，以及「推荐 vs 忌用」对照案例，并配备键盘/滑动导航、G 键总览网格、N 键讲稿备注与计时器、F 键全屏以及横版打印 CSS。

- 受众：宣讲与评审 UI 基础规范的设计师、前端工程师及品牌团队。
- 目标：将设计系统宣讲会转化为一份可实时触碰检视的规格演示文稿，让每一项 Token 与组件状态都一目了然。
- 语调：建筑感、瑞士理性主义、锋利精准。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 为色彩 Token 色块实现点击复制十六进制色值功能，附带优雅的「已复制」视觉确认提示与实时 WCAG AA/AAA 对比度读数。
  - 支持 ArrowLeft/ArrowRight/Space/Home/End 键盘导航、触摸滑动、G 键总览网格弹窗、N 键讲稿备注与计时器、F 键全屏，以及 @media print 横版 PDF 导出。

## 变量
- [BRAND] — 设计系统名称（默认值：「格构设计系统」）。虚构的设计系统标题
- [SYSTEM_VERSION] — 规范版本徽章（默认值：「v2.4 · 核心基础规范」）。展示于封面
- [LEAD_AUTHOR] — 作者署名（默认值：「娜迪亚·科瓦尔斯基，首席系统设计师」）。主讲人署名
- [MANIFESTO] — 核心宣言（默认值：「几何见精准，克制显温情。」）。封面宣言语句
- [TOKEN_PREFIX] — CSS 变量前缀（默认值：「--fg-」）。展示于 Token 卡片上的变量前缀
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/design-system-guidelines-deck 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构重写每一处标题、段落、标签与图像说明。布局、配色、排版与动效保持原样。
请将所有文案、图像路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/design-system-guidelines-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
