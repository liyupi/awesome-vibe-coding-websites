> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工意式冰淇淋与甜点屋官网

请严格按照下方规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉系统、布局、字体与动效规范保持不变。

## 简介
面向日光雪花石雕塑感 DTC 美学的米兰风格手工意式冰淇淋（Gelato）与甜点屋旗舰官网。整体融合定制微距美食摄影、支持实时卡路里与过敏原提示的 4 味 / 6 味季节风味礼盒定制器、意大利产区原料溯源档案、侧滑品鉴购物袋抽屉以及品鉴沙龙桌位预约流程。

- 目标受众：注重设计审美的美食消费者、社区常客、精致甜点送礼客群，以及计划预约午后冰淇淋与甜点品鉴沙龙的旅行者。
- 核心目标：在传达小批量原料溯源与雕塑感奢华工艺的同时，高效引导访客下单季节风味礼盒并完成品鉴沙龙预约。
- 品牌语气：温暖、富有感官层次、从容克制且具触感——宛如米兰策展画廊与晨间手工甜点吧台的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态资源在任意子目录下均能正常解析。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)，并在 tailwind.config.ts 中将其映射至 font-serif、font-sans 与 font-mono。
  - 将全部品牌文案、风味清单、营养与过敏原元数据、原料溯源条目、沙龙预约时段、FAQ 以及本地图片路径集中维护在 src/content.ts 中。
  - 将品鉴购物袋商品及最近一次沙龙预约凭证持久化存储在基于 [BRAND] 派生的 localStorage 键下，并在初始状态保持清晰预填充，避免空态割裂。

## 变量
- [BRAND] — 甜点屋品牌名（默认值：「索拉托甜点屋」）。虚构的手工意式冰淇淋与甜点屋名称
- [CITY] — 所在城市与街区（默认值：「米兰布雷拉街区」）。显示于顶栏元信息、首屏印记与沙龙页脚
- [TAGLINE] — 首屏编辑副标题（默认值：「甄选单一果园当季鲜果与坚果，以低温深井缸小批量慢搅而成的手工冰淇淋与晨烤酥点。」）。1–2 句精炼阐述
- [FOUNDER] — 主理甜点大师（默认值：「洛伦佐·费雷蒂」）。工艺宣言中署名的虚构主厨姓名
- [PRIMARY_CTA] — 首屏主行动按钮文案（默认值：「定制季节风味礼盒」）。点击平滑滚动至交互式风味礼盒定制区
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/artisan-gelato-pastry-maison-website（默认保留；如不需要可删除此行）

下方「页面与区块」中的示例文案均按默认变量编写。若你替换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，以便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-gelato-pastry-maison-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
