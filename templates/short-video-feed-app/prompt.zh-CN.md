> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 短视频流应用

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
打造 [BRAND]，一款面向 [AUDIENCE]、围绕编辑主题「[FEED_THEME]」策展的原创短片动态故事 Web 应用。六幅竖版摄影作品借助缓慢推拉平移、定时字幕与可选生成式环境音化作影像般的场景。包含吸附式信息流、本地社交互动、评论抽屉、关注视图，以及带作品网格的创作者主页；不使用真实视频文件，也不包含任何后端。

- 受众：[AUDIENCE]。整体体验应让普通移动端观众上手即用，同时具备足以供设计师评估交互产品概念的精致度。
- 目标：让访客通过触控、滚轮或键盘每次精准沉浸于一则视觉故事，并能点赞、评论、收藏、分享、关注与回看故事，所有状态均持久化于浏览器本地。页面上每个可见控件都必须具备真实的本地交互行为。
- 语气：温暖、细腻、富有电影感且带有一丝克制的趣味。采用凝练的编辑式语言，摒弃社交媒体套话、增长噱头或夸张的紧迫感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：motion (MIT), lucide-react (ISC), @fontsource-variable/manrope (OFL-1.1), @fontsource/instrument-serif (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 将 Vite 的 base 设为 './'，build.sourcemap 设为 false；仅向 dist/ 输出静态文件，以 index.html 作为唯一 HTML 入口。
  - 通过 @tailwindcss/vite 配置 Tailwind CSS 4；在 src/index.css 中定义色彩 token、字体家族、信息流关键帧与复用工具类。
  - 从上述 Fontsource 包引入 Manrope 与 Instrument Serif，使全部字体文件随项目本地打包。
  - 创建 src/content.ts 作为变量、导航、六则故事、预置评论、创作者主页、图片路径与所有界面标签的单一数据源；通过将 BRAND 转为小写并移除空格与标点来派生个人主页 handle。
  - 用轻量哈希路由器实现 #/、#/following 与 #/profile；同时支持 ./index.html?story=<story-id> 并直接打开对应故事，当参数缺失或无效时默认回退至第一则故事。
  - 使用 React hooks 管理当前激活故事、导航、抽屉、轻提示、关注与标签页状态；将点赞、收藏、关注与新增评论统一持久化到 localStorage 中基于 BRAND 派生的单个带版本号键名下，并做好安全 JSON 解析与优雅降级。
  - 仅用 Motion 处理界面过渡，仅用 CSS 关键帧处理场景平移与唱片旋转；保持当前故事与动画状态同步。
  - 仅在用户明确点击声音按钮后，使用 Web Audio API 合成轻柔环境音，每则故事使用不同的双音振荡器组合；关闭声音或页面隐藏时挂起 AudioContext。
  - 通过 navigator.clipboard 搭配 textarea 回退方案实现分享复制，随后显示本地确认提示；绝不向服务器发送任何内容。

## 变量
- [BRAND] — 虚构刊物或应用品牌（默认值：「炉火线」）。用于字标、主页名称、页面标题及派生 handle。
- [FEED_THEME] — 故事合集的编辑主题（默认值：「温柔凝视微小日常仪式」）。按该主题改写字幕、简介与空状态文案，保持相近字数与结构。
- [AUDIENCE] — 核心受众（默认值：「热爱收集手作、美食与慢旅行故事的好奇者」）。保持贴合该人群的叙事口吻，不添加营销宣传语。
- [ACCENT] — 界面主强调色十六进制值（默认值：「#E9B44C」）。应用于激活状态、进度条、聚焦控件与关注按钮，并保持无障碍对比度。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/short-video-feed-app 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、排版与动效均保持所述不变。
将全部文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/short-video-feed-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
