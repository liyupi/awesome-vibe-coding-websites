---
name: "移动端触感小费与AA账单小票卡"
name_en: "Mobile Smart Tip Split Calculator Card"
rounded: "full"
colors:
  warm_alabaster: "#F7F4EE"
  cotton_paper: "#FFFDF9"
  rag_receipt_cream: "#F6F1E6"
  warm_bone_hairline: "#E4DCCE"
  espresso_ink: "#1F1A16"
  burnt_terracotta: "#C4572B"
  olive_sage: "#3D6B52"
  muted_stone: "#70655B"
typography:
  bistro_header_wordmark_editorial_accent: { family: "Newsreader Variable", weights: [500, 600] }
  controls_tip_pills_stepper_labels_cta_button: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  bill_input_receipt_line_items_check_tag_rolling_per_person_odometer: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
spacing: "全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。独立组件宽度 w-full max-w-[392px]，采用克制紧凑的纵向节奏，整体卡片高度控制在约 620px–660px，确保底部锯齿小票边缘与复制按钮在 1440x900 桌面端与 390x844 移动端均完整呈现且留有充裕呼吸空间。"
radius: "上部计算器卡片顶部 24px 圆角（rounded-t-[24px]），经由两侧半圆纸票缺口自然衔接底部 SVG 锯齿边缘；账单输入槽 16px（rounded-[16px]），小费胶囊轨道 14px（rounded-[14px]），单枚小费胶囊 11px（rounded-[11px]），人数步进按钮全圆（9999px），复制主按钮 14px（rounded-[14px]），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端触感小费与AA账单小票卡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏** `#F7F4EE` — 纯净零装饰陈列画布背景，提供柔和日光般的温润纸感氛围
- **纯棉纸白** `#FFFDF9` — 主触感计算器卡片机身表面
- **粗棉小票米** `#F6F1E6` — 内凹小费轨道、金额输入槽与动态锯齿小票纸条的细微对比底色
- **暖骨细描边** `#E4DCCE` — 1px 触感分隔线、虚线撕裂齿孔与内凹胶囊边框
- **浓缩意式墨** `#1F1A16` — 主文字墨色、激活小费胶囊背景、人均滚动数字与底部主 CTA 表面
- **窑烧赤陶橙** `#C4572B` — 聚焦输入框描边环、服务小费礼仪微标与柔和强调图标色
- **橄榄鼠尾草** `#3D6B52` — 复制成功轻提示徽章与向上取整激活状态圆点
- **暖石哑灰** `#70655B` — 小票次级行标签、桌号编码与辅助说明文字

## 字体排版
- **餐厅顶部衬线店名与编辑感点缀** — Newsreader Variable（OFL），字重 500/600。请自托管字体文件。
- **控件、小费胶囊、步进器标签与主按钮** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **账单输入、小票明细行、单号标签与人均滚动里程表数字** — JetBrains Mono Variable（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。独立组件宽度 w-full max-w-[392px]，采用克制紧凑的纵向节奏，整体卡片高度控制在约 620px–660px，确保底部锯齿小票边缘与复制按钮在 1440x900 桌面端与 390x844 移动端均完整呈现且留有充裕呼吸空间。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的棉纸文具触感美学：细腻的 CSS 纸面色调层次、沿虚线撕裂线排布的左右半圆纸票缺口、带一致暖投影滤镜的锐利内联 SVG 锯齿底边、Lucide React 图标，零外部图片与外部链接。

## 形状与圆角
- 圆角规范：上部计算器卡片顶部 24px 圆角（rounded-t-[24px]），经由两侧半圆纸票缺口自然衔接底部 SVG 锯齿边缘；账单输入槽 16px（rounded-[16px]），小费胶囊轨道 14px（rounded-[14px]），单枚小费胶囊 11px（rounded-[11px]），人数步进按钮全圆（9999px），复制主按钮 14px（rounded-[14px]），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 由共享布局 Motion 弹簧（stiffness 500、damping 36、mass 0.72）驱动浓缩意式墨（#1F1A16）选中胶囊在 10% / 15% / 18% / 22% / 自定义之间顺滑滑移，并伴随干脆的按压缩放阻尼（0.97）
- 人均金额采用逐位纵向数字滚轮里程表（stiffness 420、damping 32），每位变动数字以 tabular-nums 对齐顺滑上下翻滚，零布局抖动
- 锯齿棉纸小票区域在账单、小费或人数变更时以轻微纵向微沉弹簧（y: -2px -> 0px）与变更明细行微弱透明度脉冲响应，同时始终保持底部锯齿边锐利清晰
- 用餐人数步进按钮在按压时呈现触感回缩（scale 0.92），带动中央人数标签轻弹并实时驱动人均数字滚轮更新
- 点击「复制分账明细」后，按钮图标平滑切换为勾选标记，并从底部弹起紧凑的橄榄鼠尾草（#3D6B52）确认轻提示（「分账明细已复制」），2.4s 后自动轻柔收起
- 全部弹簧动画与数字滚动严格遵循 prefers-reduced-motion，在减弱动效偏好下退化为 100ms 干脆交叉淡入淡出且无纵向滚轮位移

## 品牌语气
温润棉纸手作质感、触感餐饮极简主义、克制编排与清晰精准的等宽数字可读性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-smart-tip-split-calculator-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
