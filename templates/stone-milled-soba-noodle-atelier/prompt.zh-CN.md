> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 石磨荞麦面工坊

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为坐落于 [CITY] 的匠心日式手作石磨荞麦面工坊 [BRAND]（「[HARVEST_NOTE]」、「[SEATING_BADGE]」）打造一座宁静雅致的实拍摄影官网。将 4 幅纯正侘寂料理与石磨工艺摄影作品，与交互式荞麦粉配比与含水率工艺实验室、精选时令板前品鉴菜单以及基于 localStorage 的桧木板前订座抽屉自然融为一体。

- 目标受众：美食旅行者、探访星级料理的食客、日本手作工艺爱好者以及精品餐饮主理人。
- 核心目标：传递 18-RPM 花岗岩石磨低温慢碾与手切十割荞麦面的静谧精准之美，同时让食客亲手探索荞麦粉比例、高汤熟成工艺并预订 8 席桧木板前席位。
- 整体调性：京都手作克制美学——原色和纸温润底调、花岗岩石粉肌理触感与利落杂志级极简格调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，使 dist/index.html 始终以相对路径 ./assets/... 加载脚本与样式（切勿使用绝对路径 /assets/...）。
  - 将全部 4 张托管实拍摄影图板从 https://media.vibefather.ai/assets/786eec94-681b-4260-970b-96ae343dde64/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将每一项品鉴预选、忌口备注与板前订座记录稳定持久化至 localStorage，并提供即时交互反馈。

## 变量
- [BRAND] — 手作荞麦面工坊名称（默认：「雾与石」）。虚构石磨荞麦面手作吧台名
- [BRAND_SLUG] — 小写域名标识（默认：「kiriandishi」）。用于工坊联系邮箱地址
- [CITY] — 工坊所在城市与产区（默认：「长野 · 东京」）。石磨制粉与面屋所在地
- [HARVEST_NOTE] — 荞麦新收与石磨工艺说明（默认：「高原新荞 · 每日 16 RPM 低温石磨手碾」）。首屏工艺副标题
- [SEATING_BADGE] — 板前席位容量徽章（默认：「8 席桧木板前 · 每日限供 40 碗」）。无日历年份的稀缺席位徽标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/stone-milled-soba-noodle-atelier 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/stone-milled-soba-noodle-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
