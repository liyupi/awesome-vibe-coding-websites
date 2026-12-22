> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 代码托管平台应用

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一款原创、功能完整的开发者代码托管 Web 应用，以由 [MAINTAINER_NAME]（@[MAINTAINER_HANDLE]）维护的开源项目 [ORG_HANDLE]/[PRIMARY_REPO] 为核心入口。应用采用哈希路由贯通「仓库代码」、「议题（Issues）」、「合并请求（Pull Requests）」、「提交历史（Commits）」、「发布版本（Releases）」、「数据洞察（Insights）」与「个人主页（User Profile）」七大视图，内置全局 `/` 与 `Cmd+K` 命令搜索面板、明暗主题切换，并将全部 `localStorage` 持久化逻辑隔离于单一存储适配模块中。

- 目标受众：评估或演示自包含代码仓库协作工作区的软件工程师、开源项目维护者、开发者工具团队与技术创始人。
- 目标：在第一屏即交付真实可用、血肉丰满的代码托管界面——默认打开主仓库，呈现可交互文件树、分支切换器、语法高亮代码阅读器、Markdown README、实时代码差异对比与本地持久化的协作状态。
- 语气风格：干练、硬核、不杂乱，贴近真实系统工程团队的日常质感——具体扎实的提交信息、逼真的多语言源码文件，零空洞营销话术。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部初始仓库、源码文件、议题、合并请求、差异对比、提交记录、发布版本与个人统计数据存放在 `src/data/seedData.ts` 中，并根据 [BRAND]、[ORG_HANDLE]、[PRIMARY_REPO]、[MAINTAINER_NAME] 与 [MAINTAINER_HANDLE] 动态生成键名与内容。
  - 将所有浏览器本地持久化操作（星标、关注、派生、新建议题、评论、PR 行内评审、表态反馈与主题选择）封装在 `src/data/storageAdapter.ts` 中，日后对接真实 API 仅需替换这一个文件。
  - 在 `src/utils/syntaxHighlight.ts` 中实现轻量级、零依赖的语法词法高亮器，支持 Rust、TypeScript、Go、Python、SQL 与 Markdown，不依赖任何 CDN 脚本。

## 变量
- [BRAND] — 平台名称（默认：「隼铸代码」）。虚构的代码托管平台名称
- [ORG_HANDLE] — 组织标识（默认：「linden-sys」）。内置组织的小写 slug
- [PRIMARY_REPO] — 主仓库名（默认：「quiver-kv」）。首次载入默认打开的仓库
- [MAINTAINER_NAME] — 维护者全名（默认：「纳迪娅·奥卡福」）。展示在个人主页与提交记录中的虚构核心维护者
- [MAINTAINER_HANDLE] — 维护者用户名（默认：「nokafor」）。维护者主页的小写用户名
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/code-hosting-platform-app（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相近的篇幅、语气与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中保存在一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/code-hosting-platform-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
