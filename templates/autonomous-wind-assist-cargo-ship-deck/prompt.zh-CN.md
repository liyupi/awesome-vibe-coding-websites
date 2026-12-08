> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 自主风力辅助货船甲板

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的海洋气候科技 B 轮投资者演示文稿，面向 [BRAND]（'[ROUND_BADGE]'、'[VESSEL_SPEC]'、'[HERO_METRIC]'）。将清晰的海军建筑水文图表与交互式跨洋风航线燃油模拟器及实时租船 EU ETS 项目 IRR 计算器相结合。

- 受众：海事基础设施基金、气候 B 轮风投、全球大宗商品租船方、绿色航运贷款方以及海军船队运营商。
- 目标：展示自主折叠复合材料翼帆与 AI 气象航线规划相结合，如何立即将远洋燃油消耗降低 40–55%——在日益收紧的 EU ETS 与 IMO 碳规则下，于 4 年内收回改装或新建 CapEx。
- 基调：航海水文专著——清晰的象牙色 Admiralty 海图质感、深海海军蓝的权威感、朱红色浮标式标注，以及可融资的航运租船经济学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将所有水文海洋走廊图表、三翼刚性翼帆货船正交船体剖面、气动极坐标图和 EU ETS 成本瀑布图构建为清晰、确定性的内联 SVG。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 打印全部 10 张幻灯片。

## 变量
- [BRAND] — 风力辅助航运公司名称（默认：“Borealis Sail”）。虚构的海事气候科技品牌
- [BRAND_SLUG] — 小写域名标识（默认：“borealissail”）。用于投资者联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series B · $72M Maritime Decarbonization”）。机密演示徽章
- [VESSEL_SPEC] — 主力船舶翼帆规格（默认：“3 × 40m Folding Rigid Wing-Sails · 45% Avg Fuel Cut”）。首屏工程副标题
- [HERO_METRIC] — 主力租船节省证明（默认：“$3.4M Annual Fuel & Carbon Savings / Hull”）。首屏商业指标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/autonomous-wind-assist-cargo-ship-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/autonomous-wind-assist-cargo-ship-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
