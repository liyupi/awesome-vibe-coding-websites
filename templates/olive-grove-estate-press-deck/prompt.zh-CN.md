> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Olive Grove Estate Press Deck

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 实景照片地中海建筑橄榄园与冷榨庄园投资演示文稿，面向 [BRAND]，位于 [ESTATE_REGION]（[ROUND_BADGE]，'[HERO_METRIC]'）。将 4 幅阳光充沛的建筑与烹饪摄影图版，与一个交互式 5-Parcel Terroir Map SVG 以及实时 Harvest Yield & Hospitality Simulator 配对呈现。

- 受众：酒店业与再生农田私募股权、特色烹饪投资者，以及奢华 agriturismo 开发商。
- 目标：传达阳光充沛的地中海建筑恒久感，同时体现严谨的农业产量、高多酚 DTC 定价权，以及酒店业现金流。
- 基调：阳光充沛的地中海专著——触感石灰华的克制、祖母绿的生机、机构级承销的清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径 ./assets/... 的脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/9d161473-51d9-4b2e-939a-d073425151fa/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用，以便每张幻灯片都显示清晰的本地摄影图。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/备注，并以精确的 16:9 横向宽高比和 break-after: page 输出全部 10 张幻灯片。

## 变量
- [BRAND] — 橄榄庄园品牌名称（默认："Tenuta Olea"）。虚构的地中海庄园名称
- [BRAND_SLUG] — 小写域名标识（默认："tenutaolea"）。用于投资者联系邮箱
- [ESTATE_REGION] — 山坡海拔与风土（默认："Coastal Limestone Hills · 380m"）。虚构的地中海位置徽标
- [ROUND_BADGE] — 投资备忘录眉题（默认："Estate Equity · Culinary & Hospitality"）。顶部甲板眉题
- [HERO_METRIC] — 核心品质与利润率指标（默认："710 mg/kg Polyphenols · 76% DTC Margin"）。主视觉证明指标
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/olive-grove-estate-press-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/olive-grove-estate-press-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
