---
name: "新年 SaaS 年付定价大促页"
name_en: "New Year SaaS Annual Pricing Campaign"
rounded: "none"
colors:
  obsidian_void: "#080A0E"
  carbon_slate: "#0F131B"
  elevated_graphite: "#161C27"
  champagne_volt: "#D9F96B"
  burnished_champagne_gold: "#E5C573"
  chalk_white: "#F4F6FA"
  cool_slate_steel: "#9CA6BA"
  signal_emerald: "#34D399"
  precision_hairline: "#222B3B"
typography:
  display_headlines_and_pricing_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_feature_lists_and_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_timers_roi_figures_voucher_codes_and_quote_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大容器宽度 1280px，移动端 20px / 桌面端 40px 侧边距，72px–96px 区块垂直节奏，24px–28px 卡片内边距，全局采用 1px 精密细线分隔。"
radius: "利落精密仪器几何圆角：主按钮、输入框与分段标签 8px；定价卡片、计算器控制台与弹窗 12px；仅紧凑状态胶囊与配额徽标使用 999px 全圆角。"
---

# 新年 SaaS 年付定价大促页 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石深黑** `#080A0E` — 主精密深色画布背景
- **碳岩灰面** `#0F131B` — 定价卡片、计算器控制台、对比表格与报价弹窗表层
- **抬升石墨** `#161C27` — 高亮点亮 Pro 卡片、激活分段控件与交互输入表面
- **香槟电光黄** `#D9F96B` — 标志性新年高信号强调色，用于主按钮、节省曲线、激活开关与核心金额读数（配深黑文字）
- **锻磨香槟金** `#E5C573` — 次级旗舰强调色，用于创始人终身通行证边框、锁价徽标与活动框架
- **粉笔纯白** `#F4F6FA` — 主展示标题、核心文案与锐利数字读数
- **冷岩板灰** `#9CA6BA` — 正文说明、方案副标题、图表坐标标签与规格说明（满足 WCAG AA 对比度）
- **信号翡翠绿** `#34D399` — 已解锁省钱徽章、包含功能勾选图标、优惠码生效态与 SLA 指标
- **精密细线** `#222B3B` — 利落 1px 结构卡片描边、矩阵分隔线与 SVG 图表网格线

## 字体排版
- **展示标题与定价大号数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文内容、功能清单与交互控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **倒计时数字、ROI 金额、优惠码与报价单号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大容器宽度 1280px，移动端 20px / 桌面端 40px 侧边距，72px–96px 区块垂直节奏，24px–28px 卡片内边距，全局采用 1px 精密细线分隔。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯代码绘制的金融与技术仪器级可视化：实时联动的首屏锁价遥测卡片与双曲线 SVG 支出对比图、可悬停交互的 12 周期累计成本与回本 SVG 图表、环形 SVG 工具整合就绪度仪表盘、几何棱镜品牌标志与利落 Lucide 图标——零库存照片或廉价霓虹光晕。

## 形状与圆角
- 圆角规范：利落精密仪器几何圆角：主按钮、输入框与分段标签 8px；定价卡片、计算器控制台与弹窗 12px；仅紧凑状态胶囊与配额徽标使用 999px 全圆角。（规范档位：`none`）

## 动效语言
- 滚动新年活动倒计时每 1000ms 更新一次，采用 tabular-nums 对齐与细微分隔符脉冲，零布局抖动。
- 团队席位滑块与 ROI 参数平滑插值更新年度节省金额、回本周数与 SVG 成本轨迹曲线（180ms cubic-bezier(0.22, 1, 0.36, 1)），伴随细腻 Web Audio 拨盘轻响。
- 计费周期分段开关在激活项下方丝滑滑移香槟电光黄高亮胶囊，同步即时重算四档方案价格。
- 功能解锁清单每次勾选时平滑动画驱动环形 SVG 整合就绪度圆环，并联动更新推荐方案徽标。
- 所有动效严格尊重 prefers-reduced-motion: reduce，无位移即时切换清晰状态。

## 品牌语气
锋利、透明、金融仪器级的技术专业感——以具体可验证数字为核心，零浮夸营销空话，沉稳笃定。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-saas-annual-pricing-campaign · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
