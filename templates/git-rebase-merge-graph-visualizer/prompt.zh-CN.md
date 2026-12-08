> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Git Rebase 合并图可视化工具

完全按照下面描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个日光瑞士风格的交互式 Git 提交 DAG 与 rebase/merge 可视化工具（[BRAND]，仓库 '[DEFAULT_REPO]'，活动分支 '[DEFAULT_BRANCH]'）。运行一个真实的不可变提交图引擎，支持 commit、branch、merge、rebase（带 rebase 前提交的虚影显示和新 SHA）、cherry-pick、squash、reset，以及一键 Reflog 恢复。

- 受众：软件工程师、团队负责人、计算机科学教育者，以及正在掌握 rebase、cherry-pick 和 reflog 恢复的开发者。
- 目标：让不可见的 Git 指针重接——尤其是 rebase 如何创建全新的提交 SHA、同时让原始提交在 reflog 中可恢复——在 10 秒内被清晰无误地理解。
- 基调：日光瑞士开发者工作台——温暖的纸石画布、清晰的 1px 边框、按颜色编码的分支轨道（`cobalt main`、`amber feature`、`emerald hotfix`），以及等宽 SHA 徽章。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个真正的确定性内存 Git DAG 引擎（`src/lib/gitDagEngine.ts`），跟踪提交（`id`、`parents[]`、`message`、`branchOrigin`、`rebasedFrom?`、`orphaned?`）、分支引用、`HEAD`（附着或分离）以及完整的 `reflog[]` 快照，支持一键 Reflog Restore，以及触觉操作按钮和真正的迷你 CLI 解析器（`git commit -m`、`git checkout -b`、`git merge`、`git rebase`、`git cherry-pick`、`git reset --hard`）。
  - 在清晰响应式的水平/垂直 SVG 图上渲染提交 DAG，带有弯曲的 Bezier 分支轨道、用于 rebase 前/孤立提交的虚线半透明幽灵节点（可切换 `Show Orphaned`）、动画 `HEAD -> branch` 胶囊标签，以及可点击的提交检查。

## 变量
- [BRAND] — Git 图谱可视化工具名称（默认：“GraphGit”）。虚构的开发者教育工作台
- [DEFAULT_REPO] — 默认示例仓库名称（默认：“edge-router-core”）。显示在顶部控制台标题栏
- [DEFAULT_BRANCH] — 默认功能分支标签（默认：“feat/auth-tokens”）。预置的分叉分支，可直接用于 rebase 或 merge
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/git-rebase-merge-graph-visualizer（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/git-rebase-merge-graph-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
