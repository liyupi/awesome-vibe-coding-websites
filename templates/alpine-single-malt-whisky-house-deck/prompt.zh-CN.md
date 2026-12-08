> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Alpine 单一麦芽威士忌酒庄演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 实景照片风格的阿尔卑斯单一麦芽威士忌酒厂与酒桶投资演示文稿，面向 [BRAND]（'[ROUND_BADGE]'、'[TERROIR_NOTE]'、'[HERO_METRIC]'）。将 4 张铜与橡木氛围照片与一个交互式 4-Cask Spirit Flavor Radar SVG 以及实时 Angel's Share / Investor Cask Yield Simulator 相结合。

- 受众：奢侈烈酒投资者、私人酒桶辛迪加成员、家族办公室以及传承型酒店合作伙伴。
- 目标：将无可混淆的高海拔产地渊源与手工铜制蒸馏，同透明的酒桶库存增值、创始会员预售以及高利润游客中心经济模型结合起来。
- 基调：传承高地专著风格——温暖的手锤铜色、庄重的炭化橡木深度、静谧的亚麻留白，以及严谨的酒桶资产计算。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/7bd4b6af-5f75-4e36-babd-c649cc76b58e/ 下载全部 4 张托管的真实酿酒厂摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 打印全部 10 张幻灯片。

## 变量
- [BRAND] — 单一麦芽威士忌酒厂名称（默认：“Cairnvale Distillery”）。虚构的阿尔卑斯单一麦芽酒厂名称
- [BRAND_SLUG] — 小写域名标识（默认：“cairnvale”）。用于酒桶协会邮件联系方式
- [ROUND_BADGE] — 投资备忘录眉题（默认：“Cask & Stillhouse Round · $16M Equity”）。机密演示文稿徽标
- [TERROIR_NOTE] — 海拔与蒸馏证明（默认：“1,380m Snowmelt Water · Floor-Malted Heirloom Barley”）。主视觉工艺标语
- [HERO_METRIC] — 核心酒桶资产与利润率证明（默认：“2.9× 10-Yr Cask Value · 480 Founding Barrels”）。主视觉财务指标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/alpine-single-malt-whisky-house-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/alpine-single-malt-whisky-house-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
