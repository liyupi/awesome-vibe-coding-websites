> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 空间计算操作系统主题演讲幻灯片

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
一套面向搭载 [OS_NAME] 的空间计算硬件 [BRAND] 的 10 页 16:9 交互式新品发布主题演讲幻灯片（「[HEADLINE_SPEC]」、「[KEYNOTE_TAG]」）。将光学玻璃级演示工艺与实时空间景深探索、交互式光学清晰度滑块以及爆炸视图硬件结构图融为一体。

- 目标受众：硬件产品团队、空间计算开发者、工业设计师与硬科技投资人。
- 目标：构建一座极具权威感的硬件发布会演讲舞台，将高密度光学、芯片与延迟参数转化为可亲手操控的交互演示。
- 语气与氛围：精密工业工程美学——通透光学质感、锋锐利落排版，拒绝浮夸噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/index.css 中编写专用 @media print 打印样式表，隐藏导航 HUD/弹窗/讲稿，以精确 16:9 横向比例逐页（break-after: page）输出全部 10 页幻灯片。

## 变量
- [BRAND] — 空间计算硬件产品名称（默认值："曜弧空间"）。虚构头显 / 空间计算机名称
- [BRAND_SLUG] — 小写域名标识（默认值："luminaarc"）。用于 SDK 命令行与媒体联络邮箱
- [OS_NAME] — 操作系统名称（默认值："ArcOS 3.0"）。空间操作系统标识
- [HEADLINE_SPEC] — 旗舰光学参数行（默认值："72 PPD Micro-OLED · 9.4ms 运动至光子延迟"）。首屏核心工程亮点文案
- [KEYNOTE_TAG] — 演讲眉标徽章（默认值："新品主题演讲 · 空间计算架构"）。幻灯片顶部眉标
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/spatial-computing-os-keynote-deck（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/spatial-computing-os-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
