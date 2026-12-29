---
name: "手绘速写社区投票卡片"
name_en: "Hand-Drawn Sketch Poll Vote Card"
rounded: "full"
colors:
  warm_cream_notebook_stage: "#FAF7F0"
  cotton_cardstock_cream: "#FFFDF8"
  archival_fineliner_ink: "#231F20"
  warm_pencil_graphite: "#6B6258"
  soft_paper_shadow: "#E5DEC9"
  tangerine_marker: "#F2845C"
  sage_leaf_marker: "#72B896"
  honey_highlighter: "#F2C14E"
  dusty_periwinkle_marker: "#8E9BE0"
  kraft_paper_finish: "#F0E7D5"
  chalkboard_ink_finish: "#1C1E22"
typography:
  hand_drawn_poll_question_headline_celebratory_accents: { family: "Caveat", weights: [600, 700] }
  poll_option_labels_hints_friendly_sketch_buttons: { family: "Patrick Hand", weights: [400] }
  tabular_vote_percentages_vote_counts_tsx_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "全屏 100dvh 居中弹性舞台，将一枚有机手绘 SVG 投票卡正中呈现于充裕的 #FAF7F0 暖奶油留白之中。桌面端宽 clamp(430px, 36vw, 500px)，内边距 24px-28px，4 行宽敞选项（>=54px 高）间距 12px，底部配手绘分隔统计栏；390x844 手机端宽 calc(100vw - 28px)、内边距 20px、严格 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "有机手绘 SVG 贝塞尔轮廓（卡片外框约 14px–18px 不规则手账圆角，投票选项框约 10px–12px 手绘圆角）；右下角控制胶囊采用 9999px 手绘椭圆廓形；Controls 弹层为 14px 手绘墨线框。"
---

# 手绘速写社区投票卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖奶油手账画布** `#FAF7F0` — 默认 100dvh 均匀纯色舞台背景
- **棉纸奶油卡面** `#FFFDF8` — 温润档案速写本投票卡片底色
- **档案针管笔墨黑** `#231F20` — 手绘 SVG 墨线边框、主问题标题、选项文案与手绘对勾（对比度 >15:1）
- **暖铅笔石墨灰** `#6B6258` — 辅助提示、总票数与轻盈手账注释（对比度 >5.5:1）
- **柔和纸张投影** `#E5DEC9` — 卡片下方手工错位暖纸阴影
- **橘粉马克笔** `#F2845C` — 选项 1 斜向交叉排线马克笔填充与星芒点缀色
- **鼠尾草绿马克笔** `#72B896` — 选项 2 斜向交叉排线马克笔填充色
- **蜂蜜黄荧光笔** `#F2C14E` — 选项 3 马克笔填充与顶栏印章手绘高亮底划线
- **柔雾长春花紫** `#8E9BE0` — 选项 4 斜向交叉排线马克笔填充色
- **牛皮纸饰面** `#F0E7D5` — Controls 弹层内可选的复古暖牛皮纸舞台画布饰面
- **黑板粉笔墨黑** `#1C1E22` — Controls 弹层内可选的深色黑板手绘舞台饰面

## 字体排版
- **手绘投票问题主标题与庆祝点缀** — Caveat（OFL），字重 600/700。请自托管字体文件。
- **投票选项标签、引导提示与友好手绘按钮** — Patrick Hand（OFL），字重 400。请自托管字体文件。
- **等宽百分比数字、票数统计与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，将一枚有机手绘 SVG 投票卡正中呈现于充裕的 #FAF7F0 暖奶油留白之中。桌面端宽 clamp(430px, 36vw, 500px)，内边距 24px-28px，4 行宽敞选项（>=54px 高）间距 12px，底部配手绘分隔统计栏；390x844 手机端宽 calc(100vw - 28px)、内边距 20px、严格 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的有机手绘 SVG 墨线框、斜向交叉排线马克笔底纹、庆祝对勾涂鸦与角标小星星——零外部纸张贴图、位图与外链 URL。

## 形状与圆角
- 圆角规范：有机手绘 SVG 贝塞尔轮廓（卡片外框约 14px–18px 不规则手账圆角，投票选项框约 10px–12px 手绘圆角）；右下角控制胶囊采用 9999px 手绘椭圆廓形；Controls 弹层为 14px 手绘墨线框。（规范档位：`full`）

## 动效语言
- 手绘斜向马克笔/交叉排线填充动画：点击任意选项，其 SVG 裁切斜向排线进度条以 420ms cubic-bezier(0.22, 1, 0.36, 1) 舒展填充并伴随细腻笔触绘出。
- 流畅百分比滚动计数：每次投票、改投或重置时，总票数与各选项占比通过 requestAnimationFrame 与 tabular-nums 在 360ms 内平滑计数过渡。
- 庆祝手绘对勾涂鸦：选中选项旁以 SVG stroke-dashoffset 在 280ms 内生动绘出墨线对勾与 3 道小星芒。
- 手绘选项悬停轻抬：悬停任一选项时，手绘框轻盈上浮 -1.5px 并略微加深暖墨阴影。
- 手势激活毡尖笔摩擦音效：投票/改投触发柔和合成马克笔涂色沙沙声，重置触发橡皮擦轻拂声，由 data-vf-stage-chrome 内静音按钮控制。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，排线填充、对勾涂鸦与百分比在 100ms 内利落切换，无晃动。

## 品牌语气
温暖、手作感、地道速写本氛围、亲切且富有趣味——宛如黑色档案针管笔墨线与粉彩马克笔落在厚实奶油棉纸之上。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/hand-drawn-sketch-poll-vote-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
