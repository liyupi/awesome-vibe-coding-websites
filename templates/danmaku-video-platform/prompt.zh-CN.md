> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹幕视频平台

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES] 中的变量值，其余部分保持不变。

## 简介
为 [AUDIENCE] 打造原创弹幕视频平台 [BRAND]，内容聚焦于 [CONTENT_FOCUS]，编辑标语为 [TAGLINE]。产品包含可搜索的首页视频流，以及完整的播放页体验：基于代码绘制的 Canvas 动态短片、时间轴同步轨道弹幕、弹幕密度热力时间轴、弹幕筛选器、本地弹幕实时发送、创作者名片与相关短片推荐。默认精选短片为 [FEATURED_VIDEO]。

- 目标受众：默认受众为 [AUDIENCE]——喜爱精良视觉短片并希望在精准瞬间发出共鸣反应的观众；同时也面向需要真实可交互前端社交视频产品（而非静态图库模型）的创作者与开发者。
- 核心目标：让访客迅速发现短片、立即开始播放、一眼看清讨论高潮时段、按需筛选弹幕浮层、自由拖动时间轴，并能发送一条即时汇入弹幕轨道与密度热力图的本地评论；同时在浏览器本地完整实现收藏、关注、分享、搜索、排序与关联短片切换。
- 语气风格：温暖、敏锐、富有文化好奇心，而非喧闹低幼。采用凝练具体的编辑文案与真实可信的观众反馈。因流动的弹幕对话而充满生机，同时底层版式始终沉静清晰、易于阅读。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中设置 `base: './'` 与 `build.sourcemap: false`。使用 React 状态与 `window.location.hash` 实现 `#/` 与 `#/watch` 两个视图的哈希路由，不引入服务端或第三方路由库。
  - 将所有变量值、短片记录、分类、时间戳弹幕、创作者资料与界面文案集中存放在 `src/content.ts`。当变量值变化时同步改写相关默认文案，基于 [BRAND] 派生频道账号名与内部标识符，并保持六张图片主题与改写后标题高度契合。
  - 仅从对应 Fontsource 包引入所列的 Space Grotesk、Inter 与 JetBrains Mono 字重，确保全部字体文件随构建本地打包。
  - 采用支持 `devicePixelRatio`（上限 2x）的 Canvas 2D 渲染器，借助 `requestAnimationFrame` 驱动播放，弹幕仅使用 `transform` 位移，并在切换路由或短片时彻底清理所有定时器与事件监听器。
  - 控件与导航统一使用 Lucide 图标。为纯图标按钮提供无障碍名称、清晰的键盘焦点样式以及移动端不小于 44px 的触控热区。
  - 将已收藏短片 ID、已关注频道 ID、本地发送的弹幕及弹幕偏好设置持久化至 localStorage。播放进度仅保存在内存中，并在存储或剪贴板不可用时提供安全兜底。

## 变量
- [BRAND] — 平台品牌名（默认：「溪映」）。虚构且不含吉祥物的视频社区名称。
- [TAGLINE] — 编辑标语（默认：「一起看，把想法说出来。」）。用于精选区与页脚的简短口号。
- [CONTENT_FOCUS] — 内容聚焦方向（默认：「视觉文化、设计与城市故事」）。用于改写短片简介与合集的编辑主题。
- [AUDIENCE] — 目标受众（默认：「充满好奇心的创作者与视觉学习者」）。目录页与页脚面向的人群表述。
- [FEATURED_VIDEO] — 精选短片标题（默认：「苏醒之前的城市」）。首部默认短片标题，需与破晓城市画面契合。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/danmaku-video-platform 的小号「Template by VibeFather」链接（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签与图片说明。布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/danmaku-video-platform?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
