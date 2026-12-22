> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华高山铁路探险提案演示

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
打造一套 10 页 16:9 交互式奢华全景高山铁路探险提案演示文稿，以四张电影级山地铁路摄影作品为视觉锚点，配备键盘/触控/网格总览导航、可折叠演讲者备注抽屉、交互式 SVG 高山海拔与停靠站路线探索页、实时套房等级与季节包厢计价器页，以及横向 PDF 打印导出功能。

- 目标受众：审阅多日全景高山铁路概念方案的酒店文旅投资人、私人旅行顾问、高端定制旅行社以及超高净值包列客户。
- 目标：交付一场令人难忘的电影级浏览器提案演示，融合极具触感的摄影画面、交互式路线遥测数据与清晰的商业单车经济模型。
- 语气与格调：隽永的欧洲百年待客之道——从容优雅、利落克制、氛围醇厚且具备扎实的财务逻辑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - npm install

## 变量
- [BRAND] — 铁路运营品牌名（默认：「瓦尔蒙特观光铁路」）。虚构的奢华高山客运铁路品牌
- [ROUTE_TITLE] — 标志性线路名称（默认：「苏黎世至科莫湖 · 高山冰川线」）。多日跨阿尔卑斯走廊线路
- [FOUNDER] — 董事总经理姓名与头衔（默认：「克莱尔·洛朗，董事总经理」）。虚构的高端文旅负责人姓名及头衔
- [BASE_FARE] — 起始旅程票价（默认：「$5,400」）。每位宾客四天三晚探险旅程票价
- [EDITION_LABEL] — 招股/提案书版本标识（默认：「第四版 · 投资人与合作伙伴提案」）。无具体年份的经典提案眉标（不出现公历年份）
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/luxury-alpine-rail-expedition-deck（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luxury-alpine-rail-expedition-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
