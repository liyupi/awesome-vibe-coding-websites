---
name: "Bento 数据指标卡片 UI 套件"
name_en: "Bento Metric Cards UI Kit"
rounded: "full"
colors:
  ceramic_ground: "#F7F8FA"
  obsidian_canvas: "#090D14"
  graphite_ink: "#111827"
  signal_emerald: "#10B981"
  cobalt_metric: "#3B82F6"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "16px Bento 网格槽宽，24px 卡片内边距，1360px 最大容器宽度。"
radius: "16px Bento 卡片圆角，8px 内部徽章圆角，999px 时间范围胶囊按钮圆角。"
---

# Bento 数据指标卡片 UI 套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **陶瓷素白** `#F7F8FA` — 浅色模式工作室画布背景
- **曜石暗布** `#090D14` — 深色模式画布背景
- **石墨深灰** `#111827` — 主指标数字与卡片标题文字色
- **信号翠绿** `#10B981` — 正向增长徽章与核心迷你折线图强调色
- **钴蓝指标** `#3B82F6` — 次级图表数据系列强调色

## 字体排版
- **展示标题** — Inter（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：16px Bento 网格槽宽，24px 卡片内边距，1360px 最大容器宽度。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯锐利 SVG 微型可视化图表、等宽数字排版与细腻网格参考线；零外部图片依赖。

## 形状与圆角
- 圆角规范：16px Bento 卡片圆角，8px 内部徽章圆角，999px 时间范围胶囊按钮圆角。（规范档位：`full`）

## 动效语言
- 切换 7D/30D/90D/1Y 时间范围时，SVG 路径平滑变形与柱状图高度弹性过渡（280ms）
- 迷你折线图与热力图配备实时十字准星追踪提示框

## 品牌语气
瑞士精密数据排版美学：等宽对齐数字、利落细线边框、温润陶瓷浅色与深邃石板暗色双主题。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-metric-cards-ui-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
