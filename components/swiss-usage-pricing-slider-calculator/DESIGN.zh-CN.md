---
name: "瑞士风按量计费滑杆计算器"
name_en: "Swiss Usage Pricing Slider Calculator"
rounded: "none"
colors:
  swiss_alabaster_stage: "#F5F4F0"
  drafting_paper_white: "#FFFFFF"
  carbon_swiss_ink: "#161614"
  signal_vermilion: "#E03C28"
  hairline_structural_rule: "#D8D5CC"
  graphite_slate_ink: "#5A5852"
  recessed_alabaster_cell: "#EFECE5"
  savings_forest_green: "#166534"
  archival_drafting_grey: "#E6E4DC"
  nocturnal_swiss_dark: "#121211"
typography:
  tabular_grotesque_price_numerals_tier_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_billing_toggle_sla_note_action_button: { family: "Inter", weights: [400, 500, 600, 700] }
  index_stamp_tick_values_unit_cost_metrics_tsx_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性舞台，将一枚锐利切角瑞士按量计费计算器正中呈现于充裕的 #F5F4F0 留白之中。桌面端卡片宽 clamp(460px, 38vw, 540px)，单元格内边距 24px，以 1px 内部细线划分 5 个水平结构带，触控目标 >=44px；390x844 手机端宽 calc(100vw - 28px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "卡片外框、月付/年付开关外框与主 CTA 按钮采用 2px 建筑感微倒角；外露结构分隔线与游标刻度线为 0px 锐角；精加工游标滑块 1px 细倒角；右下角控制胶囊与 Controls 弹层采用 2px 瑞士方正轮廓。"
---

# 瑞士风按量计费滑杆计算器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士雪花石膏画布** `#F5F4F0` — 默认 100dvh 均匀纯色舞台背景
- **制图纸纯白** `#FFFFFF` — 利落建筑感定价计算器卡片主表面
- **碳黑瑞士油墨** `#161614` — 核心大号数字、1px 外框结构线、选中开关填充与游标滑块（对比度 >16:1）
- **信号朱红** `#E03C28` — 磁吸滑杆激活进度条、游标滑块中心指示细线、当前档位圆点与悬停强调色
- **极细结构分隔线** `#D8D5CC` — 卡片内部 1px 外露建筑分隔线与滑杆轨道底轨
- **石墨灰墨色** `#5A5852` — 次级标签、刻度数字与单价说明文字（对比度 >6.5:1）
- **凹陷浅石膏底格** `#EFECE5` — 未选开关凹槽与单价成本拆解条的柔和底色
- **省钱森林绿** `#166534` — 高对比度年付省 20% 提示与方案锁定确认标识
- **档案制图灰** `#E6E4DC` — Controls 弹层内可选的备用舞台画布饰面
- **瑞士暗夜炭黑** `#121211` — Controls 弹层内可选的高对比度深色瑞士舞台饰面

## 字体排版
- **等宽数字价格与档位标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签、周期开关、SLA 说明与行动按钮** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **编号印记、刻度读数、单价指标与 TSX 代码片段** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，将一枚锐利切角瑞士按量计费计算器正中呈现于充裕的 #F5F4F0 留白之中。桌面端卡片宽 clamp(460px, 38vw, 540px)，单元格内边距 24px，以 1px 内部细线划分 5 个水平结构带，触控目标 >=44px；390x844 手机端宽 calc(100vw - 28px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码打造的瑞士国际主义建筑几何、1px 极细结构线、精密游标刻度、等宽数字排版与 Lucide 矢量图标——零位图图片与外部 URL。

## 形状与圆角
- 圆角规范：卡片外框、月付/年付开关外框与主 CTA 按钮采用 2px 建筑感微倒角；外露结构分隔线与游标刻度线为 0px 锐角；精加工游标滑块 1px 细倒角；右下角控制胶囊与 Controls 弹层采用 2px 瑞士方正轮廓。（规范档位：`none`）

## 动效语言
- 磁吸步进滑杆吸附：拖拽或点击任意校准刻度时，游标滑块以 150ms cubic-bezier(0.2, 0.9, 0.25, 1) 精准吸附到档位刻槽，同步刷新信号朱红进度轨道。
- 平滑等宽价格插值：切换档位或月付/年付时，大号 Space Grotesk 价格数字借助 tabular-nums 在 220ms 内平滑滚动过渡，零横向抖动。
- 月付/年付（-20%）开关卡位：深色选中滑块在 2px 细框开关内以 160ms 利落滑移并即时更新年度立省金额。
- 手势激活机械棘轮音效：9ms Web Audio 游标滴答声随 8 个档位音高微升，搭配利落开关点击声，可通过 data-vf-stage-chrome 胶囊一键静音。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，将价格与滑杆更新平滑降级为即时利落切换，无过冲回弹。

## 品牌语气
克制严谨、瑞士网格建筑感、超高可读性、触感真实且机械精准——致敬经典瑞士平面排版与精密游标卡尺仪器。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swiss-usage-pricing-slider-calculator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
