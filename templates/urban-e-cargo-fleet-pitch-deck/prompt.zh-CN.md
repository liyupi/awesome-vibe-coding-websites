> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 城市电动货运车队路演幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的瑞士工业移动性城市电动货运车队路演幻灯片，面向 [BRAND]（'[FLEET_SPEC]'、'[RAISE_BADGE]'、'[UNIT_EDGE]'）。包含一个交互式柴油厢式货车 vs 电动货运停靠密度 SVG 对比器、一个滚装模块化货运舱蓝图，以及一个实时每包裹城市车队单位经济模型器。

- 受众：城市移动性风投、欧洲城市物流运营商、电商履约总监，以及绿色市政车队规划者。
- 目标：证明为何带天气防护的四轮电动货运自行车搭配 45 秒换电站，在速度、降低成本和零排放城市通行权上胜过柴油厢式货车。
- 基调：瑞士工业实用主义的精准——洁净的雪花石膏般清透、锋利如刃的黑曜石底盘示意图、充满活力的 Signal Volt Lime 高亮，以及透明的每包裹算式。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定为严格零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。

## 变量
- [BRAND] — 城市电动货运车队品牌（默认：“KargoQuad”）。虚构的零排放城市物流公司
- [BRAND_SLUG] — 小写域名标识（默认：“kargoquad”）。用于车队合作伙伴联系邮箱
- [FLEET_SPEC] — 核心车辆与换电遥测信息（默认：“280 kg Euro-Pod · 45s Battery Swap · Bike-Lane Legal”）。涵盖硬件遥测信息
- [RAISE_BADGE] — 融资页眉徽章（默认：“Series A Urban Fleet Brief · €16M”）。不含年份的页眉胶囊标签
- [UNIT_EDGE] — 核心包裹成本优势（默认：“€1.38 / Drop vs €2.74 Diesel Van · 24 Stops/Hr”）。关键经济性标题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/urban-e-cargo-fleet-pitch-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/urban-e-cargo-fleet-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
