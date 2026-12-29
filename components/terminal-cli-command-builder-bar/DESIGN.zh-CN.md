---
name: "终端 CLI 命令构建器组件"
name_en: "Terminal CLI Command Builder Bar"
rounded: "full"
colors:
  deep_terminal_charcoal: "#080B11"
  console_surface_slate: "#0E131D"
  recessed_shell_well: "#090D14"
  technical_hairline_border: "#1E2738"
  terminal_frost_white: "#F8FAFC"
  shell_muted_slate: "#8B98AE"
  runner_sky_cyan: "#38BDF8"
  tailwind_teal_spark: "#2DD4BF"
  strict_iris_violet: "#A78BFA"
  copy_success_emerald: "#10B981"
typography:
  card_status_headers_dry_run_badge_controls_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  segmented_package_manager_tabs_copy_label_stage_chrome: { family: "Inter", weights: [400, 500, 600] }
  live_cli_command_line_flag_chips_dry_run_terminal_lines_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #080B11 上将单一利落的 CLI 命令构建卡片严格居中并保留充裕深邃终端留白。1440x900 桌面端卡片宽 max-w-[660px]，含 52px 包管理器顶栏、72px 命令行视口、54px 参数芯片栏与 ~122px Dry-Run 演练预览条（总高约 320px）。390x844 移动端适配于 calc(100vw - 24px)，命令行内部横向滚动，芯片自然换行，外层严格 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "CLI 构建主卡片 18px，凹陷命令视口与演练槽 12px，包管理器轨道与复制按钮 10px，参数芯片、状态点与舞台胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 终端 CLI 命令构建器组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃终端炭黑** `#080B11` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或网格纹样
- **控制台石板表层** `#0E131D` — 居中 CLI 命令构建器主卡片表层，配顶部细腻镜面内高光
- **凹陷命令行槽底** `#090D14` — 实时命令输入视口、分段切换轨道与 Dry-Run 演练输出槽底
- **工程细线边框** `#1E2738` — 1px 卡片外框、区块分隔线、未激活芯片边框与舞台胶囊边框
- **终端霜白高对比字** `#F8FAFC` — 包名标识词元、激活包管理器文字与复制按钮文本色
- **终端静默石板灰** `#8B98AE` — 未选中包管理器标签、提示符、辅助计数与次级演练文案
- **执行前缀天青蓝** `#38BDF8` — 包管理器前缀（pnpm dlx / npx / bunx / yarn dlx）、--ts 激活芯片与聚焦环
- **Tailwind 翠青微光** `#2DD4BF` — --tailwind 激活芯片高光与实时命令行切换流光
- **严格模式鸢尾紫** `#A78BFA` — --strict 激活芯片高光与演练类型检查标签色
- **复制成功翠绿** `#10B981` — 一键复制对勾火花爆发、--edge 激活芯片与演练就绪状态灯

## 字体排版
- **卡片状态标题、Dry Run 徽章与 Controls 浮层标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **分段包管理器切换标签、复制按钮与舞台控件文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时 CLI 命令行、参数芯片、Dry-Run 终端输出与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #080B11 上将单一利落的 CLI 命令构建卡片严格居中并保留充裕深邃终端留白。1440x900 桌面端卡片宽 max-w-[660px]，含 52px 包管理器顶栏、72px 命令行视口、54px 参数芯片栏与 ~122px Dry-Run 演练预览条（总高约 320px）。390x844 移动端适配于 calc(100vw - 24px)，命令行内部横向滚动，芯片自然换行，外层严格 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码精密渲染的暗色终端界面几何、自定义词元级命令语法高亮、动态内联 SVG 复制火花爆发与 Lucide 矢量图标（零照片、零第三方商标、零外部网络资源）。

## 形状与圆角
- 圆角规范：CLI 构建主卡片 18px，凹陷命令视口与演练槽 12px，包管理器轨道与复制按钮 10px，参数芯片、状态点与舞台胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 丝滑分段包管理器切换：点击 pnpm / npm / bun / yarn 时，激活底板 200ms cubic-bezier(0.22, 1, 0.36, 1) 平滑滑动并闪烁高亮执行前缀。
- 参数切换词元高亮脉冲：点选 --ts、--tailwind、--strict 或 --edge 时伴随 280ms 微亮底边扫光流畅增删词元。
- 一键复制对勾火花爆发：点击 Copy 变形为翠绿对勾并迸发 420ms 8 射线 SVG 微火花与 Copied 反馈。
- 交互式 Dry-Run 终端流式输出：点击 Dry Run 在 ~950ms 内按序展开 3 行脚手架演练日志并带翠绿脉冲指示灯。
- 手势门控 Web Audio 终端声效：切换管理器/参数触发清脆微动轻响，复制成功奏响双音清鸣，服从静音与 prefers-reduced-motion。

## 品牌语气
锋利克制的暗色终端工程美学——严谨等宽几何、高对比度语法词元、干脆触感回弹与零冗余杂音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/terminal-cli-command-builder-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
