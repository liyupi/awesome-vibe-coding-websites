---
name: "刊物暖纸双月日期区间选择器"
name_en: "Editorial Warm-Paper Date Range Picker"
rounded: "full"
colors:
  warm_archival_linen: "#F7F4EE"
  porcelain_cotton_card: "#FFFDF9"
  warm_stone_hairline: "#E6DFD3"
  deep_espresso_ink: "#1F1B18"
  muted_umber_stone: "#786E62"
  burnt_terracotta_accent: "#B44C2E"
  warm_apricot_ribbon: "#F3E2D4"
  soft_sand_hover_ribbon: "#F7ECE2"
  forest_moss_secondary: "#2D5A43"
  espresso_study_dark: "#171412"
typography:
  dual_month_editorial_headings_selected_range_dates: { family: "Fraunces", weights: [400, 500, 600] }
  stay_pill_labels_preset_chips_calendar_day_cells_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  tabular_night_counters_day_grid_numerals_keycaps_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 100dvh 居中 Flexbox 舞台，在 #F7F4EE 画布正中央陈列唯一一张双月日历卡片，四周保留充裕留白。1440x900 桌面端宽 720px、内边距 24px，含 64px 动态入住胶囊头、42px 快捷预设带、双 7 列 304px 月份网格（28px 间距 + 1px 细线）与 42px 底部摘要栏；390x844 移动端宽 calc(100vw - 24px) 单月舒适排布且 0px 横向溢出；右下角角标内收 16px（bottom-4 right-4）。"
radius: "24px 暖纸外卡片圆角，9999px 正圆 38px 起止日期圆章与连带圆角端帽，16px 动态入住/退房胶囊槽配 12px 滑动聚焦胶囊，9999px 快捷预设与右下角角标胶囊，18px 控制浮层，代码抽屉左侧 16px 圆角。"
---

# 刊物暖纸双月日期区间选择器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调档案亚麻** `#F7F4EE` — 全视口 100dvh 均一摄影棚暖纸背景画布，提供舒缓呼吸留白
- **瓷白棉纸卡片** `#FFFDF9` — 居中悬浮的双月日历卡片主体表面，兼具细腻纸张温润质感
- **暖石纤细描边** `#E6DFD3` — 1px 精密卡片外框、双月中间分隔线与轻盈胶囊边框
- **深浓缩咖啡墨** `#1F1B18` — Fraunces 衬线月份标题、激活日期数字与高对比胶囊正文（对比度 >14:1）
- **哑光赭石灰** `#786E62` — 星期栏标题、卡片眉标与未激活预设文案（对比度 >4.8:1，满足 WCAG AA）
- **焦土赤陶主色** `#B44C2E` — 核心刊物点缀色（[ACCENT_HEX]），用于起止日期圆章、聚焦胶囊边框与晚数徽章
- **暖杏仁区间连带** `#F3E2D4` — 无缝连接已选起始与结束日期的通栏高亮色带
- **柔沙悬停预览带** `#F7ECE2` — 选定起始日后随光标滑动实时铺展的悬停区间预览连带
- **森苔绿辅助墨色** `#2D5A43` — 可预订微指示点、备选点缀墨色与「已复制」状态反馈
- **浓缩书房深色** `#171412` — 控制面板可选的暗调刊物纸张主题，搭配 #211D1A 卡片与 #F4EFE7 暖奶油墨字

## 字体排版
- **双月刊物月份标题与已选区间日期** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **入住胶囊标签、预设芯片、日历日期与控件文案** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽晚数统计、日期格数字、快捷键徽标与 TSX 代码视图** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中 Flexbox 舞台，在 #F7F4EE 画布正中央陈列唯一一张双月日历卡片，四周保留充裕留白。1440x900 桌面端宽 720px、内边距 24px，含 64px 动态入住胶囊头、42px 快捷预设带、双 7 列 304px 月份网格（28px 间距 + 1px 细线）与 42px 底部摘要栏；390x844 移动端宽 calc(100vw - 24px) 单月舒适排布且 0px 横向溢出；右下角角标内收 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码工艺绘制的档案暖纸质感、精细分隔线、无缝 CSS 日历区间连带几何形态、微缩可用状态点与 Lucide 图标（零照片、零位图或外部素材）。

## 形状与圆角
- 圆角规范：24px 暖纸外卡片圆角，9999px 正圆 38px 起止日期圆章与连带圆角端帽，16px 动态入住/退房胶囊槽配 12px 滑动聚焦胶囊，9999px 快捷预设与右下角角标胶囊，18px 控制浮层，代码抽屉左侧 16px 圆角。（规范档位：`full`）

## 动效语言
- 动态入住/退房胶囊头：点击槽位或落定起止日时，高亮纸面胶囊以 220ms cubic-bezier(0.22, 1, 0.36, 1) 丝滑滑动于 [CHECKIN_LABEL] 与 [CHECKOUT_LABEL] 之间，晚数徽章同步淡入切换。
- 流畅悬停区间高亮连带：点选起始日后，指针移动实时在中间格铺展柔沙预览连带（#F7ECE2），悬停格显现虚线赤陶圆环并在 [CHECKOUT_LABEL] 槽位斜体预览。
- 触感日期格微阻尼：悬停未选日期呈现 36px 暖石柔晕（#EFE8DC），点击以 0.94 -> 1.0 微弹性落入焦土赤陶（#B44C2E）圆章。
- 清爽翻月过渡：前后翻月按钮或「下个月」预设触发 180ms 柔和横向淡入位移动效。
- 右下角控制浮层与代码抽屉分别以 180ms-220ms 顺滑展开，按 Escape 或点击遮罩关闭；prefers-reduced-motion 下降级为利落直接切换。

## 品牌语气
温润、刊物排版感、档案文具般的克制质感——清朗衬线月份标题、温润亚麻纸底、深浓缩咖啡墨色与焦土赤陶点缀。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-date-range-calendar-picker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
