> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 城市微出行方案演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 的交互式市政与投资者提案演示文稿，面向 [BRAND]，提议在 [CITY_TARGET]（[HERO_METRIC]）部署 [BIKE_MODEL] 有桩微出行网络。采用斯堪的纳维亚公交导视式的清晰风格，包含三张真正可交互的幻灯片（城市区域再平衡模拟器、可点击硬件剖面图、实时 CO2 与交通经济模型），并具备完整的演示人体工学。

- 受众：城市交通专员、市政可持续发展总监，以及气候科技风险投资人。
- 目标：在一场交互式演示中，展示无杂乱的有桩街道整合、零赤字再平衡运营，以及可验证的市政碳减排。
- 基调：哥本哈根式的市政乐观主义——明亮、务实、基础设施级，且人人可读。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 将所有幻灯片叙述、8-hub district dock 遥测数据集、自行车剖面规格、CO2 公式参数和演讲者备注集中到 src/content.ts 中，以 [BRAND]、[BRAND_SLUG]、[CITY_TARGET]、[BIKE_MODEL] 和 [HERO_METRIC] 为键
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 UI 栏/模态框/备注，并以精确的 16:9 横向页面尺寸输出所有 10 张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 出行运营商名称（默认："VeloGrid"）。虚构的城市微出行品牌
- [BRAND_SLUG] — 小写域名标识（默认："velogrid"）。用于联系邮箱
- [CITY_TARGET] — 拟议部署区域（默认："Riverfront Metro Corridor"）。虚构的市政区域名称
- [BIKE_MODEL] — 旗舰电动自行车车队型号（默认："VG-4 Solar-Dock Commuter"）。演示文稿中展示的硬件单元
- [HERO_METRIC] — 核心市政影响证明（默认："38% Sub-5km Car Trip Replacement"）。头条证明点
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/urban-micro-mobility-proposal-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/urban-micro-mobility-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
