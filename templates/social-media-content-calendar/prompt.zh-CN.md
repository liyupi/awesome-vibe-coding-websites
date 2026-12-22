> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 社交媒体内容日历

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值；其余所有内容保持不变。

## 简介
为独立文具品牌 [BRAND] 构建社媒内容排期工作台。团队正面向 [AUDIENCE] 筹备名为 [CYCLE_NAME] 的四周内容企划周期。打开即直达可操作的排期日历，配备带实拍图的下一篇待发焦点条、充实的周一至周日排期网格，以及一键直达每篇草稿的快捷入口。

- 目标受众：需要一眼掌握拍摄进度、文案撰写与排期发布状态的内容负责人、独立店主或产品摄影师。
- 核心目标：让单人即可流畅编辑真实帖文、切换预览版式、将其拖拽或移至其他时段，刷新页面后在看板中依然精准定位，并随时导出更新后的排期计划。
- 语气风格：平实自然的中文表达，短小具体的标题。写起来像真正懂工艺的文具制作者——知道为什么托盘边缘要做圆角，也清楚胶带卷为何顺手就能取出。

## 技术栈
- 框架：Vite + React + TypeScript
- 样式：原生 CSS
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 将 Vite base 设为 './'，禁用生产环境 source maps，并基于 index.html 解析哈希路由。将文案、种子数据、文件路径与变量默认值统一存放在 src/content.ts 中。
  - 使用单一本地数据适配器读写帖文、素材关联、已保存标签组及当前编辑器草稿。仅在首次使用时初始化排期周期。移动槽位时保持帖文 ID 稳定不变。通过带版本号的 localStorage 持久化修改，并在保存失败时给出清晰提示。
  - 使用具有稳定媒体 ID 与固定尺寸的本地图片。导出 CSV 时在客户端创建 UTF-8 Blob 下载。

## 变量
- [BRAND] — 工作区品牌（默认：「夹果文具」）。用于页眉字标与模拟帖文作者署名的文具工作室名称。
- [CYCLE_NAME] — 排期周期（默认：「书桌编辑特辑」）。为一段不绑定具体公历日期的四周内容企划命名。
- [AUDIENCE] — 目标读者（默认：「正在布置第一张居家书桌的人」）。围绕这群读者撰写帖文标题、正文与常用标签。
- [CAMPAIGNS] — 企划系列名（默认：「色彩上新 / 工作台笔记 / 桌面仪式感」）。按粉、蓝、黄三色顺序提供三个简短系列名，贯穿筛选器、卡片与导出 CSV。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/social-media-content-calendar（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图片说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后直接替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/social-media-content-calendar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
