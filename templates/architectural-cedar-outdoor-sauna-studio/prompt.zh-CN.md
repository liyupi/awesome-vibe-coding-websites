> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑雪松户外桑拿工作室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为位于 [CITY] 的定制户外雪松桑拿与冷水浸浴建筑工作室 [BRAND] 打造的实拍级官网（「[TIMBER_NOTE]」、「[QUEUE_BADGE]」）。网站将 4 幅静谧迷雾森林建筑摄影作品与互动式木屋平面尺度/加热炉配置器 SVG、基于 Web Audio 的冷热交替浴计时器，以及基于 localStorage 的木作排期预约抽屉融为一体。

- 目标受众：注重设计审美的住宅业主、景观建筑师、精品隐世度假村开发者，以及钟情北欧与日式温热疗愈的爱好者。
- 核心目标：唤起温润扁柏蒸汽与青苔冷水池交织的静谧氛围，同时为潜在买家提供直观轻松的建筑木屋配置器，清晰呈现预制尺寸、电路/柴火炉规格与含安装报价。
- 品牌基调：北欧与日式交融的建筑静气——暖调浅色雪松木、烧杉炭黑对比、精密的正交榫卯平面图，以及从容不迫的温热仪式感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 将全部 4 幅托管的真实建筑桑拿摄影图版从 https://media.vibefather.ai/assets/fd966017-b9af-4964-86dd-5c82e50a1988/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用 Web Audio API 原生合成宁静的铜颂钵泛音切换提示音，并将已保存的木屋配置干净持久化至 localStorage。

## 变量
- [BRAND] — 建筑雪松户外桑拿工作室名称（默认值：「云木桑拿馆」）。原创建筑户外桑拿品牌名
- [BRAND_SLUG] — 小写域名标识（默认值：「yunmusauna」）。用于工作室咨询邮箱
- [CITY] — 工坊所在地区（默认值：「温哥华 · 京都」）。木作工坊所在地
- [TIMBER_NOTE] — 核心木材与榫卯工艺说明（默认值：「无节日本扁柏与烧杉木 · 传统榫卯工艺」）。首屏建筑副标题
- [QUEUE_BADGE] — 当前木作生产排期（默认值：「木作席位 #042 · 8 周预制工期」）。不含公历年份的稀缺排期状态
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/architectural-cedar-outdoor-sauna-studio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-cedar-outdoor-sauna-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
