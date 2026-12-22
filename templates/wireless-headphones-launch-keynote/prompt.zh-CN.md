> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 无线耳机发布主题演讲

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一套 12 页 16:9 交互式旗舰发布会主题演讲演示稿，正式揭晓诞生于 [HQ_CITY]、定价 [PRICE_USD] 的发烧级无线监听头戴耳机 [MODEL_NAME]。整体视觉宛如一座阳极氧化曜石黑硬件发布舞台，辅以声学信号朱红与暖琥珀轮廓光；演示稿内置基于 Three.js 实时旋转的精密机加工耳机与声波波前首屏、0–100% 可交互五层驱动单元爆炸拆解视图、实时主动降噪与频响曲线实验室、实时零售/毛利单品经济模型计算器、可手动开启的轻量 Web Audio 舞台机械声效，支持键盘、滑动、G 键总览网格、N 键演讲备注与计时器、F 键全屏控制，以及干净利落的单页一屏横向 PDF 打印输出。

- 目标受众：消费科技创始人、硬件产品设计师、媒体发布会嘉宾、零售买手，以及种子轮/A 轮硬件投资人。
- 目标：呈献一场令人难忘、具电影节奏感的浏览器端发布会演示，以交互方式实证声学工艺，同时可一键打印为精致的 PDF 会后留存资料。
- 语气风格：精密工程感、建筑秩序感、克制、笃定且富有触感——零空洞营销辞藻，每一项宣称皆锚定真实声学测量指标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保所有资源在任意子目录部署时均可干净解析。
  - 在 `src/main.tsx` 中直接导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）——严禁加载远程 Google Fonts 或 CDN 脚本。
  - 将全部 12 页幻灯片的标题、声学遥测数据、驱动单元层级详情、ANC 模式参数、单品经济模型默认值、演讲者备注以及变量值集中维护在单一模块 `src/content.ts` 中。
  - 在 `src/audio.ts` 中纯以 Web Audio API 合成细腻、可选开启的翻页机械咔哒声与档位棘轮声（严格在首次用户交互手势后初始化，并由右上角醒目的声音开关控制静音/开启）。
  - 编写专用的 `@media print` 打印样式表，配置 `@page { size: 16in 9in landscape; margin: 0; }` 与 `print-color-adjust: exact`，隐藏交互控件与演讲备注，将全部 12 页幻灯片精准输出为每页一屏的 16:9 清晰横向页面。
  - 为 Three.js WebGL 首屏画布做好防错保护：优雅处理窗口缩放、组件卸载时彻底释放资源、支持指针视差微倾，并在 WebGL 初始化失败时无缝降级为高精度 Canvas2D/SVG 声学雕塑，保证零控制台报错。

## 变量
- [BRAND] — 声学品牌名（默认：「索利斯声学」）。虚构的消费硬件品牌名称
- [MODEL_NAME] — 旗舰耳机型号（默认：「基准一号 Reference One」）。核心产品型号标题
- [TAGLINE] — 发布会主题口号（默认：「以微米之功，雕琢静谧。」）。简短的舞台揭幕宣言
- [PRICE_USD] — 首发零售价（默认：「$549」）。在定价页与收官页展示的首发建议零售价
- [HQ_CITY] — 设计与工程研发城市（默认：「哥本哈根」）。封面页与终章页标注的声学实验室所在地
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/wireless-headphones-launch-keynote（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相近的篇幅、语气与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中保存在一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/wireless-headphones-launch-keynote?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
