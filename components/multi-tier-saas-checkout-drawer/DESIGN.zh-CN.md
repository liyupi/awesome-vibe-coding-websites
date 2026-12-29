---
name: "多档位 SaaS 订阅结账抽屉"
name_en: "Multi-Tier SaaS Checkout Drawer"
rounded: "full"
colors:
  luminous_alabaster: "#F6F8FC"
  porcelain_card: "#FFFFFF"
  mist_well: "#F1F4FA"
  slate_hairline: "#E2E8F0"
  cobalt_indigo: "#4F46E5"
  electric_sky: "#0EA5E9"
  mint_savings: "#059669"
  deep_ink: "#0F172A"
  muted_slate: "#64748B"
typography:
  card_header_plan_titles_and_bold_price_hero: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  form_labels_badges_and_summary_copy: { family: "Inter", weights: [400, 500, 600] }
  card_digits_promo_codes_tabular_pricing_and_receipt_ids: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "居中纯色舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）；单张结账卡片限宽 max-w-[496px] w-full（真实抽屉宽度并适配 390px 移动端）；卡片内边距移动端 20px / 桌面端 28px，内部区块垂直节奏 16px。"
radius: "主结账卡片 24px，内嵌档位卡与汇总底框 14px，输入框与主 CTA 按钮 12px，计费周期切换器与状态徽章 9999px。"
---

# 多档位 SaaS 订阅结账抽屉 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **莹白画布** `#F6F8FC` — 居中结账卡片背后的平整统一纯色舞台背景
- **瓷白卡片** `#FFFFFF` — 主结账抽屉表面，配多层柔和工作室阴影
- **雾蓝凹槽** `#F1F4FA` — 计费分段轨道、订单明细底框与未选中标签底色
- **细线石板** `#E2E8F0` — 锐利 1px 结构描边、输入框边框与水平分隔线
- **钴蓝靛青** `#4F46E5` — 选中套餐边框环、当前支付标签与主结账按钮主色
- **电光天青** `#0EA5E9` — 主按钮悬停高光扫过与支付回执光晕的辅助渐变亮色
- **薄荷立省** `#059669` — 年付立省徽章、优惠码已核验标签与完成对勾色
- **深邃墨蓝** `#0F172A` — 主排版文字、加粗价格数字与激活态控件文字
- **柔和青灰** `#64748B` — 辅助说明、席位明细与安全信任微文案

## 字体排版
- **卡片头栏、套餐名称与主价格展示** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **表单标签、状态徽章与摘要文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **卡号数字、优惠码、等宽价格与回执编号** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：居中纯色舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）；单张结账卡片限宽 max-w-[496px] w-full（真实抽屉宽度并适配 390px 移动端）；卡片内边距移动端 20px / 桌面端 28px，内部区块垂直节奏 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码矢量工艺：定制几何 SVG [BRAND] 品牌徽标、原创抽象几何卡组织标识、Lucide 图标（CreditCard、Zap、Wallet、Tag、Check、ShieldCheck、Lock、Sparkles、RotateCcw、Volume2、VolumeX、Code2、X）及本地 HTML Canvas 彩纸迸发。

## 形状与圆角
- 圆角规范：主结账卡片 24px，内嵌档位卡与汇总底框 14px，输入框与主 CTA 按钮 12px，计费周期切换器与状态徽章 9999px。（规范档位：`full`）

## 动效语言
- 月付 / 年付切换器内的白色滑块采用弹簧滑动（280ms cubic-bezier(0.22, 1, 0.36, 1)），配合折合月价与今日应付金额的平滑数字插值滚动。
- 银行卡、快捷支付与数字钱包三标签间采用弹簧高度与透明度交叉淡入淡出，无布局跳动。
- 优惠码核验成功时触发已验证徽章弹入（220ms cubic-bezier(0.34, 1.56, 0.64, 1)）并即时展示原价删除线。
- 主 CTA 按钮具备悬停高光扫过、按压 scale(0.985) 触感、650ms 加载处理态，随后过渡至描边对勾与本地 Canvas 彩纸礼花。
- 完整支持 prefers-reduced-motion，自动禁用彩纸粒子飞行并切换为利落即时状态。

## 品牌语气
清透金融科技质感：利落通透、值得信赖、高对比且富有物理触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/multi-tier-saas-checkout-drawer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
