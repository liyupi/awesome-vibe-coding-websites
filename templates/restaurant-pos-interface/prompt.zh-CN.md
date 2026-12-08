> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 餐厅 POS 界面

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个快速、触感优先的触屏餐厅销售点（POS）、餐厅平面图、分单结算以及实时厨房显示系统（KDS）终端，支持按道次出餐、饮食定制项以及 localStorage 状态持久化。

- 受众：酒店餐饮软件团队、餐厅运营者，以及正在设计贴近真实的前厅 POS 与后厨厨房工作流的 SaaS 构建者。
- 目标：在繁忙晚餐服务的人体工学条件下交付毫不含糊的速度与清晰度——大尺寸触控目标、即时换桌、真实厨房小票出单，以及严丝合缝的账单计算。
- 语气：利落、沉稳、高对比度的运营工具感——零装饰性营销外壳，100% 真实的楼面服务人体工学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 餐厅名称（默认："Bistro Ember"）。虚构的独立餐厅或酒吧名称
- [SERVICE_SHIFT] — 当前服务班次（默认："Dinner Service · Main Floor"）。顶部终端栏中的班次徽章
- [SERVER_NAME] — 已登录的服务员（默认："Maya R."）。当前在岗员工徽章
- [TAX_RATE_LABEL] — 当地销售税率（默认："8.875%"）。应用于账单小计的税率百分比
- [CURRENCY_SYMBOL] — 货币符号（默认："$"）。菜单卡片和账单上的货币前缀
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/restaurant-pos-interface（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
