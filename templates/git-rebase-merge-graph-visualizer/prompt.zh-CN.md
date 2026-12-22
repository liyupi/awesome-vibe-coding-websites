> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Git Rebase 合并图可视化工具

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款日光瑞士风的交互式 Git 提交有向无环图（DAG）与 rebase/merge 可视化实验台（[BRAND]，仓库「[DEFAULT_REPO]」，当前分支「[DEFAULT_BRANCH]」）。内置真实的不可变提交图引擎，支持 commit、branch、merge、rebase（以幽灵节点呈现变基前提交并生成全新 SHA）、cherry-pick、squash、reset 以及一键 Reflog 恢复。

- 目标受众：软件工程师、技术团队负责人、计算机科学教师，以及希望深入掌握 rebase、cherry-pick 与 reflog 救援的开发者。
- 核心目标：在 10 秒内让不可见的 Git 指针重连过程一目了然——尤其是 rebase 如何铸造全新提交 SHA，同时将原提交保留在 reflog 中随时可恢复。
- 视觉基调：日光瑞士风开发者工作台——暖纸石色画布、利落的 1px 边框、分色编码的分支轨道（`钴蓝 main`、`琥珀 feature`、`翡翠 hotfix`）以及等宽 SHA 徽章。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建真实的确定性内存 Git DAG 引擎（`src/lib/gitDagEngine.ts`），完整追踪提交记录（`id`、`parents[]`、`message`、`branchOrigin`、`rebasedFrom?`、`orphaned?`）、分支引用、`HEAD`（附着或分离状态）与完整 `reflog[]` 快照，支持一键 Reflog 恢复，并同时提供直观的实体操作按钮与真实的迷你 CLI 解析器（`git commit -m`、`git checkout -b`、`git merge`、`git rebase`、`git cherry-pick`、`git reset --hard`）。
  - 在清晰响应式的横向/纵向 SVG 图形中渲染提交 DAG，包含平滑的贝塞尔分支轨道、用于标识变基前/游离提交的虚线半透明幽灵节点（可切换「显示游离提交」）、带动画的 `HEAD -> branch` 胶囊标签以及可点击的提交详情检查。

## 变量
- [BRAND] — Git 图形可视化工具名称（默认：「枝图 Git」）。原创开发者教学工作台名称
- [DEFAULT_REPO] — 默认示例仓库名（默认：「edge-router-core」）。显示于顶部控制台标题栏
- [DEFAULT_BRANCH] — 默认特性分支标签（默认：「feat/auth-tokens」）。预置的分叉分支，开箱即可演练 rebase 或 merge
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/git-rebase-merge-graph-visualizer（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/git-rebase-merge-graph-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
