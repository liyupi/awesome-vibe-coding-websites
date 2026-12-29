---
name: "个人财富与净资产追踪应用"
name_en: "Personal Wealth Net Worth Tracker App"
rounded: "full"
colors:
  obsidian_vault: "#080A0D"
  graphite_surface: "#11151C"
  elevated_carbon: "#181E28"
  slate_hairline: "#232B38"
  electric_volt: "#C8FF1A"
  signal_cyan: "#26E6FF"
  amber_yield: "#FFB547"
  coral_alert: "#FF5C6C"
  pure_chalk: "#F4F7FB"
  muted_steel: "#94A3B8"
typography:
  display_headings_and_hero_net_worth_balance: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_labels_card_titles_and_body_text: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_financial_amounts_percentages_fx_rates_and_tickers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "基于 4px 网格的紧凑金融科技节奏：移动端外边距 16px（桌面工作区 24px–32px），Bento 卡片间距 16px，卡片内边距 20px–24px，移动端固定底栏留白 68px（`<768px` 用 `pb-24`），主内容区最大宽度 `max-w-[1280px]`。"
radius: "主面板卡片与抽屉 16px（`rounded-2xl`），内部账户行与输入凹槽 12px（`rounded-xl`），币种胶囊、周期选择器与状态徽章 9999px（`rounded-full`）。"
---

# 个人财富与净资产追踪应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石金库** `#080A0D` — 主视口全幅深色背景画布
- **石墨表层** `#11151C` — 抬升指标卡片、图表容器、左侧导航栏与底部抽屉表层
- **浮雕炭灰** `#181E28` — 交互胶囊控件、列表行悬停背景与输入框凹槽
- **岩板细线** `#232B38` — 锐利 1px 结构边框、图表参考网格线与分割线
- **电光酸柠** `#C8FF1A` — 主强调色，用于净资产曲线、正向收益徽章、激活导航与主操作按钮
- **信号电青** `#26E6FF` — 第二电光强调色，用于多币种汇率胶囊、国债收益扇区与乐观预测曲线
- **琥珀收益** `#FFB547` — 第三强调色，用于实物资产配置扇区与复利本金构成条
- **珊瑚警示** `#FF5C6C` — 负债标识、支出扣减金额与保守情景下界标记
- **纯净粉白** `#F4F7FB` — 主高对比度标题、净资产核心数字与正文文案
- **沉静钢灰** `#94A3B8` — 次级说明文字、图表坐标轴刻度与等宽时间标签（在 #11151C 上满足 WCAG AA）

## 字体排版
- **展示标题与首屏净资产余额** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签、卡片标题与正文** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽财务金额、百分比与汇率** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：基于 4px 网格的紧凑金融科技节奏：移动端外边距 16px（桌面工作区 24px–32px），Bento 卡片间距 16px，卡片内边距 20px–24px，移动端固定底栏留白 68px（`<768px` 用 `pb-24`），主内容区最大宽度 `max-w-[1280px]`。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯代码绘制视觉且零外部图片 URL：高精度可划动 SVG 净资产面积图、多段交互式 SVG 资产配置环形图、多曲线 SVG 复利预测图、几何 [BRAND] 电压徽标 SVG 及 Lucide 图标。

## 形状与圆角
- 圆角规范：主面板卡片与抽屉 16px（`rounded-2xl`），内部账户行与输入凹槽 12px（`rounded-xl`），币种胶囊、周期选择器与状态徽章 9999px（`rounded-full`）。（规范档位：`full`）

## 动效语言
- 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑标签页淡入淡出与导航指示条滑动。
- 交互式 SVG 净资产十字准线随指针与触控实时追踪查值，零布局抖动。
- 资产配置环形图扇区悬停/点击径向微幅外浮（scale(1.03) 配柔和光晕）并联动高亮图例。
- 移动端（<768px）底部上滑抽屉与桌面端（>=768px）右侧滑入面板，240ms 弹性缓出。
- 可选 Web Audio API 合成轻柔机械阻尼音效，配顶栏静音开关；全面遵循 prefers-reduced-motion。

## 品牌语气
高能锐利、精准克制、沉稳且富有触感——像一件现代个人财富精密仪表，而非杂乱拥挤的交易终端。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/personal-wealth-net-worth-tracker-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
