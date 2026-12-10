> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 活动门票会议徽章工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的触感优先、离线优先的会议胸牌与挂绳门票工作室，预置了一张为 [EVENT_NAME] 精心制作的参会者通行证（[ATTENDEE_NAME] · [ATTENDEE_ORG] · [EVENT_DATES]）。让组织者可以切换角色层级（Keynote Speaker、VIP All-Access、Builder、Press），测试 5 种独特的视觉主题，在正面胸牌（Front Badge）与背面日程/Wi-Fi 通行证（Back Schedule/Wi-Fi Pass）之间翻转，并通过 HTML5 Canvas 在本地导出清晰的 2x PNG 文件，或打印干净的 PDF 胸牌页。

- 受众：会议制作人、社区组织者、开发者关系负责人，以及生成清晰品牌活动通行证的设计团队。
- 目标：在离线状态下几秒内制作出可打印、可分享的数字/实体会议胸牌，具备触感实体工艺和确定性 QR 码。
- 基调：编辑式印刷工作室——清晰的瑞士排版、实体挂绳的存在感、零花哨杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600），使 HTML5 Canvas 文本导出使用本地打包字体而不会污染画布
  - 在 src/barcode.ts 中编写纯 TypeScript 的确定性类 QR 二维定位图案矩阵和 Code-128 风格线性条码生成器（零外部 API），并在 src/canvasExporter.ts 中编写专用的 2x 高 DPI（900x1320）HTML5 Canvas 导出器，忠实绘制正面或背面徽章图稿，包括打孔挂绳槽、等级色带、排版、几何徽标、QR 矩阵和条码
  - 在 src/content.ts 中存储默认参会者预设、5 个徽章主题、4 个等级徽章和背面场地日程，以 [BRAND]、[EVENT_NAME]、[ATTENDEE_NAME]、[ATTENDEE_ORG] 和 [EVENT_DATES] 为键，并将编辑保存到 localStorage

## 变量
- [BRAND] — Studio 应用名称（默认："PassPress"）。虚构的徽章制作工作室名称
- [EVENT_NAME] — 徽章上的会议标题（默认："SIGNAL SUMMIT // SF"）。虚构的峰会名称
- [ATTENDEE_NAME] — 默认参会者姓名（默认："Amina Patel"）。虚构的通行证持有人姓名
- [ATTENDEE_ORG] — 参会者公司或工作室（默认："Meridian Spatial"）。显示在参会者姓名下方
- [EVENT_DATES] — 月/日与展厅行（不含年份）（默认："OCT 14–16 · PIER 27"）。绝不包含日历年
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/event-ticket-conference-badge-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/event-ticket-conference-badge-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
