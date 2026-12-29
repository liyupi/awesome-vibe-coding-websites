> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年烫金壁纸与格言海报工坊

请严格按照以下规范完整构建该网站。仅将所有 [VARIABLES] 替换为你自己的内容，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND]（[EDITION_BADGE]）打造的暖金新年手机/桌面壁纸与年度格言海报工坊。整体仿佛搬入浏览器的典藏活字烫金印坊，内置 12 套博物馆级字体排印与几何烫金预设（香槟曜石、朱砂漆韵、象牙金箔、瑞士编辑网格、星图墨蓝、翡翠真丝、骨瓷朱印、深焙黄铜、紫檀香槟、岩灰建筑网格、暖砂旭日、午夜金箔），支持实时编辑年度关键词、年度格言、署名落款、雕花边框样式、排版对齐与程序化金属颗粒质感；支持在 9:19.5 手机锁屏、16:9 桌面宽屏壁纸与 3:4 社交封面海报三种画幅间精准实时预览切换，并基于自托管字体通过本地 HTML Canvas 一键离线导出清晰无水印 2x PNG 大图。全部预设、精选词库、格言库、样张组合与界面文案集中收纳于单一文件 src/content.ts。

- 目标受众：希望亲自创作质感新年手机锁屏、桌面壁纸与可打印年度格言海报的设计师、创始人、作者与创作者。
- 核心目标：提供即开即用的高审美创作工坊，让任何人在浏览器离线环境中数秒内排版并下载无水印、博物馆级的 2x PNG 手机/桌面壁纸与印刷海报。
- 语气风格：富有纸墨触感、典藏印坊质感、温润耀目且沉着克制——令人联想到热压金箔版画、全棉艺术纸与精装文具，绝无浮夸营销陈词或硬编码公历年份日期。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/newsreader (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保静态工坊可在任意子路径运行且不输出 source map。
  - 在 src/main.tsx 中自托管引入 Fontsource 字体：Cormorant Garamond（400、500、600、700、400-italic、600-italic）、Newsreader（400、500、600、400-italic）、DM Sans（400、500、600）与 JetBrains Mono（400、500），并在首次 Canvas 绘制及 PNG 导出前等待 document.fonts.ready。
  - 在 src/lib/posterCanvas.ts 中实现统一的确定性 Canvas 渲染引擎，同时驱动实时预览画布与全分辨率 2x 导出画布（9:19.5 为 1170x2532，16:9 为 2560x1440，3:4 为 1800x2400）；全部采用本地字体、程序化离屏纸纹金箔噪点瓦片与矢量路径绘制，确保 canvas.toBlob('image/png') 永不跨域污染且 100% 离线可用。
  - 将全部 12 套精选预设、8 个精选年度词、6 条常青格言、3 组精选画廊样张及工坊界面文案统一保存在单一强类型模块 src/content.ts 中。
  - 使用 localStorage 持久化当前创作状态与工作台浅色/暗房模式，并提供清爽的 @media print 样式表，隐藏工坊控件直接打印当前海报。

## 变量
- [BRAND] — 印坊工坊名称（默认值：「鎏金印坊」）。展示于顶栏与版权页的虚构精装壁纸与海报工坊名。
- [EDITION_BADGE] — 常青版本印记（默认值：「新年特辑 · 第壹辑」）。印于工坊顶栏与海报可选版记上的常青标识，严禁硬编码公历年份。
- [DEFAULT_WORD] — 初始海报年度关键词（默认值：「澄明」）。首屏画布默认呈现的凝练大号展示词。
- [DEFAULT_QUOTE] — 初始年度格言（默认值：「轻声启程，细心耕耘，让沉静的自律胜过喧嚣。」）。首屏画布年度词下方默认排印的常青格言。
- [DEFAULT_ATTRIBUTION] — 初始海报落款或辑次行（默认值：「新章伊始 · 案头手记」）。呈现于海报底部的等宽小号落款或章节行。
- [CREDIT] — 在页脚保留一行克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-wallpapers-quote-poster-studio（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。当你替换变量值时，请同步改写每一处标题、段落、标签与配图说明——保持同等篇幅、语气与结构；布局、配色、字体与动效严格按规范保留。
所有文案、图片路径与链接均集中存放于单一内容文件（例如 `src/content.ts`），按区块键值组织，便于日后不改组件即可换稿。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-wallpapers-quote-poster-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
