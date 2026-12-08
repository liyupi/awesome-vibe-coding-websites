> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 交互式字体铸造厂样本网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的收藏级独立瑞士字体铸造厂与交互式字体样张网站，[BRAND] 是一家虚构的精品字体工作室，位于 [FOUNDRY_CITY]，出版四款开放授权、自托管的字体家族（品牌名为 [FAMILY_ONE]、[FAMILY_TWO]、Syne Display 和 JetBrains Mono）。整体基调扎根于档案校样米白（#F5F3EE）、铸造厂墨黑（#111111）、校样标记朱红（#D9381E）、深色校样石板灰（#141517）以及清晰的 1px 网格线（#DCD9D0）。首屏在 1440x900 下立即展开为：(1) 粘性 60px 瑞士铸造厂页头（Swiss Foundry Header），带几何 'Aa' 网格标记 + [BRAND] 字标、清晰的区块锚点（#tester 字体测试器、#families 字体家族、#glyphs 字形解剖、#licensing 授权）、浅色/深色校样表切换、'Print Specimen' 触发按钮，以及持久化在 localStorage 中的授权袋抽屉计数；(2) 纪念碑式首屏实时交互字体测试器——在 4 款内置字体之间切换，点击或直接在通栏编辑画布中输入，实时拖动调节字号（24px–156px）、字重（400–700）、字距（-0.06em 至 +0.12em）、行高（0.88–1.60）、对齐、大小写，以及 OpenType 特性胶囊（表格数字 `tnum`、连字 `liga`、大写追踪），并配有即时预设短语（Editorial Headline、Financial Ledger、Brutalist Poster、Code Block）；(3) 四家族目录与编辑搭配展示，对比每款发布的视觉角色、字符集数量、字重阶梯，以及一键 'Load in Tester' + 'Add License'；(4) 交互式字形图与视觉解剖检查器——点击 A–Z / a–z / 0–9 / 标点网格中的任意字形，在 260px 下于实时 SVG 度量制图笼中查看，显示 Ascender、Cap-Height、X-Height、Baseline、Descender 以及合成的字干/比例测量值；(5) 商业铸造厂授权计算器与样张袋抽屉（选择 Usage：Desktop + Web + App，Company Tier：Indie 1–5 / Studio 6–25 / Enterprise 26–100，计算透明的一次性永久定价，并附 Add to Bag 与 Trial Download 摘要，持久化在 localStorage 中）+ 干净的 @media print A4 字体样张海报布局与极简铸造厂页脚（[FOUNDRY_EMAIL]，零日期/年份）。

- 受众：品牌设计师、独立字体铸造厂、编辑艺术总监、创意工作室和设计系统团队。
- 目标：打造一个令人瞠目结舌、零库存照片的字体排印展示，让字体排印本身成为主角，每个交互滑块都像一台瑞士印刷校样机。
- 语调：锋利、建筑感、对字体排印极度执着、收藏级——瑞士专著遇上交互式数字样张。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/syne（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/space-grotesk（400、500、600、700）、@fontsource/syne（500、600、700、800）和 @fontsource/jetbrains-mono（400、500、700）。
  - 将所有 4 个字体厂牌发布定义、样张短语、字形解剖度量和授权层级表集中到 src/content.ts 中；将 License Bag 持久化到 localStorage。
  - 包含一个简洁的 @media print 样张海报样式表，将当前激活的字体展示整洁地格式化到 A4 上。

## 变量
- [BRAND] — 字体铸造厂名称（默认："Kerne Foundry"）。虚构的独立欧洲字体铸造厂名称
- [FOUNDRY_CITY] — 铸造厂所在城市（默认："Basel · Antwerp"）。虚构的字体铸造厂所在地
- [FAMILY_ONE] — 旗舰衬线字体发布名称（默认："Alba Optical Serif"）。虚构的发布名称，底层使用自托管的 Fraunces
- [FAMILY_TWO] — 旗舰无衬线字体发布名称（默认："Satz Grotesk"）。虚构的发布名称，底层使用自托管的 Space Grotesk
- [FOUNDRY_EMAIL] — 授权咨询邮箱（默认："licensing@kernefoundry.example"）。虚构的铸造厂授权联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/interactive-type-foundry-specimen-site（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/interactive-type-foundry-specimen-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
