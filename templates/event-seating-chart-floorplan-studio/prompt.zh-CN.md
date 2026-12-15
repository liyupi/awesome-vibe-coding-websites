> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 活动座位表平面图工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个平静、温暖编辑风格的酒店活动座位表与场地平面图工作室，为 [BRAND] 规划在 '[VENUE_NAME]'（'[CAPACITY_NOTE]'）举办的 '[EVENT_NAME]'。以亚麻奶油色、深植物橄榄绿、暖赤陶色、香槟金和炭墨色设计，打开时呈现一个精心布置的 96 位宾客宴会厅，每个编号座位显示颜色编码的宾客分组圆点、饮食指示和清晰的悬停提示。规划者可拖拽/旋转/添加场地元素（Round 8/10/12-seat tables、Long 12-seat Estate tables、Head Table、Stage、Dance Floor、Cocktail Bar、Buffet、Entrance），按 Seated/Unseated、Group 或 Dietary requirement 筛选 96 位宾客目录，拖拽或点击将任何宾客分配到任何空椅，让约束感知的 Smart Auto-Seat 引擎放置剩余宾客，同时遵守 'Seat Together' 并以赤陶色标记 'Keep Apart' 冲突，按桌查看实时 Kitchen Meal & Allergy Tally 明细，切换 3 个完整场地预设，撤销/重做编辑，并导出清晰的离线 Table Map SVG/PNG、CSV 名册，或格式整洁的 `@media print` Escort Cards & Table Kitchen Manifest PDF。

- 受众：活动策划师、婚礼协调员、会议组织者、精品酒店、宴会场地和酒店团队。
- 目标：将压力重重的基于电子表格的座位表转变为宁静、可触的视觉工作室，自动捕捉座位冲突和过敏计数。
- 语气：精品酒店优雅、清晰的建筑平面图清晰度、轻松的运营平静。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个干净的平面图 + 宾客约束求解引擎（src/engine/seating.ts），支持餐桌放置/旋转/容量编辑、宾客到座位的分配与交换、实时约束校验（检测同一餐桌上的“Avoid”配对或拆散的“Keep Together”情侣/VIP）、智能自动排座分组求解器，以及每桌的实时厨房餐食/过敏信息聚合。
  - 在 src/content.ts 中填充 3 个丰富的场地预设，包含 80–96 个逼真的虚构宾客姓名、RSVP 状态、5 个社交/组织分组、饮食偏好（Standard、Vegetarian、Vegan、Gluten-Free、Nut Allergy），以及 4–6 条预置的 Keep-Together / Keep-Apart 备注（任何地方严格零日历日期）：(1) Conservatory Gala（96 位宾客，82 位已排座 + 14 位待排座），(2) Executive Summit Dinner（80 位宾客），(3) Courtyard Reception（88 位宾客）。
  - 渲染可交互的缩放/平移 SVG 场地画布，带有细微的米制网格、可切换的餐桌周围 1.5m 通道净空环、清晰的编号座椅（带分组颜色填充 + 饮食指示点）、Color-By 模式切换器（'Guest Group' 与 'Dietary / Meal' 与 'RSVP Status'），以及直接点击/拖拽放置。
  - 包含真正的离线导出：(1) 高 DPI 场地座位图 `.svg` 和 `.png` 下载，(2) 宾客与餐桌 `.csv` 下载，以及 (3) 专用的 `@media print` 样式表，干净地打印场地地图 + 按字母排序的宾客引导名单 + 逐桌厨房饮食清单，并隐藏 UI 界面元素。
  - 遵循 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 座椅工作室品牌名称（默认：“TableCraft”）。虚构的酒店座椅平台名称
- [EVENT_NAME] — 默认活动名称（默认：“Botanical Conservatory Gala”）。初始激活的晚宴/招待会标题
- [VENUE_NAME] — 大厅或场地名称（默认：“Glasshouse Pavilion”）。平面图房间标签
- [CAPACITY_NOTE] — 摘要容量徽章（默认：“96 Guests · 10 Tables”）。非日期容量副标题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/event-seating-chart-floorplan-studio（默认：是；删除此行以移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
