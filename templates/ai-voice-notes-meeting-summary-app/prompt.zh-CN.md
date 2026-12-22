> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 语音笔记会议纪要应用

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一款真正的全屏响应式、移动端优先的 AI 语音笔记与会议纪要 PWA 应用，名为 [BRAND]，面向工作区所有者 [USER_NAME]（[WORKSPACE_LABEL]），预载以「[FEATURED_NOTE]」为首的逼真转写笔记。移动端采用清爽的 4 标签底部导航栏（笔记、录音、行动项、搜索）；桌面端采用自适应分栏工作室布局（左侧边栏 + 笔记列表 + 当前笔记/录音台）。内置富有触感的模拟实时语音录音器，配备动态 HTML5 Canvas 声波图、暂停/继续、时间戳书签，以及一键即时 AI 汇总入库功能；支持带定制 SVG 肖像头像的说话人分离逐字稿、AI 高管摘要、localStorage 持久化的可勾选行动清单、交互式播放进度波形条、标签筛选、关键词搜索与可用的 Markdown (.md) 导出功能。

- 目标受众：产品经理、创业者、记者、研究员，以及正在搭建 AI 语音备忘录或会议助手移动应用原型的独立开发者。
- 核心目标：交付一款触感细腻、具原生质感的移动端优先 PWA 启动模板，无需联网即可体验模拟实时语音采集与深度会议纪要生成。
- 视觉调性：静谧深夜录音室的音频工艺感、清晰利落的字体排印，以及富有触感的珊瑚红/薄荷绿反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中预置 5 条逼真的示例语音笔记（包含「[FEATURED_NOTE]」）、分说话人转写片段、AI 摘要、关键决策与 9 项可执行行动项；将新录音、已勾选任务、书签与编辑内容持久化至 localStorage。
  - 在 HTML5 `<canvas>` 上使用 requestAnimationFrame 模拟实时声学波形（在 prefers-reduced-motion 下提供简洁的静态均衡器降级样式），使录音演示无需申请麦克风权限即可顺畅运行。

## 变量
- [BRAND] — 应用名称（默认值：「声律纪要」）。虚构的 AI 语音笔记 PWA 应用名称
- [USER_NAME] — 工作区所有者姓名（默认值：「林舒然」）。虚构的工作区使用者
- [WORKSPACE_LABEL] — 工作区副标题（默认值：「产品战略 · 核心组」）。简短的工作区说明
- [FEATURED_NOTE] — 默认置顶选中的语音笔记（默认值：「Q3 定价分层与企业版打包同步会」）。默认展开的会议纪要标题
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/ai-voice-notes-meeting-summary-app 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
