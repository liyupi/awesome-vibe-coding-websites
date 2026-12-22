---
name: "浏览器 AI 代码 IDE 工作室"
name_en: "Browser AI Code IDE Studio"
colors:
  obsidian_chrome: "#0D1017"
  editor_slate: "#111621"
  hairline_steel: "#232A3A"
  code_chalk: "#E6EDF7"
  diff_emerald: "#38D39F"
  syntax_sky: "#64B5FF"
typography:
  ide_chrome_explorer_tree_agent_chat_command_palette: { family: "Inter", weights: [400, 500, 600, 700] }
  syntax_highlighted_code_editor_inline_diffs_terminal_status_bar: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "精密 1440x900 桌面端 IDE 布局：38px 标题栏、44px 活动栏、200px 文件资源管理器、中央分屏（约 42% 语法高亮编辑器 + 内联 Diff 与小地图 + 紧凑 145px 底部终端，约 28% 发光实时预览 iframe）以及约 24% 右侧 AI 智能体面板；底部 24px 状态栏。在 390x844 移动端整洁折叠为底部切换的「代码 / 预览 / 智能体 / 文件」标签页。"
radius: "锋利精密的工程几何：弹窗与命令面板 8px、差异操作胶囊与智能体卡片 6px、外层工作台窗格 0px。"
---

# 浏览器 AI 代码 IDE 工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石外框** `#0D1017` — 活动栏、侧边栏、标题栏与终端外壳
- **编辑器板岩** `#111621` — 主代码编辑器与智能体编排画布
- **细线精钢** `#232A3A` — 锐利 1px 窗格分割线与输入框边框
- **代码粉笔白** `#E6EDF7` — 高对比度代码与主要界面文字
- **差异翡翠绿** `#38D39F` — 新增 Diff 区块、实时预览徽章与构建通过状态
- **语法天蓝** `#64B5FF` — 关键字、当前标签指示条与智能体操作按钮

## 字体排版
- **IDE 外壳界面、文件树、智能体对话与命令面板** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **语法高亮代码编辑器、内联差异对比、终端与状态栏** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：精密 1440x900 桌面端 IDE 布局：38px 标题栏、44px 活动栏、200px 文件资源管理器、中央分屏（约 42% 语法高亮编辑器 + 内联 Diff 与小地图 + 紧凑 145px 底部终端，约 28% 发光实时预览 iframe）以及约 24% 右侧 AI 智能体面板；底部 24px 状态栏。在 390x844 移动端整洁折叠为底部切换的「代码 / 预览 / 智能体 / 文件」标签页。
- 圆角：锋利精密的工程几何：弹窗与命令面板 8px、差异操作胶囊与智能体卡片 6px、外层工作台窗格 0px。

## 动效语言
- AI 智能体推理步骤流式输出，并在编辑器内平滑展开实时区块 Diff。
- 每次编辑代码或点击「接受变更」后，60fps 粒子星云实时预览即刻同步刷新。
- 干脆利落的 Cmd+K 命令面板淡入、平滑窗格折叠与清晰终端日志流。

## 视觉与图像风格
100% 实时语法高亮代码编辑器、发光 Canvas2D 实时预览应用、真实内联 Diff 视图与 2x 展示图 PNG 导出。

## 品牌语气
锋利精密的开发者工艺：零冗余信息、利落的 JetBrains Mono 等宽排印、地道键盘优先快捷键与丝滑 60fps 响应。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-ai-code-ide-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
