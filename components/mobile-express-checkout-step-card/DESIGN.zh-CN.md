---
name: "移动端极速三步结账折叠卡片"
name_en: "Mobile Express Checkout Step Card"
rounded: "full"
colors:
  frosted_studio_canvas: "#F5F7FA"
  porcelain_checkout_card: "#FFFFFF"
  frosted_step_surface: "#F8FAFC"
  hairline_cloud_border: "#E2E8F0"
  calm_slate_ink: "#0F172A"
  muted_workspace_slate: "#64748B"
  completed_emerald_accent: "#059669"
  focus_cobalt_accent: "#2563EB"
typography:
  step_titles_option_labels_buttons_summary_rows_and_drawer_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_prices_masked_card_digits_order_confirmation_code_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "光学居中的零干扰明亮展台构图，无外围顶栏、主标题或页脚，且绝不裁切卡片底部。独立结账卡宽度为 w-[min(412px,calc(100vw-32px))]，内部留白 18px，三张手风琴步骤卡之间保持 10px 垂直节奏，每个单选卡、编辑按钮及继续/下单主按钮均保证 >=44px 触控高度。"
radius: "外层极速结账卡 28px，内部步骤手风琴卡与翡翠汇总行 18px，可选配送与支付磁贴 14px，分段进度条与编辑徽章 9999px，右下角 Controls/Code 浮动弹层 18px。"
---

# 移动端极速三步结账折叠卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂日光画布** `#F5F7FA` — 纯净统一、零多余元素的全视口明亮展台底色
- **陶瓷白结账卡** `#FFFFFF` — 独立手风琴卡片主体，配 1px 石板细边与柔和层次投影
- **磨砂步骤底面** `#F8FAFC` — 待命步骤、表单输入框及未选中配送卡的轻盈内凹浅底
- **云雾细线描边** `#E2E8F0` — 手风琴行间与触感按钮边缘的利落 1px 结构分割线
- **静谧深石板墨** `#0F172A` — 步骤主标题、实时订单总额数字、激活选项文案及主按钮底色
- **柔和工作区灰** `#64748B` — 次级地址摘要、配送时效说明与待命步骤标签
- **完成态翡翠绿** `#059669` — 已完成步骤对勾徽章、翡翠浅底汇总行（#ECFDF5）、进度条填充及下单确认绽放主色
- **聚焦钴蓝高亮** `#2563EB` — 当前步骤高亮环、已选配送/支付卡片描边与键盘聚焦外框

## 字体排版
- **步骤标题、选项标签、按钮、汇总行与抽屉界面** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽价格、脱敏卡号、订单确认编号与 TSX 代码检视器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的零干扰明亮展台构图，无外围顶栏、主标题或页脚，且绝不裁切卡片底部。独立结账卡宽度为 w-[min(412px,calc(100vw-32px))]，内部留白 18px，三张手风琴步骤卡之间保持 10px 垂直节奏，每个单选卡、编辑按钮及继续/下单主按钮均保证 >=44px 触控高度。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的极简矢量徽标与 Lucide 图标，零外部图片请求。包含 [PRODUCT_NAME] 几何陶瓷器皿 SVG 缩略图、通用无商标支付卡与钱包线条图标，以及订单确认态动态 SVG 翡翠绽放印章。

## 形状与圆角
- 圆角规范：外层极速结账卡 28px，内部步骤手风琴卡与翡翠汇总行 18px，可选配送与支付磁贴 14px，分段进度条与编辑徽章 9999px，右下角 Controls/Code 浮动弹层 18px。（规范档位：`full`）

## 动效语言
- 展开或折叠任意步骤时，通过 CSS grid-template-rows (0fr -> 1fr) 在 340ms cubic-bezier(0.22, 1.15, 0.36, 1) 内完成弹簧高度插值，并同步叠加透明度与 6px 轻盈纵向滑移，令相邻步骤顺滑退让零生硬跳动。
- 完成步骤时数字序号徽章以 240ms 弹簧缩放切换为实心翡翠绿对勾圆章（#059669），折叠后的汇总行柔和染上薄荷浅绿（#ECFDF5）并右侧对齐「编辑」胶囊。
- 切换配送速度或启用优惠码 STUDIO10 时，卡片顶部实时等宽总价伴随利落的 180ms 数值高亮脉动。
- 点击「提交订单」按钮后先呈现 420ms 触感处理微光，随即顺滑切换至订单已确认界面，触发 SVG 描边对勾与 12 道辐射状翡翠礼花光环绽放。
- 所有弹簧过渡、确认绽放射线与微光状态均严格遵循 prefers-reduced-motion: reduce，降级为利落清晰的即时切换。

## 品牌语气
静谧、极简、磨砂日光般的通透秩序感，辅以令人安心的翡翠绿确认反馈与细腻弹簧物理手感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-express-checkout-step-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
