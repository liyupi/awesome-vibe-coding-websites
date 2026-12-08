> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工从豆到块的可可烘焙坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [CITY] 的 [BRAND]（'[CRAFT_NOTE]'、'[HARVEST_BADGE]'）打造一个真实照片呈现的单产地从豆到棒的可可烘焙工坊与手工巧克力展示页。将 4 张精美的真实影棚照片与一个可交互的 4-Origin Cacao Terroir Radar SVG、一个实时 Roast & Stone-Conching Percentage Lab，以及一个客户端 Custom 4-Bar Tasting Flight Builder 相结合。

- 受众：精致美食鉴赏家、精品咖啡与葡萄酒收藏者、奢华企业礼品买家，以及独立烹饪工坊。
- 目标：将单产地可可提升至顶级葡萄酒（grand-cru wine）般的感官地位——让访客探索微批次风土笔记、调节烘焙/精炼化学参数，并策划个性化的 4 条装品鉴礼盒。
- 基调：感官美食编辑风格——深色黑曜石光泽、温暖陶土可可壳般的触感、从容的植物学好奇心，以及透明的直接贸易采购。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/946dd550-2f07-459b-ad88-386c106dbbe8/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将用户的 Custom 4-Bar Tasting Flight Box 选择和品鉴笔记偏好干净地持久化到 localStorage，零后端请求。

## 变量
- [BRAND] — 从豆到棒巧克力工坊名称（默认："Solis & Cacao"）。虚构的单源巧克力制造商名称
- [BRAND_SLUG] — 小写域名标识（默认："solisandcacao"）。用于工坊联系邮箱
- [CITY] — 工坊所在城市（默认："Portland & Lisbon"）。手作工坊所在地
- [CRAFT_NOTE] — 核心原料与研磨证明（默认："Cacao & Unrefined Cane Only · 68h Granite Stone-Ground"）。主视觉工艺副标题
- [HARVEST_BADGE] — 当前微批次收获徽章（默认："Micro-Lot #14 · Small-Batch Direct Trade"）。稀缺发售徽章，不含年份
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/artisanal-bean-to-bar-cacao-roastery（默认：是；删除此行即可移除）

页面与区块下的文案均按默认值撰写。若你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisanal-bean-to-bar-cacao-roastery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
