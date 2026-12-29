---
name: "阿尔卑斯私汤温泉酒店官网"
name_en: "Alpine Private Hot Spring Hotel Website"
rounded: "full"
colors:
  alabaster_limestone: "#F4F1EA"
  warm_dolomite: "#E8E2D6"
  deep_quartzite: "#1C2224"
  glacial_mineral_teal: "#2A5C60"
  alpine_cedar_terracotta: "#A65D3B"
  brushed_bronze: "#947A58"
  travertine_rule: "#D6CEC0"
typography:
  architectural_display_serif: { family: "Fraunces", weights: [400, 500, 600] }
  body_and_booking_ui: { family: "DM Sans", weights: [400, 500, 600, 700] }
  elevation_temperature_and_tariff_telemetry: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "沉稳的建筑比例，容器最大宽度 max-w-[1340px]，移动端 24px / 桌面端 56px 外部边距，96px–128px 垂直章节间距，并以 1px 洞石细线（#D6CEC0）锚定节奏。"
radius: "利落的石材切面几何：满宽建筑摄影与对比矩阵采用 2px 微锐边角，估算器面板与疗愈卡片采用 8px 温润倒角，季节切换与按钮采用 9999px 胶囊圆角。"
---

# 阿尔卑斯私汤温泉酒店官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪花石灰岩** `#F4F1EA` — 全站日光建筑主画布底色
- **暖白云石** `#E8E2D6` — 凹陷套房对比格、估算器账单卡与疗愈日程底色
- **深石英岩** `#1C2224` — 主编辑标题、正文深墨色与页脚底色
- **冰川矿泉青** `#2A5C60` — 首屏坐标栏、当前选中套房标签与主操作按钮的核心矿泉强调色
- **雪松陶土棕** `#A65D3B` — 首屏水温印记、桑拿徽标及选中疗愈日程节点的第二暖木强调色
- **磨砂古铜** `#947A58` — 克制的建筑元信息、海拔标注与细描边图标
- **洞石细线** `#D6CEC0` — 1px 建筑网格线与表格分割线

## 字体排版
- **建筑展示衬线** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **正文与预订界面** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **海拔、水温与房价数据** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：沉稳的建筑比例，容器最大宽度 max-w-[1340px]，移动端 24px / 桌面端 56px 外部边距，96px–128px 垂直章节间距，并以 1px 洞石细线（#D6CEC0）锚定节奏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张风格统一、本地下载至 public/images/ 的日光阿尔卑斯建筑摄影作品：hero.webp（16:9 室内外贯通雪花石无边温泉池与雪峰晨雾）、springs.webp（4:3 斜射山间日光穿透蒸汽的石灰岩私汤汤室与古铜泉嘴）、suite.webp（4:3 俯瞰云雾松林的极简灰泥与雪松套房）。

## 形状与圆角
- 圆角规范：利落的石材切面几何：满宽建筑摄影与对比矩阵采用 2px 微锐边角，估算器面板与疗愈卡片采用 8px 温润倒角，季节切换与按钮采用 9999px 胶囊圆角。（规范档位：`full`）

## 动效语言
- 区块滚动呈现从容的 420ms cubic-bezier(0.22, 1, 0.36, 1) 淡入落位，且默认绝不隐藏任何区块。
- 调整季节入住晚数、套房等级或疗愈加购项时，实时费用明细呈现顺滑数字过渡。
- 六幕全天候温泉疗愈时间轴与套房对比高亮列配备轻柔滑移的选中指示器。
- 完整支持 prefers-reduced-motion，在减弱动态模式下呈现利落无延迟的即时状态。

## 品牌语气
沉静、建筑化、清冽而富疗愈力——唤起温润洞石、袅袅温泉蒸汽与静谧山谷空气的感官体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/alpine-private-hot-spring-hotel-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
