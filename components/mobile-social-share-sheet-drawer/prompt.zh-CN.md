> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端磨砂玻璃社交分享抽屉组件

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端磨砂玻璃社交分享抽屉」UI 组件，居中呈现于明亮的磨砂日光展台（#F5F7FA）之上，用于分享「[ITEM_TITLE]」（「[ITEM_SUBTITLE]」，自定义链接「[SHARE_URL]」）。组件配备带原创几何封面插画与一键复制链接胶囊的半透明玻璃预览卡、带定制插画矢量肖像与弹簧勾选动效的横向快捷联系人头像条、五枚零商用平台商标的通用渠道操作磁贴（复制链接、保存海报——支持真实离线 Canvas PNG 导出、二维码——平滑切换内嵌可扫描风格程序化 SVG 二维码视图、邮件、隔空快传）以及悬浮「[COPIED_LABEL]」微提示条；右下角 fixed bottom-4 right-4 仅保留单一紧凑的 Controls 与 Code 浮动胶囊。

- 目标受众：移动端 UI 工程师、设计系统设计师，以及在 React 与 TypeScript 中打造磨砂玻璃分享面板与触感链接分享流程的独立开发者。
- 核心目标：交付一款博物馆级、零外框干扰的磨砂移动端分享抽屉组件，兼具光学毛玻璃通透层次、多联系人弹簧勾选动效、实时「已复制」微提示编排、离线 Canvas 分享海报导出、确定性可扫描风格程序化二维码视图，以及可一键复制的自包含 TSX 源码。
- 语气与风格：通透明亮、光学磨砂玻璃质感、克制的建筑极简秩序与利落细腻的触感微反馈。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保静态资源路径在任意子路径正常解析且不生成 source map。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射为 sans 与 mono。
  - 将全部默认变量（[BRAND]、[ITEM_TITLE]、[ITEM_SUBTITLE]、[SHARE_URL]、[COPIED_LABEL]）、6 位虚构快捷联系人资料（林夏、欧文、普莉雅、健司、艾琳娜、萨米拉）及其独立矢量头像配色令牌，以及 5 枚通用渠道定义（复制链接、保存海报、二维码、邮件、隔空快传）统一集中在 src/content.ts。
  - 在 src/lib/qrMatrix.ts 中实现纯 TypeScript 确定性可扫描风格 SVG 二维码生成器（25x25 矩阵，包含规范 7x7 三角定位块、分隔带、时序条、校正块及基于当前分享链接哈希生成的确定性数据模块，修改链接即可实时刷新图案，零外部依赖与网络请求）。
  - 在 src/lib/posterExport.ts 中实现离线 HTML Canvas 分享海报导出器，使用本地打包字体与几何图形绘制 1200x630 磨砂日光分享海报并直接触发 PNG 下载，绝不出现跨域污染。
  - 在 src/lib/shareAudio.ts 中实现轻量 Web Audio API 音效合成器，仅在用户首次手势后惰性启用，支持显眼静音开关，并合成联系人勾选时的清脆玻璃气泡音、复制链接时的明亮双滴答声，以及发送或保存海报时的柔光和弦提示音。
  - 将全部弹簧徽章弹出、雷达波纹与微提示进出场关键帧严格置于 @media (prefers-reduced-motion: reduce) 保护之下。

## 变量
- [BRAND] — 虚构工作室或发布者名称（默认：「冬至设计工坊」）。展示在分享预览徽章与导出海报中的简短虚构创意工作室名。
- [ITEM_TITLE] — 分享资源卡片主标题（默认：「北欧声学空间研究」）。显示在顶部链接预览卡中的页面、演示文稿或项目名称。
- [ITEM_SUBTITLE] — 分享资源元信息副标题（默认：「交互设计套件 · 14 帧视图」）。简短中性的元数据行，严禁出现任何公历日期或年份。
- [SHARE_URL] — 自定义可分享链接地址（默认：「solstice.studio/s/nordic-study」）。点击复制并实时编码进程序化 SVG 二维码矩阵的虚构分享链接。
- [COPIED_LABEL] — 复制成功微提示文案（默认：「已复制链接！」）。展示在悬浮微提示胶囊中的简短正向反馈文案。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-social-share-sheet-drawer（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-social-share-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
