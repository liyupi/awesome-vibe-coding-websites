---
name: "复古理发与造型预约小程序"
name_en: "Barber Grooming Chair Booking Mini App"
rounded: "none"
colors:
  espresso_charcoal_void: "#14110F"
  smoked_walnut_canvas: "#1F1A17"
  roasted_espresso_card: "#2B231E"
  aged_brass_hairline: "#44372E"
  warm_paper_ticket: "#F5EFE4"
  warm_paper_recessed: "#E8DEC9"
  cognac_saddle_leather: "#C67B43"
  burnished_amber_gold: "#E3A765"
  forest_sage_live: "#4EA274"
  bone_ivory_ink: "#F4EDE2"
  warm_ash_muted: "#B0A292"
  espresso_ticket_ink: "#1B1410"
typography:
  editorial_serif_masthead_barber_names_and_ticket_headers: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  service_menus_tactile_controls_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  chair_numbers_prices_durations_and_time_slots: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "双形态移动小程序布局：移动端（<=640px，按 390x844 校验）为全屏贴边原生应用外壳（w-full min-h-[100dvh]，左右 16px 内边距，零外边框，零横向溢出，底部固定导航栏上方预留 84px 安全留白）；桌面端（>=641px，按 1440x900 校验）采用居中工作室双栏构图，将 396x812px（max-h-[calc(100vh-48px)]）中性建筑感移动展示视口与 340px 场景控制侧栏以 40px 间距并置。"
radius: "桌面端中性展示外框 32px（移动端 <=640px 为 0px 全贴边），服务与理发师卡片 18px，暖纸票据缺口与时段格 14px，筛选胶囊与状态徽标 9999px。"
---

# 复古理发与造型预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **浓缩炭黑** `#14110F` — 桌面端工作室舞台背景与深色移动框外围底色
- **烟熏胡桃底色** `#1F1A17` — 移动应用主画布表面与理发师作品页底色
- **烘焙意式卡片** `#2B231E` — 服务菜单卡片、理发师卡片与可选时段单元格表面
- **做旧黄铜细线** `#44372E` — 1px 建筑感卡片描边、分割线与中性展示框边线
- **暖纸票据底** `#F5EFE4` — 高对比触感暖纸预约提醒票据与集章积分卡主表面
- **暖纸凹槽底** `#E8DEC9` — 副券底条、穿孔虚线衬底与未盖章凹槽背景
- **干邑鞍革棕** `#C67B43` — 主视觉强调色：已选服务标签、底部当前导航高亮、核心预约主按钮与集章火漆印
- **抛光琥珀金** `#E3A765` — 次视觉强调色：组合省钱徽标、星级评分与编辑风衬线装饰
- **森林鼠尾草绿** `#4EA274` — 实时空闲椅位呼吸指示点与已确认预约状态胶囊
- **象牙骨白墨色** `#F4EDE2` — 深咖表面上的高对比主标题与核心文字
- **暖灰炭褐文字** `#B0A292` — 服务说明、时长标签与椅位辅助信息
- **意式票据深墨** `#1B1410` — 暖纸票据与集章卡上的 WCAG AAA 级锐利深色文字

## 字体排版
- **编辑衬线抬头、理发师姓名与票据标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **服务菜单、触感控件与正文文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **椅位编号、价格、时长与预约时段** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：双形态移动小程序布局：移动端（<=640px，按 390x844 校验）为全屏贴边原生应用外壳（w-full min-h-[100dvh]，左右 16px 内边距，零外边框，零横向溢出，底部固定导航栏上方预留 84px 安全留白）；桌面端（>=641px，按 1440x900 校验）采用居中工作室双栏构图，将 396x812px（max-h-[calc(100vh-48px)]）中性建筑感移动展示视口与 340px 场景控制侧栏以 40px 间距并置。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：全部视觉元素均在 GroomingArt.tsx 中以纯代码 SVG 绘制：交叉剃刀与桤木叶徽章、4 枚暗调明暗版画风主理理发师肖像徽章、3 幅发型/胡须几何轮廓图、穿孔暖纸核销码与浮雕集章火漆印。零外部图片与图库照片。

## 形状与圆角
- 圆角规范：桌面端中性展示外框 32px（移动端 <=640px 为 0px 全贴边），服务与理发师卡片 18px，暖纸票据缺口与时段格 14px，筛选胶囊与状态徽标 9999px。（规范档位：`none`）

## 动效语言
- 底部标签切换、服务组合汇总条升起与底部预约确认抽屉弹出采用触感弹簧缓动（220ms cubic-bezier(0.22, 1, 0.36, 1)）。
- 空闲理发椅位圆点呈现柔和呼吸脉冲（2.4s 平缓透明度光环）；在 prefers-reduced-motion 下优雅降级为静态。
- 新增集章时呈现物理火漆盖章按压回弹（260ms 内 scale 1.18 -> 0.96 -> 1.0）。

## 品牌语气
克制、温润、手作传承理容美学——从容的编辑衬线质感与利落的现代预约精度相融合。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/barber-grooming-chair-booking-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
