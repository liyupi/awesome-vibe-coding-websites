> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 北欧木质搭接船厂甲板

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 10 页、16:9 实景照片风格的北欧木制搭接船船厂传承与委托定制演示文稿，面向 [BRAND]（'[FJORD_SITE]'、'[CRAFT_SPEC]'、'[BUILD_SLOT]'）。将 4 张氛围感峡湾木造船厂照片与全键盘幻灯片导航、一个交互式搭接船壳搭接式结构与水动力阻力 SVG 探索器，以及一个实时定制船体委托成本与木材干燥模型器搭配呈现。

- 受众：海事遗产赞助人、定制木制下水船买家、北欧酒店船队，以及工艺保护投资者。
- 目标：呈现一份永恒的海事编辑式提案演示文稿，将数百年历史的搭接橡木细木工艺与零排放电动峡湾推进系统连接起来。
- 基调：安静的北欧海事精准感——盐蚀落叶松、雾蒙蒙的峡湾亚麻、锤纹铜的温暖，以及海军建筑式的克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/cd6c4d67-a7a5-4dd1-9c6e-e5de45ae6599/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 1440x900 桌面端构建严格的 16:9 锁定演示舞台（Left/Right/Space/Home/End/G 概览/N 备注），并在 390x844 移动端构建清晰的垂直堆叠幻灯片。

## 变量
- [BRAND] — 北欧木船造船厂名称（默认："Skjold & Fjord"）。虚构的海事搭接船造船厂
- [BRAND_SLUG] — 小写域名标识（默认："skjoldfjord"）。用于造船厂联系邮箱
- [FJORD_SITE] — 船厂峡湾位置（默认："Sognefjord · Boathouse Slipway III"）。主视觉坐标标题
- [CRAFT_SPEC] — 核心木材与推进规格（默认："Steam-Bent Nordic Larch · Hand-Peened Copper Rivets"）。封面副标题
- [BUILD_SLOT] — 年度定制建造容量（默认："5 Commissions Per Season · 40-Year Hull Warranty"）。不含日历年份的稀缺性规格
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/nordic-wooden-clinker-boatyard-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/nordic-wooden-clinker-boatyard-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
