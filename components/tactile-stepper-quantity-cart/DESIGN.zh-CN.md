---
name: "触感滚轮步进数量购物卡"
name_en: "Tactile Stepper Quantity Cart"
rounded: "full"
colors:
  warm_stone_paper: "#F4F2ED"
  alabaster_card_sheet: "#FCFBF8"
  recessed_clay_tray: "#EFECE4"
  pressed_paper_hairline: "#E1DBD0"
  espresso_charcoal_ink: "#1C1917"
  warm_umber_secondary: "#6B645A"
  kiln_terracotta_accent: "#B55D3C"
  botanical_sage_discount: "#2E6F52"
typography:
  product_item_title_editorial_checkout_total_accent: { family: "Newsreader", weights: [400, 500, 600] }
  size_finish_pills_promo_labels_summary_lines_cta_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  vertical_rolling_odometer_digits_craft20_code_chip_prices_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，居中呈现紧凑触感结算购物卡（宽 clamp(360px, 34vw, 456px)，内边距 22px–24px）于充裕 #F4F2ED 暖石纸留白中。垂直节律 16px–18px，触控热区 >=40px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "暖雪花石膏外壳 24px 圆角配 1px 压纹纸边线与柔和画廊阴影；矢量器物展格 16px 圆角；展开后的优惠码内联托盘 12px 圆角；规格胶囊、圆形步进键、滚轮胶囊、CRAFT20 激活折扣胶囊、主按钮与右下角控制胶囊均为 9999px 全圆角。"
---

# 触感滚轮步进数量购物卡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖石纸画布** `#F4F2ED` — 默认 100dvh 均匀纯色画廊舞台画布
- **雪花石膏卡面** `#FCFBF8` — 居中触感结算卡片外壳与角落控制胶囊
- **凹嵌陶土展槽** `#EFECE4` — 矢量器物徽标格、步进器轨道与未选中规格胶囊
- **压纹纸极细边线** `#E1DBD0` — 1px 卡片外框、分隔细线与优惠码输入框描边
- **浓焙炭黑主墨** `#1C1917` — 商品主标题、激活规格填充、滚轮数字与主按钮（对比度 >15:1）
- **暖褐次级墨** `#6B645A` — 工坊眉标、釉面说明、小计标签与优惠码引导（对比度 >5.4:1）
- **窑烧赤陶点缀** `#B55D3C` — 定制矢量器物釉面高光、微点缀与轻柔校验提示
- **植物鼠尾草绿** `#2E6F52` — 已生效 CRAFT20 折扣胶囊、−20% 省额行与订单确认对勾

## 字体排版
- **商品主标题与编排结算总价强调** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **规格/釉面胶囊、优惠码标签、摘要行、CTA 与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **纵向滚轮数字、CRAFT20 码芯片、金额数值与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，居中呈现紧凑触感结算购物卡（宽 clamp(360px, 34vw, 456px)，内边距 22px–24px）于充裕 #F4F2ED 暖石纸留白中。垂直节律 16px–18px，触控热区 >=40px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码原创内联 SVG 工作室粗陶器物徽标与利落 Lucide 矢量图标——零外部图片或 CDN 资源。

## 形状与圆角
- 圆角规范：暖雪花石膏外壳 24px 圆角配 1px 压纹纸边线与柔和画廊阴影；矢量器物展格 16px 圆角；展开后的优惠码内联托盘 12px 圆角；规格胶囊、圆形步进键、滚轮胶囊、CRAFT20 激活折扣胶囊、主按钮与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 纵向滚轮里程表步进器：260ms cubic-bezier(0.22, 1, 0.36, 1) 逐位纵向数字带平滑滚动，同步驱动数量（− / 2 / +）与货币总额且零宽度跳动。
- 实体机械按压阻尼：120ms scale(0.95) 叠加 1px 下沉回弹作用于步进按键与 Small/Studio/Grand 规格胶囊，同步响起 Web Audio 合成机械咔嗒声。
- 可折叠优惠码托盘：240ms 平滑高度与透明度内联展开 CRAFT20 输入框，应用后无缝变形为植物鼠尾草绿 −20% 徽章。
- 器物徽标比例响应：280ms 丝滑缩放与釉面色温过渡，直观呼应所选尺寸规格。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，滚轮与优惠码状态清爽即时更新无持续动画。

## 品牌语气
暖石纸极简美学、实体手作器物触感、克制编排留白与精密机械感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-stepper-quantity-cart · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
