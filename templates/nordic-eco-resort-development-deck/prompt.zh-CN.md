> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 北欧生态度假村开发演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 实景照片建筑酒店开发演示文稿，面向 [BRAND]，位于 [SITE_REGION]（[ROUND_LABEL]，'[HERO_METRIC]'）。将 4 张葱郁的建筑日光实景图与交互式 SVG 峡湾总体规划（Fjord Masterplan）、实时 ADR/Occupancy RevPAR 财务模拟器，以及完整的演示人体工学相结合。

- 受众：酒店业私募股权基金、建筑类房地产投资者和可持续旅游开发商。
- 目标：传达博物馆级建筑克制感，同时呈现稳健的 RevPAR、离网能源韧性和现金对现金的酒店收益率。
- 基调：北欧建筑专著（Nordic architectural monograph）——宁静、可触、扎根于真实摄影和表格化承销严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 从 https://media.vibefather.ai/assets/a01ac51e-d700-485a-bd27-611b068b41ac/ 下载全部 4 张托管真实摄影图版到 public/images/，并使用相对的 ./images/... 路径引用它们，使每张幻灯片都能渲染清晰的本地摄影图
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 UI 栏/模态框/注释，并以精确的 16:9 横向尺寸输出全部 10 张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 生态度假圣地名称（默认：“Skjold Fjord”）。虚构的北欧圣地名称
- [BRAND_SLUG] — 小写域名标识（默认：“skjoldfjord”）。用于投资者联系邮箱
- [SITE_REGION] — 海岸坐标与区域（默认：“Western Fjord Headland · 61.2N”）。虚构的北欧位置徽标
- [ROUND_LABEL] — 投资备忘录眉题（默认：“Project Equity · Sustainable Hospitality”）。机密演示文稿徽标
- [HERO_METRIC] — 核心回报指标（默认：“21.8% Target Levered IRR · Net-Zero”）。标题下的承销证明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/nordic-eco-resort-development-deck（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/nordic-eco-resort-development-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
