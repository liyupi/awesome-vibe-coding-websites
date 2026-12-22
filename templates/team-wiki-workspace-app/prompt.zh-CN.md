> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 团队 Wiki 工作区应用

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
构建一款名为 [BRAND] 的块级团队 Wiki 与轻量数据库工作区应用，预置由 [LEAD_NAME] 领衔的 [STUDIO_NAME] 运营手册与 [CYCLE_NAME]。支持可拖拽排序的嵌套侧边栏页面树、收藏夹、回收站、页面模板、支持拖拽与键盘重排的 `/` 斜杠命令块编辑器、Markdown 快捷输入、划词格式化与批注、内置筛选与排序的表格/看板/日历多视图数据库、面包屑导航、双向反向链接、Cmd+K 全局搜索、导出 Markdown，以及支持撤销/重做的完整 localStorage 持久化。

- 目标受众：需要搭建内部 Wiki 或项目手册的小型产品团队、设计工作室、研发负责人与创业者。
- 核心目标：打开即呈现出内容丰满、真实可用的工作区，直接落位至完整的路线图文档——配有定制几何封面横幅、可交互待办清单、提示块、反向链接与实时多视图数据库。
- 视觉与语气：温润、井然有序、极具工作室匠心的清晰质感——聚焦具体交付物、负责人与迭代里程碑，零空洞企业黑话。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/plus-jakarta-sans (600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/data/wikiSeed.ts 中保存预置的嵌套 Wiki 页面、块结构、页面模板与数据库记录，并由 [BRAND]、[STUDIO_NAME]、[LEAD_NAME] 与 [CYCLE_NAME] 驱动键入。
  - 在 src/data/wikiStore.ts 中统一管理工作区状态、撤销/重做历史栈（最多 30 步快照）与 localStorage 持久化。

## 变量
- [BRAND] — 工作区应用名称（默认：「金盏书桌」）。虚构团队 Wiki 应用名称
- [STUDIO_NAME] — 预置团队名称（默认：「赤杨织造工作室」）。虚构设计工作室工作区
- [LEAD_NAME] — 工作区负责人（默认：「林知遥」）。虚构工作室总监或负责人
- [CYCLE_NAME] — 主路线图标题（默认：「秋季产品路线图」）。加载后默认展示的首页文档
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/team-wiki-workspace-app（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/team-wiki-workspace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
