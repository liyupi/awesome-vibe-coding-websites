> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 视觉发现社区移动应用

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
一款真正具备三断点响应式的视觉发现社区 PWA，面向 [BRAND]——一个汇聚 [MEMBER_COUNT]、分享来自 [CITY] 及世界各地 [COMMUNITY_TOPIC] 的灵感社区。完全摒弃虚假手机边框：移动端（`< 768px`）采用双列瀑布流与固定底部标签栏（发现、关注、发布、收藏），而桌面端（`>= 1024px`）自然展开为左侧导航轨与 4 列瀑布流网格。内置主题标签筛选、实时搜索、风格统一的编辑级摄影内容、带多图轮播与楼中楼评论的交互式笔记详情页、自定义收藏灵感板，以及可实时写入 `localStorage` 的发布笔记编辑器。

- 目标受众：在手机与桌面端浏览、收藏并分享视觉生活方式灵感的设计爱好者、家居陈列师、独立手作人与创作者。
- 核心目标：提供流畅、富于触感的视觉浏览、收藏与发帖社区体验，在手机上媲美原生应用，在桌面大屏上舒展开阔。
- 语调风格：温暖、杂志感、策展气质、触感细腻且社区氛围浓厚。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（600、700、800）与 `@fontsource/inter`（400、500、600）。
  - 将全部 6 张生成的编辑级 WebP 摄影图下载至 `public/images/`，并使用相对路径（`'./images/...'`）引用，确保静态托管稳定无误。
  - 在 `src/content.ts` 中集中维护所有预置笔记（至少 10 条丰富视觉笔记，通过不同构图与多图轮播复用这 6 张统一影调的照片）、创作者资料、主题标签、默认评论与收藏灵感板；并将点赞、收藏、关注、评论、自定义灵感板与新发布笔记持久化至 `localStorage`。
  - 为移动端底部设置安全内边距（`pb-24`），确保固定底部标签栏永远不会遮挡最后一行瀑布流卡片。

## 变量
- [BRAND] — 社区应用名称（默认：「织光集」）。简短虚构的视觉灵感社区品牌名
- [COMMUNITY_TOPIC] — 社区主题（默认：「家居空间、手工陶瓷、桌面布置与日常器物」）。成员拍摄与分享的内容主题
- [CITY] — 精选城市（默认：「杭州与哥本哈根」）。虚构的编辑感社区灵感枢纽城市
- [MEMBER_COUNT] — 社区规模（默认：「82,400 位生活策展人」）。简短成员数量标签
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/visual-discovery-community-mobile-app（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/visual-discovery-community-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
