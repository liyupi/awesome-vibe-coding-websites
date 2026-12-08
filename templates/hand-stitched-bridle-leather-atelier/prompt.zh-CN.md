> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工缝制马具皮革工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 在 [CITY]（'[BENCH_NOTE]'、'[QUEUE_BADGE]'）打造的一个定制实拍照片马具皮革与传家行李箱工坊展示页。将 4 幅博物馆级皮革工艺工作室图版与一个交互式包袋轮廓／皮革／实心黄铜五金配置器、一个实时皮革包浆老化模拟器，以及一个客户端字母组合定制委托构建器搭配呈现。

- 受众：眼光挑剔的旅行用品收藏家、男装／女装传家单品买家、定制礼品寻求者，以及独立皮革工艺工坊。
- 目标：让访客几乎能闻到橡树皮牛脂的气味、感受到手工上蜡亚麻马鞍缝线，同时让他们设计自己的定制单品、预览其 10 年蜜色包浆，并预订一个编号工位名额。
- 基调：静谧的传承马具工艺——不疾不徐的工艺权威感、温暖而有触感的皮革表面，以及诚实的材料规格。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/8977151d-e1cd-4c95-a6b7-8b52181091df/ 下载全部 4 张托管的真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将定制委托规格（轮廓、鞣制、线色、黄铜饰面、盲压 3 字母字母组合）干净地持久化到 localStorage，零后端调用。

## Variables
- [BRAND] — 定制皮革工坊名称（默认：“Alder & Bridle”）。虚构的传承皮革工艺品牌
- [BRAND_SLUG] — 小写域名标识（默认：“alderandbridle”）。用于工坊邮件联系方式
- [CITY] — 工坊起源城镇/地区（默认：“Walsall & Somerset”）。工艺传承地点
- [BENCH_NOTE] — 核心鞣制与缝线证明（默认：“12-Month Oak-Bark Pit Tanned · Dual-Needle Linen”）。主视觉工艺副标题
- [QUEUE_BADGE] — 当前工坊委托队列（默认：“Bench #094 · 10-Week Hand-Stitch Queue”）。稀缺工艺状态徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/hand-stitched-bridle-leather-atelier（默认：是；删除此行即可移除）

Pages & Sections 下的文案按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hand-stitched-bridle-leather-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
