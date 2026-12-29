---
name: "阶梯用量额度滑块结账组件"
name_en: "Usage Credit Tier Slider Checkout"
rounded: "full"
colors:
  studio_alabaster: "#F8FAFC"
  porcelain_card: "#FFFFFF"
  obsidian_slate: "#0F172A"
  cobalt_pulse: "#2563EB"
  mint_ledger: "#059669"
  emerald_wash: "#ECFDF5"
  mist_rail: "#F1F5F9"
  slate_muted: "#475569"
  hairline_silver: "#E2E8F0"
typography:
  display_ui_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  tabular_pricing_numerals_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口居中舞台（min-h-[100dvh] flex items-center justify-center p-4 sm:p-8），单张结账卡片约束在 max-w-[520px] w-full 真实组件比例，桌面端内边距 24px（390px 移动端 20px），核心分区纵向节奏 20px，右下角舞台控制胶囊距边缘 16px。"
radius: "外层结账卡片圆角 24px，内层费用明细托盘与阶梯档位芯片圆角 14px，主 CTA 按钮圆角 12px，周期切换器、节省徽章、滑块轨道与右下角控制胶囊采用全圆角（9999px）。"
---

# 阶梯用量额度滑块结账组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **棚拍雪白** `#F8FAFC` — 纯净均匀的全视口日光摄影棚画布底色，无纹理、无网格、无外围界面装饰
- **釉瓷白卡** `#FFFFFF` — 主结账卡片表面，搭配细线描边与柔和多层光学阴影
- **曜石深灰** `#0F172A` — 核心总价数字、主标题、滑块手柄核心与主结账 CTA 按钮填充色
- **钴蓝脉动** `#2563EB` — 滑块激活轨道渐变终点、当前激活档位边框、键盘焦点环与交互强调色
- **薄荷账本** `#059669` — 已解锁折扣徽章、节省金额高亮胶囊文字、滑块起始色及支付成功确认印章
- **翡翠柔雾** `#ECFDF5` — 当前激活阶梯折扣胶囊与已省金额提示背后的轻透底色
- **轻雾轨道** `#F1F5F9` — 未填充滑块凹槽、计费周期分段开关底槽与紧凑费用明细托盘底色
- **静谧岩灰** `#475569` — 辅助单价说明、阶梯门槛数值与账单明细标签（白色底面保持 >= 7:1 WCAG AA 对比度）
- **细银分隔** `#E2E8F0` — 利落的 1px 结构边框、账单分割线与右下角浮动胶囊描边

## 字体排版
- **展示与界面控件** — Plus Jakarta Sans（OFL），字重 500/600/700/800。请自托管字体文件。
- **等宽计费数字与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中舞台（min-h-[100dvh] flex items-center justify-center p-4 sm:p-8），单张结账卡片约束在 max-w-[520px] w-full 真实组件比例，桌面端内边距 24px（390px 移动端 20px），核心分区纵向节奏 20px，右下角舞台控制胶囊距边缘 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯代码矢量界面工艺——为 [BRAND] 绘制自定义内联 SVG 几何品牌徽标，搭配 lucide-react 1.5px 细腻线性图标与卡片顶部 2px 翡翠-钴蓝微光边缘高光，零外部位图或摄影图依赖。

## 形状与圆角
- 圆角规范：外层结账卡片圆角 24px，内层费用明细托盘与阶梯档位芯片圆角 14px，主 CTA 按钮圆角 12px，周期切换器、节省徽章、滑块轨道与右下角控制胶囊采用全圆角（9999px）。（规范档位：`full`）

## 动效语言
- 弹簧阻尼滑块手柄以 stiffness 420、damping 32 平滑滑行，指针按下时由 scale 1 微放至 1.08，拖动至距离任意阶梯阈值 2.5% 范围内时产生轻柔磁吸定位。
- 等宽数字滚动过渡以 180ms cubic-bezier(0.22, 1, 0.36, 1) 刷新总价与单价，配合 font-variant-numeric: tabular-nums 杜绝横向跳动。
- 当滑块跨越更高折扣档位门槛时，阶梯解锁徽章触发 260ms 微弹簧弹跳（scale 0.94 至 1.04 再回落至 1）与翡翠色柔光脉冲。
- 点击结账主按钮通过 AnimatePresence（240ms）流畅切入卡片内联回执确认态，并配合 SVG 路径描边动画绘出成功勾选印章。
- 开启 prefers-reduced-motion 时，所有弹簧动效均自动降级为干脆利落的即时状态切换。

## 品牌语气
清透、通亮、精准、可信赖的现代金融科技工艺感，兼具克制的触感反馈与零干扰信息层次。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/usage-credit-tier-slider-checkout · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
