> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 京都单品手打抹茶茶道电商官网

请严格按照下方规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉系统、布局、字体与动效规范保持不变。

## 简介
采用新禅意 / 新中式手工和纸美学打造的京都单一品种仪式级抹茶与手工茶碗 DTC 精品电商官网。整体融合日光微距抹茶摄影、配备 SVG 感官雷达图的单品风味选择器、薄茶/浓茶双模式手打抹茶计时器、茶罐周期订阅配置器及侧滑购物袋抽屉。

- 目标受众：精品茶饮爱好者、居家抹茶仪式践行者、精品咖啡茶饮主理人，以及注重审美的美食礼赠消费者。
- 核心目标：深入普及单一品种抹茶风土与点茶工艺，同时自然驱动高频茶罐周期订阅与手工茶器转化。
- 品牌语气：静谧、精准、富于植物本味且敬重手作工艺——融合画廊编辑沉静感与明快直觉的 DTC 购物体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态产物可在任意嵌套路径下正常运行。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)，并在 tailwind.config.ts 中建立字体族映射。
  - 将全部单一品种风味评分、点茶计时序列、订阅定价档位、手工茶碗商品、FAQ 与本地图片路径集中存放在 src/content.ts 中。
  - 将购物袋商品与当前选中的茶树品种持久化存储在基于 [BRAND] 派生的 localStorage 键中。

## 变量
- [BRAND] — 抹茶工坊品牌名（默认值：「雾丘茶寮」）。虚构的京都仪式级抹茶品牌名
- [ORIGIN] — 产区标签（默认值：「京都宇治川谷」）。显示于顶栏印记与石磨工坊档案
- [TAGLINE] — 首屏风土宣言（默认值：「芦苇覆盖遮荫的单一品种初摘碾茶，按单以低温花岗岩石磨现磨锁鲜。」）。精炼首屏导语
- [MILL_MASTER] — 首席制茶石磨师（默认值：「佐藤晴人」）。石磨工艺章节中署名的虚构匠人姓名
- [PRIMARY_CTA] — 首屏主行动按钮（默认值：「定制抹茶周期订阅」）。平滑滚动至茶罐订阅配置区
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/artisan-kyoto-matcha-ceremony-storefront（默认保留；如不需要可删除此行）

下方「页面与区块」中的示例文案均按默认变量编写。若你替换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，以便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-kyoto-matcha-ceremony-storefront?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
