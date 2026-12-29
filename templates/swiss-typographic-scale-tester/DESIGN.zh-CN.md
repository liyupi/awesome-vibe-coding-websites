---
name: "瑞士字阶比例检测器"
name_en: "Swiss Typographic Scale Tester"
rounded: "none"
colors:
  swiss_alabaster_canvas: "#F5F4F0"
  drafting_paper_white: "#FDFCF9"
  muted_grid_well: "#ECEAE3"
  architectural_ink: "#141413"
  graphite_metadata: "#57554F"
  rule_hairline: "#D4D1C7"
  signal_vermilion: "#E03C28"
  vermilion_paper_wash: "#FCEAE7"
typography:
  card_title_modular_scale_labels_all_live_grotesque_specimens_display_h1_h2_body_caption: { family: "Inter", weights: [400, 500, 600, 700, 800] }
  vermilion_px_rem_badges_ratio_numbers_1_125_1_618_css_custom_properties_tsx_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚锐角瑞士排版层级检测卡片正中置于充裕 #F5F4F0 雪花石膏留白中。桌面端宽 clamp(620px, 56vw, 760px)，0-2px 边框，内边距 24px，5 行极细线样张（168px 左规格栏 + 右样张栏），底部复制按钮高 >=44px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制栏固定于 16px 边距（bottom-4 right-4）。"
radius: "严格遵循国际主义平面风格 0px–2px 锐利建筑转角，涵盖卡片外壳（2px）、比例选择按钮（2px）、朱红 px/rem 徽章（2px）、方形滑块手柄（0px）、复制 CSS 按钮（2px）与角落控制栏（2px）。"
---

# 瑞士字阶比例检测器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士雪花石膏** `#F5F4F0` — 默认 100dvh 均匀纯色画廊舞台画布
- **制图纸纯白** `#FDFCF9` — 锐角瑞士检测卡片外壳与角落控制栏底面
- **哑光网格浅槽** `#ECEAE3` — 分段模数比例选择器托盘与滑块凹轨底色
- **建筑纯墨黑** `#141413` — 全部样张字体、卡片主标题、选中比例键与复制 CSS 主按钮（对比度 >16:1）
- **石墨规格灰** `#57554F` — 行高参数、比例说明与未选中比例按钮（对比度 >6.5:1）
- **极细标尺线** `#D4D1C7` — 1px 瑞士建筑网格外框与样张水平分隔线
- **信号朱红** `#E03C28` — 标志性瑞士 px/rem 徽章、滑块填充与手柄、选中刻度及按钮悬停强调色
- **朱红浅纸晕** `#FCEAE7` — 高对比朱红 px/rem 矩形徽章柔和底衬色

## 字体排版
- **卡片标题、模数比例标签与全部实时无衬线样张（Display/H1/H2/Body/Caption）** — Inter（OFL），字重 400/500/600/700/800。请自托管字体文件。
- **朱红 px/rem 徽章、比例数值（1.125-1.618）、CSS Custom Properties 与 TSX 代码** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚锐角瑞士排版层级检测卡片正中置于充裕 #F5F4F0 雪花石膏留白中。桌面端宽 clamp(620px, 56vw, 760px)，0-2px 边框，内边距 24px，5 行极细线样张（168px 左规格栏 + 右样张栏），底部复制按钮高 >=44px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制栏固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码瑞士排版网格、极细标尺线、实时数学字阶样张与 Lucide 矢量图标——零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：严格遵循国际主义平面风格 0px–2px 锐利建筑转角，涵盖卡片外壳（2px）、比例选择按钮（2px）、朱红 px/rem 徽章（2px）、方形滑块手柄（0px）、复制 CSS 按钮（2px）与角落控制栏（2px）。（规范档位：`none`）

## 动效语言
- 实时字阶重算：拖动 14px–20px 基础字号滑块时，各级样张字号、行高与信号朱红 px/rem 读数顺滑零抖动同步更新。
- 比例档位切换：在 1.125 Minor、1.250 Major、1.333 Fourth 与 1.618 Golden 间切换时，样张字号以 180ms cubic-bezier(0.2, 0, 0, 1) 建筑级干脆节奏过渡。
- 复制 CSS 确认反馈：点击复制 CSS 利落翻转为朱红强调的「已复制 :root CSS」确认态并维持 2.2s。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，比例切换瞬时生效无过渡延迟。

## 品牌语气
国际主义平面风格纪律、克制极细网格线、锐利 0–2px 建筑感几何轮廓与信号朱红数学清晰度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swiss-typographic-scale-tester · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
