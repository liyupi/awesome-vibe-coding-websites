> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 高级餐饮烹饪概念演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
为 [BRAND]（[CITY_LOCATION]）制作一份 12 页 16:9 交互式餐饮投资人路演幻灯片，该餐厅是一家私密型 [SEAT_COUNT] 座季节性品鉴菜单餐厅，由主厨兼创始人 [CHEF_NAME] 主理。编辑级高级餐饮配色方案交替使用浓郁烟熏浓缩咖啡色（#161210）、暖羊皮纸亚麻色（#F6F1E7）、做旧黄铜色（#B8925A）和植物橄榄绿（#4B5D45），并以 4 张原创 Nano Banana 摄影作品为视觉锚点，图片下载自 https://media.vibefather.ai/assets/439dd089-6a02-4ff4-b7cf-45502766339f/。12 页清晰锐利的 16:9 幻灯片，带有博物馆般的克制感：（01）封面图版，使用 culinary-hero-tasting-plate.webp（雕塑感石陶菜品置于右侧三分之一处，诗意的 Cormorant Garamond 衬线标题 [BRAND] + 副标题置于带阴影的左侧）；（02）烹饪论点与区域风土哲学；（03）空间体验与 12 座炉火吧台，使用 culinary-chefs-counter-interior.webp + 声学/灯光提示；（04）季节性微采购与采集网络，使用 culinary-raw-seasonal-ingredients.webp + 4 季农场半径指标；（05）九道式品鉴进程（结构化的逐幕菜单弧线，含节奏韵律）；（06）酒窖与零酒精配餐项目，使用 culinary-sommelier-glassware-cellar.webp + 68% 配餐利润率标注；（07）交互式翻台率与单位经济模型（真正可交互：吧台座位 10-20、品鉴价格 $180-$320、配餐附加率 40%-85%、每周营业晚数 4-6 的实时滑块，动态重算年总营收、主要成本百分比、年 EBITDA 和投资人回本月数，并配有实时 SVG 营收结构堆叠条形图）；（08）资本配置与建店预算（厨房炉火、洞石木作、酒窖库存、营运资金的 SVG 分解图）；（09）领导力与烹饪资历（为 [CHEF_NAME]、饮品总监和总经理设定的虚构角色）；（10）开业前里程碑与创始会员俱乐部（Phase 01-04，不含日历年份）；（11）发行结构与投资人餐饮特权（目标募资额、优先回报、私人沙龙买断额度）；（12）结尾私人品鉴邀请（[CONTACT_EMAIL]）。完整键盘操作（Left/Right/Space/Home/End）、触摸滑动、底部进度轨、G 幻灯片总览网格、N 演讲者备注 + 实时计时器、F 全屏，以及 @media print 每页 1 张幻灯片的 PDF 导出。

- 受众：主厨兼创始人、米其林级别餐饮集团、精品餐厅投资人，以及正在路演新品鉴菜单餐厅的餐饮概念开发者。
- 目标：交付一份触感丰富、诱人且财务可信的 16:9 餐饮投资人路演幻灯片，在高级餐饮摄影与实时餐厅单位经济之间取得平衡。
- 语调：私密、诗意、商业锐利——World's 50 Best 专著遇上严谨的餐饮私募股权。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/439dd089-6a02-4ff4-b7cf-45502766339f/ 下载全部 4 张烹饪照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链接。
  - 在 src/index.css 中编写 @media print 规则，使用 @page { size: 16in 9in; margin: 0; }，每页精确打印一张干净的 16:9 幻灯片，并隐藏 UI 控件。
  - 将所有 12 张幻灯片、演讲者备注、菜单进程和交互式财务模型默认值集中到 src/content.ts 中。

## 变量
- [BRAND] — 餐厅概念名称（默认："Hearth & Marrow"）。虚构的时令精致餐饮概念名称
- [CITY_LOCATION] — 街区与城市（默认："Cobble Hill · Brooklyn"）。场地所在街区和城市
- [CHEF_NAME] — 主厨兼创始人姓名（默认："Soren Lindqvist"）。虚构的行政主厨姓名
- [SEAT_COUNT] — 吧台座位容量（默认："14"）。私密吧台座位数
- [CONTACT_EMAIL] — 投资者关系邮箱（默认："partners@hearthmarrow.example"）。虚构的餐饮业联系邮箱
- [CREDIT] — 在页脚保留一个小型"Template by VibeFather"链接，指向 https://vibefather.ai/t/fine-dining-culinary-concept-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/fine-dining-culinary-concept-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
