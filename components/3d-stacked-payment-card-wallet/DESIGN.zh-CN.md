---
name: "3D 堆叠金属支付卡包"
name_en: "3D Stacked Payment Card Wallet"
rounded: "full"
colors:
  vault_void: "#07090D"
  dock_carbon: "#10141C"
  electric_volt: "#C8FF2E"
  titanium_slate: "#1C222E"
  anodized_cobalt: "#2563EB"
  burnished_amber: "#F59E0B"
  frost_cyan: "#38BDF8"
  pure_alabaster: "#F8FAFC"
  graphite_muted: "#8B95A8"
typography:
  card_tier_titles_wallet_brand_mark_and_hero_balance: { family: "Space Grotesk", weights: [500, 600, 700] }
  utility_buttons_status_chips_and_labels: { family: "Inter", weights: [400, 500, 600] }
  embossed_card_numbers_expiry_cvv_peek_and_tabular_balances: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中纯色舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）；单卡包组件限宽 max-w-[460px] w-full；卡片保持 ISO 1.586:1 真实宽高比，上方露出 34px 可点击卡脊，正下方紧接 16px 内边距工具底座。"
radius: "支付卡面 20px 配 1px 镜面内高光边，工具底座 20px，操作胶囊 12px，状态徽章与角落控制胶囊 9999px。"
---

# 3D 堆叠金属支付卡包 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **金库深空** `#07090D` — 铺满视口的平整统一深黑曜石纯色舞台背景
- **底座碳黑** `#10141C` — 3D 卡堆下方集成的当前卡片工具底座表面
- **电光伏特** `#C8FF2E` — 主推前排卡片高光、当前索引点与高对比消费进度条
- **钛灰金属** `#1C222E` — 拉丝暗钛金属卡身与抬升态交互控件底色
- **阳极钴蓝** `#2563EB` — 虚拟 SaaS 卡主渐变基调与交互聚焦色
- **锻光琥珀** `#F59E0B` — 金库金属卡光泽与高额度使用率指示色
- **冰霜天青** `#38BDF8` — 卡片冻结态冰晶边光与雪花锁定徽章
- **纯净霜白** `#F8FAFC` — 主卡号数字、可用余额与高对比底座主文字
- **柔雾石墨** `#8B95A8` — 次级卡面元信息、额度标签与轻量键盘提示

## 字体排版
- **卡片等级标题、品牌徽标与主余额** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工具按钮、状态胶囊与辅助标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **浮雕卡号、有效期、CVV 窥视与等宽余额** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中纯色舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）；单卡包组件限宽 max-w-[460px] w-full；卡片保持 ISO 1.586:1 真实宽高比，上方露出 34px 可点击卡脊，正下方紧接 16px 内边距工具底座。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码矢量与 CSS 材质工艺：定制内联 SVG 金属 EMV 芯片、非接闪付波纹、双轨道几何发行方徽标、斜线防伪微纹与 Lucide 图标（Eye、EyeOff、Snowflake、Copy、Check、ChevronUp、ChevronDown、ShieldCheck、Volume2、VolumeX、Code2、SlidersHorizontal、X）。

## 形状与圆角
- 圆角规范：支付卡面 20px 配 1px 镜面内高光边，工具底座 20px，操作胶囊 12px，状态徽章与角落控制胶囊 9999px。（规范档位：`full`）

## 动效语言
- 真实 CSS 3D 透视（1200px）堆叠弹簧过渡（420ms cubic-bezier(0.22, 1, 0.36, 1)），沿 translateZ、translateY、scale 与 rotateX 将选中卡平滑切至最前排。
- 指针追踪 3D 微倾（最高 ±7deg rotateX/rotateY）与动态径向金属镜面眩光扫过当前前排主卡。
- 支持鼠标滚轮与键盘 ArrowUp/ArrowDown/ArrowLeft/ArrowRight 防抖切卡与弹簧吸附。
- 切换冻结卡片时以 300ms ease-out 展现毛玻璃冰霜层、斜向晶面高光与 #38BDF8 冰青边光。
- 完整适配 prefers-reduced-motion，关闭 3D 倾斜与眩光追踪，保持清晰无障碍的卡片切换。

## 品牌语气
高能工业金融奢感：黑曜碳纤、锐利电光伏特黄绿、拉丝金属光泽与精准等宽排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-stacked-payment-card-wallet · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
