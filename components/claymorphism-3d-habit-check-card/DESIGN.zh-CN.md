---
name: "3D 黏土软塑习惯打卡卡片"
name_en: "Claymorphism 3D Habit Check Card"
rounded: "full"
colors:
  warm_soft_cream: "#FBF6F0"
  porcelain_clay_shell: "#FFFBF6"
  almond_clay_row: "#F7EFE6"
  espresso_cocoa_ink: "#2E241F"
  warm_chestnut_ink: "#756256"
  mint_polymer_clay: "#7ED9A8"
  coral_peach_clay: "#FF9F89"
  sky_periwinkle_clay: "#8EC5FC"
  soft_lavender_clay: "#C4B5FD"
  butter_apricot_clay: "#FCD34D"
typography:
  card_title_3_5_completion_counter_celebratory_badge: { family: "Nunito", weights: [600, 700, 800] }
  habit_row_labels_duration_hints_controls_ui: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  completion_percentage_readout_tsx_code_snippet: { family: "JetBrains Mono", weights: [500] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚丰盈 3D 黏土习惯卡片正中置于充裕的 #FBF6F0 柔暖奶油留白之中。桌面端宽 clamp(410px, 37vw, 480px)，内边距 28px，5 行间距 12px，行内边距 14px，每行触控高 >=54px，顶栏 84px 圆形进度环；390x844 手机端宽 calc(100vw - 24px)、内边距 20px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "外层哑光黏土卡片 32px 大圆角；软塑习惯行 22px 圆角；图标软垫 16px 圆角；圆形进度槽、勾选圆钮、庆祝徽章与右下角控制胶囊均为 9999px 全圆角。"
---

# 3D 黏土软塑习惯打卡卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **柔暖奶油白** `#FBF6F0` — 默认 100dvh 均匀纯色画廊舞台画布
- **哑光瓷陶壳** `#FFFBF6` — 居中 32px 软塑 3D 黏土卡片表面与角落控制胶囊
- **杏仁黏土块** `#F7EFE6` — 未勾选软塑习惯行底色与进度环内凹槽底
- **浓缩可可墨** `#2E241F` — 卡片主标题、习惯名称与 3/5 圆形计数文字（对比度 >12:1）
- **暖栗子副墨** `#756256` — 习惯时长提示、副标题与底栏计数（对比度 >5.2:1）
- **薄荷软陶绿** `#7ED9A8` — 晨间散步激活黏土徽章、进度环主色与 5/5 完成微光
- **珊瑚蜜桃黏土** `#FF9F89` — 深度速写激活黏土徽章与暖色礼花点缀
- **晴空蓝黏土** `#8EC5FC` — 饮水 2L 激活黏土徽章与柔和触感高光
- **柔薰衣草黏土** `#C4B5FD` — 阅读 20 页激活黏土徽章与庆祝圆点缀色
- **奶油杏黄黏土** `#FCD34D` — 睡前拉伸激活黏土徽章与愉悦满格星点

## 字体排版
- **卡片主标题、3/5 完成度数字与庆祝徽章** — Nunito（OFL），字重 600/700/800。请自托管字体文件。
- **习惯行标题、时长提示与 Controls 界面** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **完成百分比读数与 TSX 代码片段** — JetBrains Mono（OFL），字重 500。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚丰盈 3D 黏土习惯卡片正中置于充裕的 #FBF6F0 柔暖奶油留白之中。桌面端宽 clamp(410px, 37vw, 480px)，内边距 28px，5 行间距 12px，行内边距 14px，每行触控高 >=54px，顶栏 84px 圆形进度环；390x844 手机端宽 calc(100vw - 24px)、内边距 20px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码多层 CSS 3D 黏土浮雕光影、圆润 SVG 进度弧与微粒圆点及 Lucide 矢量图标——零位图或外部 URL。

## 形状与圆角
- 圆角规范：外层哑光黏土卡片 32px 大圆角；软塑习惯行 22px 圆角；图标软垫 16px 圆角；圆形进度槽、勾选圆钮、庆祝徽章与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 按压软糯形变物理：指针按下 90ms 压扁至 scale(0.975, 0.955)，松开 340ms cubic-bezier(0.34, 1.56, 0.64, 1) 弹性回弹。
- 圆形黏土进度环：420ms cubic-bezier(0.34, 1.56, 0.64, 1) SVG stroke-dashoffset 顺滑推进与比例更新。
- 5/5 庆祝弹性跳动：集齐 5 项触发 560ms 圆环过冲弹跳与 8 枚马卡龙黏土圆点绽放。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，关闭弹跳与礼花，转为干净即时的勾选与进度环更新。

## 品牌语气
丰盈哑光 3D 软陶黏土、柔和马卡龙愉悦感、Q 弹弹簧趣味性与清晰易读对比度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/claymorphism-3d-habit-check-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
