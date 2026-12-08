> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制机械钢笔工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个具有触感、博物馆级别的定制漆艺（Urushi）与实心黄铜钢笔工坊网站，以四张工作室照片为锚点，包含一个交互式 HTML5 Canvas 笔尖研磨与线宽模拟器、一个定制的笔杆与笔尖委托配置器、一个档案级墨水画廊，以及一个持久化于 localStorage 的委托购物袋。

- 受众：收藏家、建筑师、书法家，以及委托制作一支根据其手部姿势调校的手工车削书写工具的奢华文具爱好者。
- 目标：将定制文具工艺提升为一个令人无法抗拒的交互式店面，在客户预订编号生产名额之前就证明其触感精度。
- 基调：安静、执着、精密工程化，且极具触感——如同一部档案级制表与笔尖研磨师的技术专著。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 工坊名称（默认：“Kuroda & Brass”）。虚构的定制钢笔铸造工坊名称
- [CITY] — 工坊所在城市（默认：“Kanazawa & Kyoto”）。工坊工艺城市或双地点
- [NIBMEISTER] — 首席笔尖大师（默认：“Takashi Kuroda, Master Nibmeister”）。虚构的首席工匠姓名与头衔
- [FLAGSHIP_MODEL] — 旗舰笔款（默认：“Model IV Urushi & Satin Brass”）。主推定制书写工具名称
- [BASE_COMMISSION_PRICE] — 基础定制价格（默认：“$580”）。定制手工车削钢笔的起售价
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-mechanical-fountain-pen-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-mechanical-fountain-pen-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
