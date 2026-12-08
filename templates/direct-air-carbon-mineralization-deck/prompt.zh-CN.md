> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 直接空气碳矿化演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 气候深科技 B 轮融资演示文稿，面向 [BRAND]（'[ROUND_BADGE]'、'[CDR_THESIS]'、'[HERO_METRIC]'）。将清晰的地质碳矿化示意图与交互式 $/tCO2 规模成本曲线探索器 SVG 以及实时企业 CDR 承购与 45Q IRR 财务模拟器配对呈现。

- 受众：气候基础设施基金、企业净零 CDR 买家、主权转型贷款机构，以及深科技 B 轮投资者。
- 目标：展示可验证的 10,000 年地质永久性，并具备可融资的 FOAK 到 NOAK 的 $/吨成本压缩，以及多年期企业碳移除承购。
- 基调：地质工程专著——清晰的方解石雪花石膏质感、深火山玄武岩的沉稳、铜热窑炉点缀，以及可融资的项目融资严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将所有玄武岩地下注入示意图、直接空气接触器气流回路、FOAK-to-NOAK $/tCO2 成本下降曲线和 CDR IRR 瀑布图构建为清晰、确定性的内联 SVG。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 打印全部 10 张幻灯片。

## 变量
- [BRAND] — 碳矿化公司名称（默认：“LithoLock Carbon”）。虚构的永久性 CDR 公司名称
- [BRAND_SLUG] — 小写域名标识（默认：“litholock”）。用于投资者联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series B · $74M Commercial Module”）。机密演示文稿徽标
- [CDR_THESIS] — 核心捕集与封存化学（默认：“Electric Sorbent Capture + Deep Basalt Mineralization”）。首屏技术副标题
- [HERO_METRIC] — 主要 NOAK 成本与预售吨数（默认：“$138/t Target NOAK · 140 kt Signed CDR Offtakes”）。首屏商业证明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/direct-air-carbon-mineralization-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/direct-air-carbon-mineralization-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
