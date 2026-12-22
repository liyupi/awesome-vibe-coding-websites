> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工古典吉他制琴师

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND]（[WORKSHOP_LOC]）的实拍级手工古典吉他制琴工坊官网，由制琴大师 [MASTER_LUTHIER] 亲手打造 [SIGNATURE_BUILD]（[QUEUE_WAIT]）。将 4 幅富有张力的制琴工坊实拍摄影作品，与交互式音木与扇形音梁配置器、可弹奏的 Web Audio 六弦尼龙泛音合成器以及工位定制排期单融为一体。

- 受众：音乐会古典吉他演奏家、音乐学院演奏者、藏家及手工原声乐器鉴赏者。
- 目标：借助真实工坊摄影传达数百年古典制琴工艺的庄重敬畏，同时让乐手能够在浏览器中自由甄选音木、检视内部音梁几何结构并实时试听拨弦温润音色。
- 调性：传世西班牙制琴专著——温润虫胶漆光、精雕乌木克制感与亲密声学临场感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 将全部 4 幅托管实拍图版从 https://media.vibefather.ai/assets/55549e91-2cbf-4a91-963d-dd87b8fb4f2a/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 纯粹借助 Web Audio API 合成逼真温润的尼龙弦吉他拨弦音色（空弦 E2-A2-D3-G3-B3-E4 + 琶音试听按钮，采用滤波 Karplus-Strong 算法或多谐波阻尼包络），其滤波截止频率与延音衰减会随用户所选面板音木（云杉清亮通透 vs 红雪松温厚圆润）及音梁结构细腻变化。

## 变量
- [BRAND] — 制琴工坊名称（默认：“瓦伦手工琴坊”）。虚构的定制古典吉他工坊名称
- [WORKSHOP_LOC] — 工坊产地与年产量（默认：“独木手工琴台 · 年产 10 把”）。显示于顶部报头
- [MASTER_LUTHIER] — 制琴大师姓名（默认：“托马斯·瓦伦”）。虚构的制琴大师
- [SIGNATURE_BUILD] — 旗舰音木规格（默认：“手擦虫胶菲耶美云杉 · 七扇音梁”）。首屏工艺规格
- [QUEUE_WAIT] — 定制排期周期（默认：“18 个月琴台定制候补”）。显示于工位分配单
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/handcrafted-classical-guitar-luthier 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/handcrafted-classical-guitar-luthier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
