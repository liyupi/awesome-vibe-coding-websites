---
name: "Git Rebase 合并图可视化工具"
name_en: "Git Rebase Merge Graph Visualizer"
colors:
  swiss_paper_stone: "#F6F5F1"
  graph_sheet_white: "#FFFFFF"
  graphite_ink: "#12151A"
  main_branch_cobalt: "#1D4ED8"
  feature_branch_amber: "#C96A1B"
  hotfix_head_emerald: "#0F766E"
typography:
  console_title_scenario_tabs_inspector_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  operation_explanations_challenge_goals_helper_copy: { family: "Inter", weights: [400, 500, 600] }
  short_sha_1_hashes_a4f8c2_branch_refs_git_rebase_main_cli_reflog_entries: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 栏瑞士风工作台（顶部场景栏 + 8 栏实时 SVG 提交 DAG 画布 + 4 栏命令面板与 Reflog 抽屉 + 底部 CLI 栏），在 1440x900 桌面端工整呈现；在 390x844 移动端转为整洁的纵向堆叠。"
radius: "建筑感 4px–6px 面板圆角、圆形 SVG 提交节点与利落的胶囊形引用标签。"
---

# Git Rebase 合并图可视化工具 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士暖石纸** `#F6F5F1` — 清爽的日光开发者工作台背景
- **图纸纯白** `#FFFFFF` — 提交 DAG 舞台、CLI 栏与 Reflog/检查器面板
- **石墨墨黑** `#12151A` — 标题、提交说明与利落的瑞士风分割线
- **主分支钴蓝** `#1D4ED8` — `main` 主轨道、提交节点与主要操作按钮
- **特性分支琥珀** `#C96A1B` — 特性分支轨道、变基节点高亮与压缩提交标签
- **热修复 / HEAD 翡翠绿** `#0F766E` — 激活态 `HEAD` 徽章、cherry-pick 摘取提交与 Reflog 恢复按钮

## 字体排版
- **控制台标题、场景选项卡与检查器标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **操作原理解释、演练目标与辅助文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **短 SHA-1 哈希（`a4f8c2`）、分支引用、`git rebase main` 命令与 reflog 条目** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 栏瑞士风工作台（顶部场景栏 + 8 栏实时 SVG 提交 DAG 画布 + 4 栏命令面板与 Reflog 抽屉 + 底部 CLI 栏），在 1440x900 桌面端工整呈现；在 390x844 移动端转为整洁的纵向堆叠。
- 圆角：建筑感 4px–6px 面板圆角、圆形 SVG 提交节点与利落的胶囊形引用标签。

## 动效语言
- 每当 `rebase` 将特性提交重放到新基点时，呈现流畅的 SVG 提交节点入场与虚线幽灵连线追踪效果
- 执行 checkout、merge 或 reflog 撤销时，`HEAD` 指针在分支间瞬时平滑滑动

## 视觉与图像风格
100% 确定性 SVG 提交 DAG 图、贝塞尔分支轨道与等宽终端栏（零外部图片）。

## 品牌语气
日光瑞士风开发者工作台——暖纸石色画布、利落的 1px 边框、分色编码的分支轨道（`钴蓝 main`、`琥珀 feature`、`翡翠 hotfix`）以及等宽 SHA 徽章。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/git-rebase-merge-graph-visualizer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
