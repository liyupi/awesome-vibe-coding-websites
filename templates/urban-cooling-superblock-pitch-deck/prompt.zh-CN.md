> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 城市降温超级街区（Urban Cooling Superblock）提案演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的日光斯堪的纳维亚建筑都市主义提案演示文稿，面向 [BRAND]（'[DISTRICT_SPEC]'、'[CLIMATE_GOAL]'、'[PLAN_EDITION]'）。包含一个实时交互式街道剖面树冠与热岛降温模拟器 SVG、一个 3x3 超级街区交通稳静化方案 SVG，以及一个交互式市政 CAPEX 与零售客流回本模型器。

- 受众：市长、城市设计委员会、绿色市政债券承销商、建筑工作室，以及混合用途市政开发商。
- 目标：以视觉方式证明，将内部车道改造为带遮荫的透水步行广场，可使城市街区降温 4–5°C，同时提升底层零售销售额并减少洪涝损失。
- 基调：阳光下的北欧建筑清晰感——石灰岩纸张的温暖、真实的森林松树树冠、温暖的陶土铺装，以及清晰的市政指标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定为严格零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），并在 390x844 移动端上呈现干净的垂直幻灯片堆叠。

## 变量
- [BRAND] — 城市建筑工作室名称（默认："NordPlan"）。虚构的斯堪的纳维亚城市主义实践
- [BRAND_SLUG] — 小写域名标识（默认："nordplan"）。用于市民咨询邮件
- [DISTRICT_SPEC] — 区域范围摘要（默认："3×3 Civic Superblock · 38 Hectares · 14,200 Residents"）。覆盖站点遥测
- [CLIMATE_GOAL] — 头条微气候降温目标（默认："-4.8°C Peak Street Heat · 82% Stormwater Capture"）。主视觉影响线
- [PLAN_EDITION] — 总体规划页眉标签（默认："Civic Cooling Masterplan · Edition II"）。不含日历年份的版本胶囊
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接至 https://vibefather.ai/t/urban-cooling-superblock-pitch-deck（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/urban-cooling-superblock-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
