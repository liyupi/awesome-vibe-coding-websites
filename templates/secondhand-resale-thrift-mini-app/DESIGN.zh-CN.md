---
name: "精选二手中古好物交易小程序"
name_en: "Secondhand Resale Thrift Mini-App"
rounded: "full"
colors:
  archival_paper_linen: "#F6F2EA"
  pressed_cotton_card: "#FCFBF7"
  warm_parchment_field: "#EDE6D8"
  archival_espresso_ink: "#1E1A16"
  muted_sepia_slate: "#665E54"
  terracotta_drop_rust: "#B84A2E"
  verified_pine_seal: "#1F5E4B"
  brass_tag_ochre: "#B88224"
typography:
  brand_masthead_editorial_screen_titles_lot_names_and_payout_receipt_totals: { family: "Playfair Display", weights: [500, 600, 700] }
  filter_pills_provenance_descriptions_inspection_notes_and_form_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  lot_numbers_rl_01_condition_grades_a_a_b_price_offers_and_payout_percentages: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 视口内遵循利落的 4px 编辑栅格韵律：16px 左右边距、14px 卡片纵向间距、14px 卡片内边距、1px 细线分隔（#1E1A16 10% 不透明度），且每个筛选胶囊、收藏心形图标、发起议价按钮、放大镜热区与底部标签均满足 >=44px 触控热区。桌面端（>640px）保留 40px 舒展视口留白，居中并排呈现 410px 编辑总览侧栏与 390px 极简移动视口壳层，间距 52px。"
radius: "精选拍品卡与鉴定档案 16px，内嵌器物画框与快捷出价胶囊 10px，成色分级徽章与分类标签全胶囊 9999px，发起议价底部抽屉顶部圆角 24px，桌面建筑感移动视口展示壳层外圆角 34px。"
---

# 精选二手中古好物交易小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **典藏棉麻纸** `#F6F2EA` — 移动端应用画布内的暖纸编辑风主底色
- **压纹纯棉白** `#FCFBF7` — 悬浮精选拍品卡、鉴定档案、收益回执与议价底部抽屉底色
- **暖羊皮纸框** `#EDE6D8` — 桌面端展示背景画布、SVG 器物裱框底衬与细腻分割底色
- **典藏浓咖墨** `#1E1A16` — Playfair Display 主标题、标价数字、激活胶囊与高对比正文墨色
- **柔和棕灰** `#665E54` — 次级来源说明、原价划线数字与未激活标签文字
- **陶土上新锈** `#B84A2E` — 发起议价主按钮、实时出价滑块轨道、激活筛选指示与紧迫标签
- **松绿验真章** `#1F5E4B` — 真伪鉴定通过徽章、近全新 A+ 成色胶囊与卖家净收益高亮色
- **黄铜标签赭** `#B88224` — 复古包浆 B+ 徽章、卖家实时还价提醒与典藏拍品编号点缀色

## 字体排版
- **品牌刊头、编辑视图标题、拍品名称与收益回执总计** — Playfair Display（OFL），字重 500/600/700。请自托管字体文件。
- **筛选胶囊、来源描述、鉴定明细与表单控件** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **拍品编号（#RL-01）、成色等级（A+/A/B+）、议价金额与分成比例** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循利落的 4px 编辑栅格韵律：16px 左右边距、14px 卡片纵向间距、14px 卡片内边距、1px 细线分隔（#1E1A16 10% 不透明度），且每个筛选胶囊、收藏心形图标、发起议价按钮、放大镜热区与底部标签均满足 >=44px 触控热区。桌面端（>640px）保留 40px 舒展视口留白，居中并排呈现 410px 编辑总览侧栏与 390px 极简移动视口壳层，间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的编辑风 SVG 矢量插画与 Lucide 图标，零外部图片抓取。包含为 [BRAND] 定制的极简双环交扣典藏字标、6 幅裱于暖羊皮纸卡衬上的多层静物编辑 SVG 插画（素良光学 M-35 旁轴胶片相机配银色镜头筒与荔枝纹饰皮、维尔工作室双排扣驼色羊毛风衣、驹木褶皱乳白玻璃台灯、布拉姆植鞣马鞍皮周末旅行袋、潮陶哑光粗陶茶壶、诺登拉丝钢野战计时腕表）、交互式圆形 SVG 鉴定师验真印章，以及齿孔边 SVG 寄售收益回执单。

## 形状与圆角
- 圆角规范：精选拍品卡与鉴定档案 16px，内嵌器物画框与快捷出价胶囊 10px，成色分级徽章与分类标签全胶囊 9999px，发起议价底部抽屉顶部圆角 24px，桌面建筑感移动视口展示壳层外圆角 34px。（规范档位：`full`）

## 动效语言
- 按品类或成色等级筛选精选上新时，激活墨色下划线在 200ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑滑移，可见卡片流畅过渡。
- 打开「发起议价」底部抽屉时，面板伴随暖色半透明遮罩在 240ms cubic-bezier(0.16, 1, 0.3, 1) 内向上滑出；拖动出价滑块时，卖家成交概率进度条实时联动。
- 提交出价后播放利落的 180ms 状态过渡，从「发送中」切换为「卖家还价」或「出价已接受」徽章。
- 点击真伪鉴定 SVG 上的编号放大镜热区时，对应核验详情卡在 180ms 内平滑展开。
- 所有过渡动效与印章淡入效果均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
温暖典藏纸质、克制编辑质感、触感印刷图录格调，透明可靠且具收藏氛围。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/secondhand-resale-thrift-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
