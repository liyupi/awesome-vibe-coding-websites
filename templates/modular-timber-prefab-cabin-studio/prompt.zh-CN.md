> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 模块化木结构预制小屋工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个宁静的北欧建筑风格模块化炭化雪松预制小屋工作室，以四张建筑摄影作品为核心，配有可交互的 3-Model Cabin Footprint & SVG Architectural Floorplan Switcher、实时 Off-Grid Systems & Build Cost Configurator、材料榫卯专论，以及基于 localStorage 的 Production Slot Reservation 抽屉。

- 受众：土地所有者、精品生态度假村开发商、建筑师，以及委托建造低影响离网木结构住宅的设计前瞻型买家。
- 目标：将建筑工艺与离网工程转化为透明、可交互的决策过程，从而推动工厂生产档期预订。
- 语调：建筑感、沉静、透明且富有触感——以北欧式的精准，扎根于真实的木材规格、热工性能与场地守护理念。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [BRAND] — 预制小屋工作室名称（默认：“Skoghaus”）。虚构的北欧模块化木结构建筑工作室
- [REGION] — 制造与交付区域（默认：“Oslo & British Columbia”）。工厂与吊车交付覆盖范围
- [LEAD_ARCHITECT] — 创始建筑师（默认：“Astrid Holm, Founding Architect”）。虚构的首席建筑师姓名与头衔
- [ENTRY_PRICE] — Studio 24 m² 起售价（默认：“$118,000”）。最小模块化型号的基础交钥匙价格
- [FACTORY_LEAD_TIME] — 场外工厂建造周期（默认：“14 Weeks Factory Build”）。恒定的工厂制造交付周期
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/modular-timber-prefab-cabin-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/modular-timber-prefab-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
