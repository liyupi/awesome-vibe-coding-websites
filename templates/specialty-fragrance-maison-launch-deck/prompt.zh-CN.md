> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 专业香水世家发布演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 实拍照片风格的高端香水发布与零售扩张演示文稿，面向 [BRAND]（[ORIGIN_CITY]，[ROUND_LABEL]，'[HERO_METRIC]'）。融合 4 张风格统一的杂志大片式香水摄影，搭配交互式嗅觉金字塔探索器（Olfactory Pyramid Explorer）、实时全渠道毛利率模拟器（Omnichannel Gross Margin Simulator），以及完整的键盘/PDF 人体工学适配。

- 受众：消费类奢侈品风投基金、百货公司香水采购方，以及零售地产合作方。
- 目标：确立无可置疑的世家声望（maison prestige），同时向采购方与投资者提供可交互的证据，证明植物配方工艺水准与 80%+ 的奢侈品单件经济模型。
- 基调：画廊式香水店（Gallery parfumerie）——触感石灰岩、发光的琥珀树脂、静默的权威感，零喧闹促销套路。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 从 https://media.vibefather.ai/assets/291b00e6-81d5-4950-beb5-a30ad99e5d8e/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过 ./images/... 相对路径引用它们
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 UI 栏/模态框/注释，并以精确的 16:9 横向尺寸输出全部 10 张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 香水品牌名称（默认：“Maison Solis”）。虚构的高端香水品牌
- [BRAND_SLUG] — 小写域名标识（默认：“maisonsolis”）。用于联系邮箱
- [ORIGIN_CITY] — 工坊起源信息（默认：“Grasse & Milan”）。工艺传承副标题
- [ROUND_LABEL] — 演示文稿阶段眉题（默认：“Series A · Botanical Haute Parfumerie”）。机密演示文稿徽章
- [HERO_METRIC] — 核心单位经济性证明（默认：“82% DTC Margin · 2.9x Repeat LTV”）。封面幻灯片上的锚点证明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/specialty-fragrance-maison-launch-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/specialty-fragrance-maison-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
