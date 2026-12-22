> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 杂志编辑风提案演示模板

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
一套视觉表现力极强的 12 页创意战役与品牌叙事提案演示文稿，由 [STUDIO_NAME] 为 [CLIENT_BRAND] 呈献（主题：「[CAMPAIGN_TITLE]」，期号：「[SEASON_ISSUE]」，媒介与制作总预算：「[TOTAL_BUDGET]」），整体采用独立纸质杂志的装帧美学。全案包含 6 幅风格高度统一的棚拍编辑摄影，分布于不对称全幅跨页中（同一视图绝不重复出现同一张照片），搭配超大号衬线展示字体、实时可切换的「方案 A vs 方案 B」创意方向对比页、色彩与字体情绪板、媒介投放排期表、交互式预算分配拆解以及压轴致谢封底。支持方向键 / 空格键 / 滑动翻页、G 键总览网格、N 键演讲备注 + 计时器、F 键全屏演示以及 @media print PDF 导出。

- 受众：品牌总监、创意代理商、艺术指导及负责整合品牌战役与创意方向提案的市场负责人。
- 目标：以独立纸质专著般的触感风度呈现创意作品，同时在浏览器中提供实时互动的创意方向比对体验。
- 调性：编辑感、敏锐文化洞察、强艺术指导、自信而克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400, 400 italic)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将「素材」章节列出的全部 6 幅统一风格棚拍编辑摄影下载至 public/assets/，并通过相对路径 ./assets/<file> 引用（运行时零外部图片盗链）。
  - 将全部 12 组跨页、方案 A vs 方案 B 创意方向数据集、媒介投放日历、预算档位及演讲者备注集中存于 src/content.ts，并内置横向 16:9 的 @media print 打印样式表。

## 变量
- [STUDIO_NAME] — 创意工作室名称（默认：「马索创意事务所」）。虚构的品牌与艺术指导工作室
- [CLIENT_BRAND] — 客户品牌名称（默认：「曦石器物」）。虚构的设计/植物香氛客户
- [CAMPAIGN_TITLE] — 战役主标题（默认：「光影自带落款」）。杂志编辑风战役标题
- [SEASON_ISSUE] — 期刊/季节眉标（默认：「秋季专刊 · 第 09 卷」）。杂志风格页眉期号
- [TOTAL_BUDGET] — 战役总预算数字（默认：「$360,000」）。整合营销战役总预算
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/editorial-magazine-pitch-deck（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/editorial-magazine-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
