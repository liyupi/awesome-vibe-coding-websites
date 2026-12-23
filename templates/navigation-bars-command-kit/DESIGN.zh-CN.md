---
name: "导航栏与命令面板 UI 套件"
name_en: "Navigation Bars & Command Kit"
rounded: "lg"
colors:
  canvas_light: "#F8FAFC"
  obsidian_shell: "#0A0E17"
  ink_primary: "#0F172A"
  indigo_focus: "#4F46E5"
  emerald_live: "#10B981"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "预览舞台间距 24px，浏览器壳层框架内边距 20px。"
radius: "16px 浏览器舞台卡片圆角，10px 胶囊按钮与下拉菜单圆角。"
---

# 导航栏与命令面板 UI 套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清透浅布** `#F8FAFC` — 浅色预览舞台背景
- **曜石壳黑** `#0A0E17` — 深色预览舞台背景
- **主墨深灰** `#0F172A` — 主导航文字与激活状态色
- **焦点靛蓝** `#4F46E5` — 激活聚焦环、徽章与命令高亮强调色
- **在线翠绿** `#10B981` — 状态指示点与确认高亮色

## 字体排版
- **展示标题** — Inter（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：预览舞台间距 24px，浏览器壳层框架内边距 20px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯锐利 SVG 图标、简洁单色浏览器外壳框架与细腻按键帽指示标识。

## 形状与圆角
- 圆角规范：16px 浏览器舞台卡片圆角，10px 胶囊按钮与下拉菜单圆角。（规范档位：`lg`）

## 动效语言
- 磁吸弹簧滑块胶囊实时追踪鼠标悬停与当前激活标签
- 超级菜单与 ⌘K 对话框采用平滑 200ms 淡入缩放显隐动效

## 品牌语气
外科手术级开发者工具质感：利落 1px 边框、行云流水的键盘导航、细腻克制的弹簧几何动效。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/navigation-bars-command-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
