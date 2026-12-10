> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Artisanal Sourdough Bakery Mill House

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[CITY_NEIGHBORHOOD]）打造一个阳光充沛的编辑风格网站。[BRAND] 是一家小批量石磨酸面团面包店，由 [HEAD_BAKER] 主理，以 [SIGNATURE_LOAF] 闻名（[OPEN_HOURS]）。网站以 4 张真实的编辑风格日光照片为核心，搭配一个交互式每小时出炉时间表（Hourly Oven Release Schedule）、一个 4 种谷物面粉水合探索器（4-grain Flour Hydration Explorer），以及一个早晨自取／批发盒订购计算器（Morning Pickup / Wholesale Box Order Calculator）。

- 受众：本地社区面包爱好者、精品咖啡馆批发买家，以及美食文化旅行者。
- 目标：在首屏立即传达令人无法抗拒的 crust-and-crumb 工艺，同时让顾客查看实时出炉时间并组建早晨预订订单。
- 基调：温暖的日光烹饪编辑风格——有触感的纸张、陶土色的面包皮、诚实的工艺，零通用餐厅陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 从 https://media.vibefather.ai/assets/9428890a-2882-4bd6-949b-aec57454b965/ 下载全部 4 张托管的真实摄影图版到 public/images/，并通过相对的 ./images/... 路径引用
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）
  - 将面包店故事、每小时烤箱时间表、4 种石磨谷物、面包菜单和取货时段集中到 src/content.ts 中，以 [BRAND]、[CITY_NEIGHBORHOOD]、[HEAD_BAKER]、[OPEN_HOURS] 和 [SIGNATURE_LOAF] 为键，并将客户的预购购物篮持久化到 localStorage

## 变量
- [BRAND] — 面包店名称（默认：“Hearth & Mill”）。虚构的酸面团烘焙坊名称
- [CITY_NEIGHBORHOOD] — 街区副标题（默认：“River Market · Stone Mill & Bakehouse”）。显示在顶部报头
- [HEAD_BAKER] — 主烘焙师姓名（默认：“Hannah & Tomas Reed”）。虚构的烘焙师创始人
- [OPEN_HOURS] — 每周营业时间（默认：“Wed – Sun · 07:00 until sold out”）。显示在页眉和到访区块
- [SIGNATURE_LOAF] — 招牌炉火面包（默认：“36-Hour Red Fife Country Loaf”）。主推招牌面包
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/artisanal-sourdough-bakery-mill-house（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisanal-sourdough-bakery-mill-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
