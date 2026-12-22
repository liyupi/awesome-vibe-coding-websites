> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品路线图演示文稿

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为虚构协作软件产品 [BRAND]（[PRODUCT_AREA]）打造一套 12 页暗色模式产品战略与多季度路线图演示文稿，内置可按工程、设计与增长方向实时筛选的交互式「现在 / 下一步 / 未来」路线图看板、3 个代码渲染的 UI 功能原型、客户反馈柱状图、发布依赖时间线以及内测核心指标。

- 目标受众：公司高管团队、工程负责人、设计主管与核心企业级设计合作伙伴。
- 核心目标：让跨职能团队就产品愿景、战略押注、分阶段交付优先级以及「现在 / 下一步 / 未来」三个阶段的发布依赖关系达成高度一致。
- 整体调性：清晰果断、观点鲜明、以用户实证为驱动、专注产品工艺打磨。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将所有路线图事项、客户反馈数据、依赖关系、内测指标与演讲者备注集中在 src/data/roadmapDeck.ts 中。
  - 在 src/index.css 中配置 @media print 与 @page { size: landscape; margin: 0; }，打印时隐藏外壳控件并将全部 12 页幻灯片按每页一幅精准输出。
  - 将幻灯片页码同步至 URL 哈希（#/slide/1..12），支持键盘快捷键（方向键、Space、Home、End、G、N、F、Escape）及移动端滑动翻页。

## 变量
- [BRAND] — 产品名称（默认：「云绘协流」）。虚构的协作软件产品名称
- [PRODUCT_AREA] — 核心平台方向（默认：「多人实时规划与文档协作」）。产品核心支柱描述
- [HORIZON_LABEL] — 规划周期徽章（默认：「三季度产品路线图」）。不含具体年份的周期徽章
- [BETA_COHORT] — 设计伙伴内测规模（默认：「185 支客户团队」）。内测指标背景
- [PRODUCT_LEAD] — 主讲人姓名与头衔（默认：「林舒遥，产品副总裁」）。虚构的产品负责人
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/product-roadmap-presentation-deck（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/product-roadmap-presentation-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
