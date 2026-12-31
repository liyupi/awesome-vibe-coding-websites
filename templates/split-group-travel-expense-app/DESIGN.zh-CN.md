---
name: "多币种旅行 AA 记账与最简结算应用"
name_en: "Split Group Travel Expense App"
rounded: "full"
colors:
  warm_paper_cloud: "#F6F7FB"
  boarding_ticket_white: "#FFFFFF"
  soft_ticket_tint: "#EEF2F9"
  electric_travel_cobalt: "#2563EB"
  vibrant_mint_emerald: "#10B981"
  warm_tangerine_pop: "#F97316"
  berry_violet: "#7C3AED"
  sunny_marigold: "#EAB308"
  rose_coral: "#F43F5E"
  deep_ink_slate: "#0F172A"
  passport_slate: "#52607A"
typography:
  playful_geometric_display_view_titles: { family: "Outfit", weights: [500, 600, 700] }
  primary_ui_copy_labels_cards: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_currency_figures_fx_rates_split_math: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "以 4px 为基准节拍。移动端水平内边距 16px，底部预留 96px 避让固定底部导航栏；桌面端工作区在流式 max-w-[1440px] 容器内采用 28px–32px 内边距、20px–24px 网格间距与 20px 卡片内边距。"
radius: "主旅程票据卡、结算流向图卡与移动端底部抽屉为 24px (rounded-3xl)；账单明细行、结算卡与图表面板为 18px (rounded-2xl)；币种切换器、筛选胶囊、旅伴标签与触感按钮为 9999px (rounded-full)。"
---

# 多币种旅行 AA 记账与最简结算应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸云白** `#F6F7FB` — 阳光明亮浅色视口底布，为浮雕触感卡片留出清爽呼吸空间
- **登机牌纯白** `#FFFFFF` — 主浮起卡片表面、底部抽屉与纸质小票预览面，配清晰 #E2E8F0 边框与轻盈触感底部阴影
- **柔和票据灰蓝** `#EEF2F9` — 次级胶囊托盘、分段切换轨道、未激活筛选标签及输入框底槽
- **电光旅途钴蓝** `#2563EB` — 核心首屏品牌强调色，用于激活导航胶囊、旅程票据顶带、交通分类与立体主操作按钮（按压底沿 #1D4ED8）
- **鲜活薄荷翡翠** `#10B981` — 第二首屏强调色，用于应收正余额、收款方节点、转账精简省步徽章与已结清勾选反馈
- **暖橘活力橙** `#F97316` — 俏皮活力强调色，用于应付负余额、餐饮分类扇区、快捷分摊标签与高亮转账流向箭头
- **浆果紫罗兰** `#7C3AED` — 住宿分类主题色与旅伴头像徽章色
- **晴日金盏黄** `#EAB308` — 玩乐体验分类主题色与票据打孔微点缀
- **玫瑰珊瑚红** `#F43F5E` — 购物分类主题色、超额校验警示与删除确认操作
- **深墨板岩** `#0F172A` — 核心高对比标题、账单名与等宽金额数字（白底满足 WCAG AAA 对比度）
- **护照石板灰** `#52607A` — 次级标签、原币换算副金额、图表坐标轴文案及辅助信息（满足 WCAG AA 对比度）

## 字体排版
- **俏皮几何展示标题与页面大标** — Outfit（OFL），字重 500/600/700。请自托管字体文件。
- **核心界面正文、标签与卡片文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽货币金额、汇率与分摊演算数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：以 4px 为基准节拍。移动端水平内边距 16px，底部预留 96px 避让固定底部导航栏；桌面端工作区在流式 max-w-[1440px] 容器内采用 28px–32px 内边距、20px–24px 网格间距与 20px 卡片内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制触感矢量图形：定制分割票据几何 [BRAND] 标志、多色几何旅伴徽章头像、交互式 SVG 最简转账网络流向图、交互式 SVG 分类环形图、零基线 SVG 旅伴支出对比柱状图、打孔登机牌风格结算小票及清晰 Lucide 图标。零外部位图照片或 CDN 资源。

## 形状与圆角
- 圆角规范：主旅程票据卡、结算流向图卡与移动端底部抽屉为 24px (rounded-3xl)；账单明细行、结算卡与图表面板为 18px (rounded-2xl)；币种切换器、筛选胶囊、旅伴标签与触感按钮为 9999px (rounded-full)。（规范档位：`full`）

## 动效语言
- 主按钮、分类胶囊与「标记结清」开关均具备俏皮物理按压回弹（translateY(2px) 伴随 3D 底沿压缩，140ms cubic-bezier(0.22, 1, 0.36, 1)）。
- 悬停或轻触 SVG 分类环形图扇区及联动图例行时，对应扇区平滑弹簧外扩高亮（scale 1.04 伴随柔和阴影）。
- SVG 最简转账贝塞尔流向缎带呈现细腻流动虚线脉冲，在 prefers-reduced-motion: reduce 下优雅静止。
- 新增/编辑账单抽屉及旅伴/汇率面板在移动端流畅上滑（260ms），桌面端柔滑淡入为居中触感弹窗。

## 品牌语气
明快、富有触感、清脆、轻盈且账目透明——如同一张精致印制的旅行登机牌与精密便携金融小工具的结合体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/split-group-travel-expense-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
