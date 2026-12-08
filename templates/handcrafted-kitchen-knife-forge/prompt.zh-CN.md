> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工厨刀锻造坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[FORGE_LOCATION]）打造一个充满戏剧张力与触感质感的暗黑锻造工坊风格网站，由锻造大师 [MASTER_SMITH] 主理，锻造 [SIGNATURE_STEEL] 料理刀（[LEAD_TIME]）。以 4 幅真实锻造摄影图版为核心，搭配交互式刀型轮廓与刀柄配置器、水石研磨指南，以及定制配额估算器。

- 受众：行政主厨、厨具收藏家，以及委托定制手工锻造传家厨刀的挑剔家庭烹饪爱好者。
- 目标：在首屏即传达博物馆级冶金造诣，同时让主厨们能够调整刀型轮廓、芯钢与刀柄木材，然后再申请锻造档期。
- 调性：静默的元素掌控感——炭黑烟灰、温暖发光的余烬、拉丝黄铜，零喧闹的电商炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 从 https://media.vibefather.ai/assets/509ef148-ffde-4f8b-85bd-2111047fb269/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对的 ./images/... 路径引用
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）
  - 在 src/content.ts 中存储 4 个刀身轮廓、3 种钢覆层、3 种刀柄木材、水石目数规格和锻造步骤，以 [BRAND]、[FORGE_LOCATION]、[MASTER_SMITH]、[SIGNATURE_STEEL] 和 [LEAD_TIME] 为键，并将已保存的自定义刀身构建持久化到 localStorage 中

## 变量
- [BRAND] — 铁匠锻造坊名称（默认：“Kurogane Forge”）。虚构的厨刀锻造品牌
- [FORGE_LOCATION] — 工坊产地行（默认：“Mountain Charcoal Forge · Hand-Hammered”）。显示在报头中
- [MASTER_SMITH] — 首席刀匠姓名（默认：“Haruto Sato”）。虚构的首席刀匠
- [SIGNATURE_STEEL] — 旗舰钢材规格（默认：“63 HRC Folded High-Carbon Core”）。主视觉工艺规格胶囊标签
- [LEAD_TIME] — 定制排队交付周期（默认：“12-Week Seasonal Allocation”）。显示在定制估价器上
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/handcrafted-kitchen-knife-forge（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/handcrafted-kitchen-knife-forge?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
