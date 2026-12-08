> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 豪华阿尔卑斯铁路探险演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一个10页、16:9的交互式豪华全景阿尔卑斯铁路探险演示文稿，以四张影院级山地铁路照片为核心，支持键盘/触摸/网格导航、可折叠的演讲者备注、一个交互式SVG阿尔卑斯海拔与路线站点探索器幻灯片、一个实时套房等级与季节性包车计算器幻灯片，以及横向PDF打印导出。

- 受众：酒店业投资者、私人旅行顾问、豪华旅游运营商，以及正在评估多日全景阿尔卑斯铁路概念的UHNW包车客户。
- 目标：交付一场令人难忘的影院级浏览器演示，融合触感摄影、交互式路线遥测和商业单位经济清晰度。
- 基调：永恒欧洲传统酒店业——从容、利落、富有氛围感，并具备财务根基。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 铁路运营商品牌（默认：“The Valmont Line”）。虚构的豪华高山客运铁路品牌
- [ROUTE_TITLE] — 招牌路线（默认：“Zurich to Lake Como · High Glacier Route”）。多日跨阿尔卑斯走廊
- [FOUNDER] — 董事总经理（默认：“Claire Laurent, Managing Director”）。虚构的酒店业负责人姓名与头衔
- [BASE_FARE] — 起步旅程票价（默认：“$5,400”）。每位宾客 4 天 / 3 晚的探险票价
- [EDITION_LABEL] — 招股书版本（默认：“Edition IV · Investor & Partner Deck”）。永恒风格的招股书引题（不含日历年）
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/luxury-alpine-rail-expedition-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/luxury-alpine-rail-expedition-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
