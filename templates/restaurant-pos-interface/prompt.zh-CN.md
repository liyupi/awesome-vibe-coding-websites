> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 餐厅 POS 界面

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款疾速、高触感的触控优先餐厅收银（POS）、餐桌平面图、分账结账与实时厨房显示系统（KDS）终端，完整支持按菜序叫起、忌口与做法备注以及基于 `localStorage` 的状态持久化。

- 目标受众：餐饮软件团队、餐厅经营者，以及正在设计真实前厅 POS 与后厨工作流的 SaaS 构建者。
- 核心目标：在繁忙晚市人机工学场景下提供一眼即明的清晰度与操作速度——超大触控热区、瞬时切换餐桌、真实后厨划单叫起以及零误差账单计算。
- 视觉基调：利落、沉稳、高对比度的运营级实用美学——零多余营销装饰，100% 贴合真实前厅服务动线。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - `npm install`

## 变量
- [BRAND] — 餐厅名称（默认：「余烬小馆」）。原创独立餐厅或餐酒馆名称
- [SERVICE_SHIFT] — 当前营业班次（默认：「晚市营业 · 主厅」）。显示于顶部终端栏的班次徽章
- [SERVER_NAME] — 当前登录服务员（默认：「周予晴」）。当班员工徽章
- [TAX_RATE_LABEL] — 适用消费税率（默认：「8.875%」）。应用于账单小计的税率百分比
- [CURRENCY_SYMBOL] — 货币符号（默认：「¥」）。菜单磁贴与账单上的货币前缀
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/restaurant-pos-interface（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
