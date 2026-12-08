> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手作抹茶品鉴室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一间宁静的京都茶道抹茶品鉴室与单一品种茶罐精品店，以四张照片级写实茶摄影作品为核心，配有互动式品种感官探索器、实时薄茶/浓茶点茶计时器、localStorage 茶罐订阅袋，以及一个 8 座桧木吧台预约抽屉。

- 受众：专业茶爱好者、酒店业采购者、厨师，以及注重设计的访客，他们希望预约一场私密的茶道抹茶品鉴，或订阅新鲜石磨单一品种茶罐。
- 目标：通过平静的编辑式叙事、富有质感的摄影和真正实用的冲泡指导，推动品鉴吧台预约和 30g 茶道茶罐的直接购买。
- 语调：安静、从容、富有触感且学识深厚——写起来像一本京都建筑专著和茶磨笔记，而非健康养生式的夸张宣传。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 茶室名称（默认：“Soraen Tea House”）。虚构的日式风格仪式抹茶品鉴室
- [CITY] — 品鉴室所在城市（默认：“Kyoto & Portland”）。城市或双城工作室所在地
- [FOUNDER] — 首席茶师（默认：“Haruka Sato, Head Tea Miller”）。虚构的创始人和技艺头衔
- [SIGNATURE_CULTIVAR] — 旗舰品种（默认：“Samidori Shade-Grown 28 Days”）。主打的单一品种仪式抹茶
- [TASTING_FLIGHT_PRICE] — 品鉴套餐价格（默认：“$42”）。每位客人三道式吧台品鉴套餐的价格
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/artisanal-matcha-tea-tasting-room（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisanal-matcha-tea-tasting-room?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
