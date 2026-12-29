---
name: "包管理器 CLI 安装标签栏"
name_en: "Package Manager CLI Install Tabs"
rounded: "full"
colors:
  gallery_studio_canvas: "#FAFAFA"
  pure_architectural_card: "#FFFFFF"
  obsidian_grid_ink: "#09090B"
  architectural_rule: "#D4D4D8"
  electric_cobalt_token: "#1D4ED8"
  emerald_signal_flag: "#059669"
  warm_amber_scope: "#B45309"
  steel_muted_label: "#52525B"
typography:
  card_header_active_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  flag_chips_controls: { family: "Inter", weights: [400, 500, 600] }
  cli_command_line_tsx_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "居中影棚舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）。独立组件宽度限定为 max-w-[600px] w-full，区块间以利落的 1px 横向结构线分隔，左右内边距均衡保持 16px–20px。"
radius: "外层卡片采用克制的 14px 建筑圆角，搭配 1px 结构边框（#18181B/15）与细腻 4px 偏移结构阴影；激活滑动标签胶囊与复制按钮圆角 8px；参数芯片圆角 6px；右下角控制胶囊采用 9999px 全圆角。"
---

# 包管理器 CLI 安装标签栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊纯白画布** `#FAFAFA` — 居中锐利格栅组件背后的全视口纯色统一影棚背景
- **建筑纯白卡片** `#FFFFFF` — 组件主外壳与未选中参数芯片表面
- **黑曜石网格主墨** `#09090B` — 主边框、激活滑动胶囊底色与高对比度命令文字
- **精密结构分割线** `#D4D4D8` — 分隔顶栏标签轨、命令区与参数条的 1px 利落线条
- **电光钴蓝命令色** `#1D4ED8` — 包管理器主命令二进制语法色与激活态参数描边
- **信号翠绿参数色** `#059669` — CLI 参数（--save-dev、--yes）语法色、已复制对勾与激活状态点
- **暖琥珀作用域色** `#B45309` — 作用域包名（@kestrel-kit/core）与 curl 脚本路径语法色
- **精钢次级标签** `#52525B` — 未选中标签文字、命令行提示符与工具栏辅助文案（满足 WCAG AA 对比度）

## 字体排版
- **卡片顶栏与激活态标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **参数芯片与交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **CLI 命令行与 TSX 代码抽屉** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中影棚舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）。独立组件宽度限定为 max-w-[600px] w-full，区块间以利落的 1px 横向结构线分隔，左右内边距均衡保持 16px–20px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 几何排版、极简内联 SVG 对勾/终端符号与 Lucide 图标，零位图与零第三方包管理器商标 Logo。

## 形状与圆角
- 圆角规范：外层卡片采用克制的 14px 建筑圆角，搭配 1px 结构边框（#18181B/15）与细腻 4px 偏移结构阴影；激活滑动标签胶囊与复制按钮圆角 8px；参数芯片圆角 6px；右下角控制胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 激活标签指示胶囊在 pnpm、npm、yarn、bun 与 curl 之间平滑进行水平位移与宽度形变（280ms cubic-bezier(0.22, 1.18, 0.36, 1)）
- 切换标签或开关参数时，命令 Token 以细腻的方向性淡入滑动（160ms ease-out）完成更新
- 复制按钮按下具备 scale(0.96) 触感微压，剪贴板图标形变为带描边动画的 SVG 对勾（240ms stroke-dashoffset 绘出），并保持 1.8s 翠绿已复制反馈
- 通过右下角悬浮控制胶囊一键切换表面极性（浅色锐利格栅 ↔ 黑曜石暗色格栅）
- 完整响应 prefers-reduced-motion，将弹簧滑行与图标形变降级为利落即时的状态切换

## 品牌语气
瑞士网格技术精度、利落克制、零赘饰、实体微动开关般干脆的触感反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/package-manager-cli-install-tabs · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
