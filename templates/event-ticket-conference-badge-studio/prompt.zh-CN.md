> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 活动门票会议胸牌工作室

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款离线优先、富有实体印刷触感的会议胸牌与挂绳证件工作室，名为 [BRAND]，预置了一张利落的 [EVENT_NAME] 参会证（[ATTENDEE_NAME] · [ATTENDEE_ORG] · [EVENT_DATES]）。主办方可在多种身份等级（主旨演讲嘉宾、VIP 全通、开发者构建者、媒体记者）之间一键切换，试看 5 套风格鲜明的视觉主题，在胸牌正面与背面议程/Wi-Fi 卡之间自由翻转，并通过 HTML5 Canvas 本地导出高清 2 倍 PNG 文件或打印整洁的 PDF 证件拼版。

- 受众：大会制片人、社区活动组织者、开发者关系负责人以及需要快速产出高质感品牌活动通行证的设计团队。
- 目标：完全离线在数秒内打造可直接印刷与分享的实体/数字会议胸牌，兼具纸质工艺质感与确定性二维码编码。
- 调性：刊物级印刷工坊——利落的瑞士网格排版、真实的挂绳实体感、零花哨干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，确保 HTML5 Canvas 导出文字时直接调用本地打包字体且零跨域画布污染
  - 在 src/barcode.ts 中以纯 TypeScript 编写确定性类 QR 二维定位矩阵与类 Code-128 线性条码生成器（零外部 API），并在 src/canvasExporter.ts 中实现专用的 2 倍高清（900x1320）HTML5 Canvas 导出器，忠实绘制正面或背面胸牌画面，完整包含顶部冲孔挂绳槽、等级色带、排版文字、几何徽标、二维码矩阵与条形码
  - 在 src/content.ts 中基于 [BRAND]、[EVENT_NAME]、[ATTENDEE_NAME]、[ATTENDEE_ORG] 和 [EVENT_DATES] 集中存放默认参会人预设、5 套胸牌主题、4 档身份等级徽章及背面会场日程，并将编辑状态保存至 localStorage

## 变量
- [BRAND] — 工作室应用名称（默认：「胸牌印社」）。虚构的胸牌制作工作室名称
- [EVENT_NAME] — 胸牌上的大会标题（默认：「信号峰会 // 上海」）。虚构的峰会名称
- [ATTENDEE_NAME] — 默认参会者姓名（默认：「苏明月」）。虚构的持证人姓名
- [ATTENDEE_ORG] — 参会者所属公司或工作室（默认：「经纬空间实验室」）。显示在参会者姓名下方
- [EVENT_DATES] — 月/日与场馆行（不含年份）（默认：「10 月 14–16 日 · 西岸 27 号馆」）。切勿包含具体日历年份
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/event-ticket-conference-badge-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/event-ticket-conference-badge-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
