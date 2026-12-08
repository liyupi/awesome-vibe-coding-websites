> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑风格抹茶茶室演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 实景照片京都建筑抹茶茶屋品牌与扩张演示文稿，面向 [BRAND]（'[HARVEST_NOTE]'、'[ROUND_BADGE]'、'[HERO_METRIC]'）。将 4 张静谧实景照片与交互式日本栽培品种原产地地图 SVG 及实时旗舰店单店经济模拟器搭配呈现。

- 受众：消费酒店业风投、零售房地产合作伙伴、特色饮品投资者以及建筑设计负责人。
- 目标：在静谧极简的茶道建筑与稳健的单店 AUV、石磨零售茶罐毛利率以及快速 4-wall 回本测算之间取得平衡。
- 基调：京都建筑专著——静谧的木质感温暖、明亮的翡翠色克制、清晰的零售单店经济严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径 ./assets/... 的脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/0b98d6ca-751d-4e97-be1f-fb78b3143e76/ 下载全部 4 张托管的真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 打印全部 10 张幻灯片。

## 变量
- [BRAND] — 抹茶茶室品牌名称（默认：“SoraCha Atelier”）。虚构的建筑茶室品牌
- [BRAND_SLUG] — 小写域名标识（默认：“soracha”）。用于投资者联系邮箱
- [HARVEST_NOTE] — 采购与研磨副标题（默认：“21-Day Shaded First Flush · Granite Milled”）。主视觉工艺标语
- [ROUND_BADGE] — 投资备忘录眉标（默认：“Series A · $12M Architectural Hospitality”）。机密演示徽章
- [HERO_METRIC] — 主力零售 AUV 与 EBITDA 指标（默认：“$2.2M Flagship AUV · 13-Mo Store Payback”）。主视觉财务佐证
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/architectural-matcha-tea-house-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-matcha-tea-house-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
