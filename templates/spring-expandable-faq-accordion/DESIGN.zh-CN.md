---
name: "弹簧展开式 FAQ 手风琴"
name_en: "Spring Expandable FAQ Accordion"
rounded: "full"
colors:
  warm_archival_paper: "#F6F3EC"
  matte_ivory_folio: "#FCFBF8"
  soft_linen_wash: "#F7F3EA"
  warm_limestone_rule: "#E4DDD0"
  espresso_editorial_ink: "#1E1B18"
  muted_umber_ink: "#5E574E"
  burnt_sienna_accent: "#B84A27"
  terracotta_blush_tint: "#F3E4DC"
  archival_stone_index: "#8B8276"
  botanical_sage_confirm: "#2E6F56"
typography:
  card_title_expressive_editorial_numerals: { family: "Fraunces", weights: [400, 500, 600] }
  faq_questions_answer_prose_filter_input_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  01_05_row_indices_open_count_telemetry_category_badges_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚编排风 FAQ 卡片正中置于充裕的 #F6F3EC 暖纸留白之中。桌面端卡片宽 clamp(540px, 46vw, 660px)，顶栏内边距 28px，行内水平 20px / 垂直 18px 内边距，筛选框与切换按钮间距 12px，所有触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "哑光象牙外壳 20px 圆角配 1px 暖石灰细线与温润柔和环境投影；行内筛选框与全部展开按钮 12px 圆角；分类标签 6px 圆角；左侧强调竖线端帽、展开计数胶囊与右下角控制胶囊均为 9999px 全圆角。"
---

# 弹簧展开式 FAQ 手风琴 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调典藏纸** `#F6F3EC` — 默认 100dvh 均匀纯色画廊舞台画布
- **哑光象牙页** `#FCFBF8` — 居中编排风 FAQ 手风琴卡片表面与角落控制胶囊
- **柔暖亚麻晕** `#F7F3EA` — 展开行柔和底色渲染、行内筛选输入凹槽与切换按钮悬停填充
- **暖石灰细线** `#E4DDD0` — 1px 卡片外框、行间细分割线与筛选框边线
- **意式浓缩墨** `#1E1B18` — Fraunces 卡片主标题、问题标题与激活态控件文字（对比度 >14:1）
- **柔褐副墨色** `#5E574E` — 展开答复正文、卡片副标题与次级辅助信息（对比度 >6.2:1）
- **焦赭陶土红** `#B84A27` — 展开行左侧强调竖线、展开态几何加减号、焦点环与命中关键词高亮
- **暖陶淡釉底** `#F3E4DC` — 展开行分类标签柔暖底色与搜索命中词底纹
- **典藏石编号** `#8B8276` — 等宽 01–05 行序号、折叠态几何符号描边与搜索图标
- **鼠尾草确认绿** `#2E6F56` — TSX 复制成功确认态与音频激活指示圆点

## 字体排版
- **卡片标题与表现力编排序号** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **FAQ 问题标题、答复正文、筛选输入框与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **01–05 行序号、展开计数读数、分类标签与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚编排风 FAQ 卡片正中置于充裕的 #F6F3EC 暖纸留白之中。桌面端卡片宽 clamp(540px, 46vw, 660px)，顶栏内边距 28px，行内水平 20px / 垂直 18px 内边距，筛选框与切换按钮间距 12px，所有触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码编排字体、清脆几何 SVG 加减号细线图形、暖调典藏 CSS 层次深度与 Lucide 矢量图标——零位图图片、外部字体或远程网络 URL。

## 形状与圆角
- 圆角规范：哑光象牙外壳 20px 圆角配 1px 暖石灰细线与温润柔和环境投影；行内筛选框与全部展开按钮 12px 圆角；分类标签 6px 圆角；左侧强调竖线端帽、展开计数胶囊与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 弹簧高度插值：requestAnimationFrame 阻尼谐振弹簧（默认丝滑 k=240, d=26）丝滑展开与收起每条答复面板，同步透明度与 8px 至 0px 微位移落位，零裁切。
- 旋转几何加减号：260ms cubic-bezier(0.22, 1, 0.36, 1) 垂直竖线旋转 90deg 并收缩融合为减号，色值由 #8B8276 过渡至 #B84A27。
- 左侧激活强调竖线：240ms cubic-bezier(0.22, 1, 0.36, 1) 以行中点为基准 scaleY(0 -> 1) 显现，同步 200ms 柔暖亚麻底色过渡。
- 批量全部展开/收起错峰波浪：每行错开 35ms 依次触发弹簧展开，如典藏书页舒展而非机械突跳。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，高度、强调竖线与加减号即时落位并保持干净透明度切换。

## 品牌语气
暖调典藏纸张、克制瑞士编排字体、内敛书卷工艺感与清晰弹簧触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-expandable-faq-accordion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
