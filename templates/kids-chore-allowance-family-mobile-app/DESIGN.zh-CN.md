---
name: "儿童家务打卡与零花钱罐家庭应用"
name_en: "Kids Chore Allowance Family Mobile App"
rounded: "none"
colors:
  sunny_cream_canvas: "#FFFBF2"
  warm_buttercream_stage: "#F6EFE0"
  crisp_chalk_card: "#FFFFFF"
  honey_sand_hairline: "#E6DAC4"
  deep_cocoa_ink: "#1F2430"
  slate_pebble_muted: "#5C6475"
  joyful_cobalt: "#2563EB"
  cobalt_mist_tint: "#E4EEFF"
  tangy_coral: "#F05A3E"
  coral_peach_tint: "#FFE9E3"
  fresh_mint_leaf: "#15996D"
  mint_dew_tint: "#DFF6EC"
  marigold_coin_gold: "#F4B41A"
typography:
  chunky_friendly_display_headings_jar_titles_and_greeting: { family: "Fredoka", weights: [500, 600, 700] }
  warm_humanist_chore_labels_buttons_and_parent_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  allowance_dollar_amounts_jar_totals_and_split_percentages: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "双形态移动应用布局：移动端（<=640px，按 390x844 校验）为全屏贴边原生外壳（w-full min-h-[100dvh]，左右 16px 留白，零外框，零横向溢出，底部大触控导航栏上方预留 86px 安全净空）；桌面端（>=641px，按 1440x900 校验）采用居中工作室构图，将 396x812px（max-h-[calc(100vh-48px)]）中性建筑感移动展示框与 340px 场景控制侧栏以 40px 间距并置。"
radius: "桌面端中性展示外框 32px（移动端 <=640px 为 0px 全贴边），粗朗家务与硬币罐卡片 24px，内嵌色调标签 18px，胶囊按钮、模式开关与金币角标 9999px。"
---

# 儿童家务打卡与零花钱罐家庭应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晴暖奶油画布** `#FFFBF2` — 移动应用主暖色背景与核心视口底色
- **暖黄油舞台底** `#F6EFE0` — 桌面端展示舞台背景与浅色调分区底纹
- **纯净粉白卡片** `#FFFFFF` — 浮起家务卡片、心愿目标卡与上滑抽屉表面
- **蜂蜜沙细边线** `#E6DAC4` — 柔和触感卡片描边、分隔线与中性桌面展示框边线
- **深可可墨字** `#1F2430` — 粗朗高对比 WCAG AAA 级大标题、家务名称与罐内金额
- **鹅卵石暖灰字** `#5C6475` — 辅助提示、家务时段标签与分账规则说明
- **欢快钴蓝** `#2563EB` — 主视觉强调色：储蓄罐液面、底部激活胶囊与核心主按钮
- **钴蓝雾底** `#E4EEFF` — 储蓄罐色调容器与选中筛选胶囊底色
- **活力珊瑚橙** `#F05A3E` — 次视觉强调色：消费罐液面、家长审核角标与连续打卡火花
- **珊瑚桃底** `#FFE9E3` — 消费罐色调容器与待家长审核提示横幅
- **清新薄荷绿** `#15996D` — 第三视觉强调色：分享罐液面、已通过家务对勾与目标进度
- **薄荷露底** `#DFF6EC` — 分享罐色调容器与已完成家务卡片底色
- **万寿菊金币黄** `#F4B41A` — 动态 SVG 硬币、家务奖励标签与星芒庆祝闪片

## 字体排版
- **粗朗圆润展示标题、硬币罐名与问候语** — Fredoka（OFL），字重 500/600/700。请自托管字体文件。
- **暖系人文家务标签、按钮与家长控件** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **零花钱金额、罐内总额与分账百分比** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：双形态移动应用布局：移动端（<=640px，按 390x844 校验）为全屏贴边原生外壳（w-full min-h-[100dvh]，左右 16px 留白，零外框，零横向溢出，底部大触控导航栏上方预留 86px 安全净空）；桌面端（>=641px，按 1440x900 校验）采用居中工作室构图，将 396x812px（max-h-[calc(100vh-48px)]）中性建筑感移动展示框与 340px 场景控制侧栏以 40px 间距并置。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：全部视觉均在 JarArt.tsx 中以纯代码 SVG 绘制：微笑橡果硬币徽章、2 枚可爱兄妹头像、3 只带叠层金币与柔和波纹的半透明玻璃硬币罐、星芒爆发粒子、6 枚趣味家务贴纸与 4 幅心愿单物品插画。零外部图片与图库照片。

## 形状与圆角
- 圆角规范：桌面端中性展示外框 32px（移动端 <=640px 为 0px 全贴边），粗朗家务与硬币罐卡片 24px，内嵌色调标签 18px，胶囊按钮、模式开关与金币角标 9999px。（规范档位：`none`）

## 动效语言
- 家务完成勾选按钮周围呈现欢快 SVG 星芒径向爆发（360ms cubic-bezier(0.22, 1, 0.36, 1)）。
- 家务获批或发薪日触发时，硬币以错落弹簧坠落动效（420ms）弹跳落入消费、储蓄与分享三只 SVG 硬币罐。
- 儿童视图/家长审核切换与心愿进度条采用 220ms 顺滑胶囊滑移；在 prefers-reduced-motion 下优雅降级为静态。

## 品牌语气
阳光、鼓励感、暖系人文且富有趣味触感——对小读者清晰好认，对家长而言井然有序、值得信赖。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kids-chore-allowance-family-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
