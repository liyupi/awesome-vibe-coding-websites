---
name: "无限画布团队协作白板 SaaS"
name_en: "Infinite Canvas Team Whiteboard SaaS"
rounded: "full"
colors:
  warm_stone_paper: "#F7F7F5"
  pure_surface_white: "#FFFFFF"
  soft_fog_panel: "#EEEEEA"
  deep_slate_ink: "#161A20"
  granite_muted: "#535C68"
  architectural_rule: "#DCE0E5"
  workspace_cobalt: "#2563EB"
  collaboration_tangerine: "#E85D22"
  botanical_emerald: "#15803D"
typography:
  architectural_display_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  clean_workspace_ui_and_body: { family: "Inter", weights: [400, 500, 600] }
  zoom_readouts_coordinates_and_shortcuts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "最大容器宽度 1260px，移动端内边距 16px–20px，桌面端 32px；首屏导语紧凑控制在 48px 节奏内，随即衔接 540px 高的实时交互白板，确保 1440x900 首屏即完整呈现可操作画布；后续区块间距 88px。"
radius: "交互白板框架与能力卡片 16px，悬浮工具栏胶囊与便签卡片 12px，按钮与模板缩略图 8px，在线状态胶囊与协作者头像标签 9999px。"
---

# 无限画布团队协作白板 SaaS — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖石白纸** `#F7F7F5` — 主页面背景，营造沉静舒朗的工作室纸面氛围
- **纯白面板** `#FFFFFF` — 白板视口框架、悬浮工具栏、模板卡片与定价面板表面
- **柔和雾灰** `#EEEEEA` — 次级区块底板、快捷键键帽与分段控件底色
- **深岩板墨** `#161A20` — 主标题、便签节点文字与高对比度正文
- **花岗岩灰** `#535C68` — 辅助说明文案、元信息注脚与未激活工具图标
- **建筑细线** `#DCE0E5` — 1px 细线边框、点阵画布圆点与区块分割线
- **协作钴蓝** `#2563EB` — 首屏主强调色：选中外框、激活连接箭头、当前工具胶囊与主 CTA 按钮
- **协作暖橘** `#E85D22` — 首屏辅强调色：实时协作者光标、圆点投票徽章与焦点高亮
- **植物翠绿** `#15803D` — 第三位协作者在线标识、同步脉冲指示点与年付优惠标签

## 字体排版
- **建筑感展示标题** — Plus Jakarta Sans（OFL），字重 500/600/700/800。请自托管字体文件。
- **清爽工作台界面与正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **缩放比例、坐标与快捷键** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：最大容器宽度 1260px，移动端内边距 16px–20px，桌面端 32px；首屏导语紧凑控制在 48px 节奏内，随即衔接 540px 高的实时交互白板，确保 1440x900 首屏即完整呈现可操作画布；后续区块间距 88px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码 UI 与矢量工艺：点阵无限画布与四色柔和便签、带箭头的动态 SVG 贝塞尔连线、矢量多人光标，以及模板库中 6 张彼此迥异的微型 SVG 架构与流程缩略图，零外部图片 URL。

## 形状与圆角
- 圆角规范：交互白板框架与能力卡片 16px，悬浮工具栏胶囊与便签卡片 12px，按钮与模板缩略图 8px，在线状态胶囊与协作者头像标签 9999px。（规范档位：`full`）

## 动效语言
- 60fps 指针驱动的便签拖拽，拖拽时轻微浮起（translateY -2px 搭配利落钴蓝选中描边）并实时重算三次贝塞尔 SVG 连线。
- 模拟协作者光标沿平滑路径点曲线游走（基于 CSS/requestAnimationFrame 缓动，开启 prefers-reduced-motion 或手动关闭时自动停止）。
- 悬浮工具栏按钮、色板拾取器与投票计数器均配有 140ms 清脆弹性按压反馈。
- 全部内容默认立即可见，绝无滚动隐藏陷阱。

## 品牌语气
宁静、有序、留白舒展且富有触感的建筑模块化清晰感——克制聚焦、尊重团队心流。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/infinite-canvas-team-whiteboard-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
