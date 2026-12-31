---
name: "口腔与隐形矫正诊所预约小程序"
name_en: "Dental & Aligner Clinic Booking Mini-App"
rounded: "full"
colors:
  warm_porcelain_paper: "#F7F4EE"
  frosted_alabaster_glass: "#FFFFFF"
  soft_linen_tray: "#EFEAE0"
  deep_pine_ink: "#162421"
  muted_sage_ink: "#526560"
  clinical_eucalyptus_teal: "#0E7C7B"
  mint_enamel_tint: "#D8F0EC"
  warm_apricot_coral: "#D96B43"
  sandstone_hairline: "#E2DBCE"
typography:
  editorial_display_view_titles: { family: "Fraunces", weights: [500, 600] }
  app_interface_labels_clinical_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  wear_timers_slot_times_tray_numbers_fee_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "三断点真响应式应用布局，零假手机框：移动端（<768px）16px 边距、16px 卡片间距、>=48px 触控热区与底部标签栏上方 88px 留白；平板端（768px-1199px）80px-220px 左侧导航轨配 24px 边距与双列卡片；桌面端（>=1200px）固定 252px 左侧导航栏加居中 max-w-6xl 工作区与 24px-28px Bento 网格间距。"
radius: "柔和建筑感圆角体系：主玻璃容器与底部抽屉 24px（rounded-3xl），Bento 卡片与医生面板 20px（rounded-2xl），时段按钮与输入框 14px（rounded-xl），筛选胶囊、状态点与进度轨 9999px（rounded-full）。"
---

# 口腔与隐形矫正诊所预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖瓷纸底** `#F7F4EE` — 铺满视口的主画布背景，带细腻柔和的建筑纸张暖意，取代刺眼的医疗惨白。
- **磨砂雪花玻璃** `#FFFFFF` — 主半透明毛玻璃卡片表面（78% 不透明度叠加 18px 背景模糊与顶部微高光）。
- **柔麻浅托** `#EFEAE0` — 内嵌分段控制器、未选时段胶囊、未高亮牙齿填充色与凹陷指标槽。
- **深松墨黑** `#162421` — 主衬线展示标题、正文文案与关键数值指标（WCAG AAA 级高对比度）。
- **静雾鼠尾草** `#526560` — 次级说明文字、医生职称资质、辅助提示与轻量图表坐标标签（WCAG AA 达标）。
- **临床桉叶青** `#0E7C7B` — 核心品牌强调色，用于牙弓釉质高亮区、每日矫治器佩戴进度环、选中时段与主按钮。
- **薄荷釉质浅晕** `#D8F0EC` — 选中焦点徽章、当前激活导航胶囊与已核验护理计划标识的柔光底色。
- **暖杏陶橙** `#D96B43` — 首屏护理中心与矫正视图第二强色调，标识换副倒计时、进餐暂停态、焦点圆点与福利节省。
- **砂岩细线** `#E2DBCE` — 磨砂玻璃卡片、排班分隔线与费用明细表行的 1px 利落结构描边。

## 字体排版
- **刊物感展示与视图主标题** — Fraunces（OFL），字重 500/600。请自托管字体文件。
- **应用界面、标签与临床正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **佩戴计时器、预约时段、副数编号与费用读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：三断点真响应式应用布局，零假手机框：移动端（<768px）16px 边距、16px 卡片间距、>=48px 触控热区与底部标签栏上方 88px 留白；平板端（768px-1199px）80px-220px 左侧导航轨配 24px 边距与双列卡片；桌面端（>=1200px）固定 252px 左侧导航栏加居中 max-w-6xl 工作区与 24px-28px Bento 网格间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 锐利代码绘制 SVG 解剖级临床图形配合 Lucide 图标，无外部位图照片：核心为精细 16+16 上下颌双牙弓解剖 SVG 交互图（瓷釉渐变、牙龈缘轮廓、半透明牙套扫光与可点击牙区），辅以佩戴环、7 日柱图、费用占比条与 3 枚定制中世纪几何风格专科医生徽章插画。

## 形状与圆角
- 圆角规范：柔和建筑感圆角体系：主玻璃容器与底部抽屉 24px（rounded-3xl），Bento 卡片与医生面板 20px（rounded-2xl），时段按钮与输入框 14px（rounded-xl），筛选胶囊、状态点与进度轨 9999px（rounded-full）。（规范档位：`full`）

## 动效语言
- 解剖牙弓切换：点选牙区或护理焦点胶囊时，SVG 牙齿填充透明度、釉质柔光与引导弧以 260ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡。
- 每日佩戴进度环：佩戴时长变化或在佩戴中（#0E7C7B）与进餐暂停（#D96B43）间切换时，stroke-dashoffset 以 450ms ease-out 顺滑过渡并伴随柔和呼吸点。
- 视图切换与抽屉：# /、#/book、#/aligner、#/fees 切换呈现 180ms translateY(6px) 与淡入（内容默认可见）；移动端预约抽屉以 280ms 弹簧缓动上滑。
- 触感按压回弹：时段胶囊、焦点标签与清单复选行按下轻缩至 0.98，悬停呈清晰描边与浅晕浮起。
- 减弱动效兼容：全部呼吸脉冲、圆环扫动与抽屉滑入均遵循 @media (prefers-reduced-motion: reduce)，自动降级为清晰静态切换。

## 品牌语气
沉静、令人安心、临床级严谨、透明且富有触感——呈现北欧建筑感康养诊所的松弛格调，而非冰冷杂乱的医院门户。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/dental-orthodontic-clinic-book-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
