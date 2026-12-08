> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 电动水翼通勤渡轮甲板

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的斯堪的纳维亚清洁出行 B 轮融资演示文稿，面向 [BRAND]（'[ROUND_BADGE]'、'[FOIL_SPEC]'、'[HERO_METRIC]'）。将清晰的水下主动水翼船舶工程示意图与交互式 3-Corridor Urban Waterway Route Explorer SVG 及 Municipal Fleet TCO Simulator 相结合。

- 受众：清洁出行风投、市政交通基础设施基金、港务局以及城市水上渡轮运营商。
- 目标：展示计算机稳定的水下碳纤维水翼如何将水动力阻力削减 80%——从而解锁静音、零尾浪、30 节的电池电动水上交通，运营成本仅为柴油通勤渡轮的一半。
- 基调：斯堪的纳维亚工业极简主义——明亮的北欧日光般澄澈、清晰的海洋蓝图式优雅，以及可向银行融资的市政交通测算。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将所有水翼船立面图、3 走廊沿海交通地图、浸没水翼阻力曲线和市政 TCO 条形图构建为清晰确定的 inline SVG。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 打印全部 10 张幻灯片。

## 变量
- [BRAND] — 电动水翼渡轮品牌名称（默认：“Skagerak Foil”）。虚构的北欧电动水上交通品牌
- [BRAND_SLUG] — 小写域名标识（默认：“skagerakfoil”）。用于市政交通邮件
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series B · $48M Clean Water Transit”）。机密演示文稿徽章
- [FOIL_SPEC] — 主力船舶载客量与巡航规格（默认：“30-Seat Active Carbon Hydrofoil · 28 kt · <5cm Wake”）。首屏技术副标题
- [HERO_METRIC] — 主力能源与通勤实证（默认：“80% Less Energy vs Diesel · 45% Lower OpEx”）。首屏商业实证
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/electric-hydrofoil-commuter-ferry-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/electric-hydrofoil-commuter-ferry-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
