---
name: "动态排版标题动效套件"
name_en: "Kinetic Typography Titles Kit"
rounded: "lg"
colors:
  monitor_obsidian: "#080B11"
  rack_panel: "#111622"
  studio_chalk: "#F8FAFC"
  timecode_mint: "#34D399"
  signal_amber: "#F59E0B"
typography:
  display: { family: "Syne", weights: [700, 800] }
  body: { family: "Space Grotesk", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "紧凑三栏式非线性编辑（NLE）工作站：左侧 260px 预设栏、居中自适应舞台、右侧 300px 属性检查器。"
radius: "监视器画布圆角 14px，预设卡片与检查器输入框圆角 10px。"
---

# 动态排版标题动效套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **监视器曜黑** `#080B11` — 工作站外框与深色舞台背景
- **机架面板灰** `#111622` — 侧边栏与属性检查器面板表面
- **影棚粉笔白** `#F8FAFC` — 主动态展示标题字形
- **时码薄荷绿** `#34D399` — 激活态播放头时间轴与主导出 CTA
- **信号琥珀黄** `#F59E0B` — 高亮强调与动态分割线

## 字体排版
- **展示标题** — Syne（OFL），字重 700/800。请自托管字体文件。
- **正文内容** — Space Grotesk（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：紧凑三栏式非线性编辑（NLE）工作站：左侧 260px 预设栏、居中自适应舞台、右侧 300px 属性检查器。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：基于 HTML5 Canvas 的纯程序化矢量排版与利落编辑构图；零外部图片。

## 形状与圆角
- 圆角规范：监视器画布圆角 14px，预设卡片与检查器输入框圆角 10px。（规范档位：`lg`）

## 动效语言
- 纯确定性 60fps Canvas `renderAt(t)` 逐帧渲染，零时间漂移
- 支持在 0–210 帧区间内实时拖拽预览

## 品牌语气
广电级动效设计工作站质感：曜黑监视器机身、锐利展示排版与帧级精准时码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kinetic-typography-titles-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
