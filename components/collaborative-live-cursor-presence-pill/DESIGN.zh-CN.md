---
name: "多人协作实时光标在线胶囊"
name_en: "Collaborative Live Cursor Presence Pill"
rounded: "full"
colors:
  warm_porcelain: "#F7F6F2"
  pure_paper: "#FFFFFF"
  linen_stone: "#ECEAE4"
  charcoal_ink: "#1C1B18"
  warm_slate: "#6B675E"
  coral_cursor: "#F43F5E"
  cobalt_focus: "#2563EB"
  emerald_live: "#10B981"
  amber_spark: "#D97706"
typography:
  document_header_spotlight_banner_and_block_titles: { family: "DM Sans", weights: [500, 600, 700] }
  cursor_tags_typing_bubbles_and_hover_cards: { family: "Inter", weights: [400, 500, 600] }
  live_coordinate_badge_ping_counter_and_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "居中纯色舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）；聚合组件栈限宽 max-w-[640px] w-full，上方悬浮在线灵动岛与下方迷你画布间保持 16px 垂直间距。"
radius: "悬浮在线灵动岛胶囊 9999px，协作者头像 9999px，迷你画布卡片 22px，内部示意工作区模块 14px，光标姓名牌与打字气泡 10px。"
---

# 多人协作实时光标在线胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖瓷画布** `#F7F6F2` — 铺满视口的平整统一静谧浅色纯色舞台背景
- **纯白纸面** `#FFFFFF` — 悬浮在线灵动岛胶囊与紧凑迷你画布卡片表面
- **亚麻石纹** `#ECEAE4` — 锐利 1px 结构描边、迷你画布内部点阵底纹与轻柔分隔线
- **炭黑墨色** `#1C1B18` — 主标题、队友姓名与激活态胶囊文字色
- **暖灰石板** `#6B675E` — 次级角色副标、状态说明与坐标读数
- **珊瑚光标** `#F43F5E` — 协作者 1 的光标、头像外环与实时打字气泡强调色
- **钴蓝聚焦** `#2563EB` — 协作者 2 的光标、聚焦跟随激活徽章与选中描边色
- **翡翠在线** `#10B981` — 协作者 3 的光标与实时在线状态呼吸点
- **琥珀灵感** `#D97706` — 协作者 4 的光标与交互式反应涟漪高亮色

## 字体排版
- **文档头栏、聚焦状态条与模块标题** — DM Sans（OFL），字重 500/600/700。请自托管字体文件。
- **光标姓名牌、打字气泡与悬停卡片** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时坐标徽章、互动计数与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：居中纯色舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）；聚合组件栈限宽 max-w-[640px] w-full，上方悬浮在线灵动岛与下方迷你画布间保持 16px 垂直间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码矢量工艺：原创几何 SVG 队友徽章头像配清透底色（无远程照片）、原创雕塑感 SVG 指针光标、仅铺设于迷你画布内部的细腻点阵，以及 Lucide 图标（Crosshair、MessageSquare、Sparkles、Radio、Users、Play、Pause、Volume2、VolumeX、Code2、X）。

## 形状与圆角
- 圆角规范：悬浮在线灵动岛胶囊 9999px，协作者头像 9999px，迷你画布卡片 22px，内部示意工作区模块 14px，光标姓名牌与打字气泡 10px。（规范档位：`full`）

## 动效语言
- 持续 60fps requestAnimationFrame 阻尼弹簧插值，驱动三枚实时协作者光标沿自然有机路径循环滑过迷你画布。
- 主协作者光标旁附带实时动态打字气泡，在三点输入节奏与简洁评语间流畅循环。
- 头像簇悬停散开动效（220ms cubic-bezier(0.22, 1, 0.36, 1)），将悬停头像抬升 3px 并浮现角色与动态提示。
- 聚焦跟随（Spotlight Follow）相机环锁定，在被跟随队友的活跃目标块周围呈现同色柔和光环与微聚焦效果。
- 点击迷你画布时绽放径向涟漪与浮动反应气泡，在 prefers-reduced-motion 下优雅降级为静态光标标记。

## 品牌语气
静谧编辑工作台美学：暖瓷留白、利落轻盈阴影、明快多色光标点缀与清晰可读性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/collaborative-live-cursor-presence-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
