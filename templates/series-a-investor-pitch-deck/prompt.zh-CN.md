> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# A 轮融资路演 Deck

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（一家总部位于 [HQ_CITY] 的[CATEGORY]，当前规模 [CURRENT_ARR]，正在进行 [RAISE_AMOUNT] 融资）打造的旗舰级 12 页 16:9 A 轮融资演示文稿。采用黑曜石、暖象牙白与拉丝金的高级编辑美学，内置可点击交互式架构分层图、SVG 同期群留存曲线、可实时拖拽测算的 3 年 ARR 与现金流跑道预测滑块页、完整键盘/触控翻页控制、G 键缩略图总览网格、N 键带实时秒表的演讲备注面板、F 键全屏演示以及整洁的每页一幅 16:9 横版 PDF 打印样式。

- 目标受众：A 轮风险投资合伙人、机构投资人，以及正在路演高增长软件企业的创业创始人。
- 目标：在浏览器内呈现令人过目难忘、数据扎实的可交互路演演示，同时可一键打印为投资人留存版 PDF 材料。
- 调性：高度笃定、严谨克制、创始人本色、以数据立论且达到机构投资人路演水准。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 12 页幻灯片文案、增长数据、同期群留存表、默认 ARR/跑道驱动模型参数、团队成员资料、演讲备注及变量统一保存在单一的 src/content.ts 文件中。
  - 内置专用 @media print 打印样式表，使用 @page { size: 16in 9in landscape; margin: 0; }，打印时自动隐藏控制台与备注栏，以保留原始背景色（print-color-adjust: exact）的方式将全部 12 页整洁输出为每页一幅 16:9 横版页面。
  - 确保每一页幻灯片在 1440x900 桌面端的 16:9 画幅内完整呈现，无内部滚动条或裁切；在 390x844 移动端自动适配为清晰易读的纵向卡片且无横向溢出。

## 变量
- [BRAND] — 创业公司名称（默认值：「Vektor DB」）。虚构创业公司名称
- [CATEGORY] — 产品品类（默认值：「边缘原生 Serverless 数据库运行时」）。一句话概括的产品品类
- [RAISE_AMOUNT] — 目标融资轮次与金额（默认值：「$14M A 轮融资」）。融资诉求主标语
- [CURRENT_ARR] — 当前增长 ARR（默认值：「$2.9M ARR」）。核心 ARR 增长指标
- [HQ_CITY] — 总部所在城市（默认值：「加利福尼亚州旧金山」）。封面与收尾页展示的总部城市
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/series-a-investor-pitch-deck（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/series-a-investor-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
