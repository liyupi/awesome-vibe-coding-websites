> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 自主仓储机器人演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的交互式 B 轮投资者路演演示文稿，面向 [BRAND]——一家工业自主移动机器人（AMR）车队公司，正在交付 [BOT_MODEL]。将清晰的遥测视觉层级与三张真正可交互的幻灯片（实时仓库路径规划模拟器、可点击传感器安全栈、实时 RaaS 回本计算器）相结合，并具备完整的键盘操作、演讲者备注、概览网格、全屏以及打印为 PDF 的演示人体工学。

- 受众：深科技风险投资合伙人、工业成长型股权投资者，以及正在评估机器人单位经济性与车队安全的全球供应链企业高管。
- 目标：呈现一个高确信度的投资叙事，让合伙人在路演过程中即可立即压力测试车队路由密度、检查硬件安全冗余，并实时建模仓库回本月数。
- 基调：精密工业工程——严谨、数据密集而不杂乱、权威且令人过目难忘。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600），不使用任何外部字体链接
  - 将所有幻灯片文案、遥测数据集、RaaS 公式默认值和演讲者备注集中到 src/content.ts 中，以 [BRAND]、[BRAND_SLUG]、[BOT_MODEL]、[ROUND_LABEL] 和 [HERO_METRIC] 为键
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏所有交互式界面元素（顶部栏、底部栏、模态框、备注抽屉），并以精确的 16:9 横向页面尺寸按顺序渲染每张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 机器人公司名称（默认："VektorLift"）。虚构的自主机器人品牌名
- [BRAND_SLUG] — 用于 CLI/域名的全小写 slug（默认："vektorlift"）。用于电子邮件/域名的全小写标识
- [BOT_MODEL] — 旗舰机器人底盘名称（默认："VL-900 Omni-Drive AMR"）。演示文稿中展示的主要硬件单元
- [ROUND_LABEL] — 融资阶段眉标（默认："Series B · Autonomous Fulfillment"）。机密演示文稿徽章
- [HERO_METRIC] — 头条性能声明（默认："3.8x Pick Velocity per Bay"）。封面幻灯片上的核心论据点
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/autonomous-warehouse-robotics-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/autonomous-warehouse-robotics-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
