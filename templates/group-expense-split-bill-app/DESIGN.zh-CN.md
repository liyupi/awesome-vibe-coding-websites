---
name: "群组费用分账 App"
name_en: "Group Expense Split Bill App"
colors:
  mist_canvas: "#F6F7F9"
  card_pure: "#FFFFFF"
  ink_slate: "#0F172A"
  muted_slate: "#64748B"
  owed_emerald: "#059669"
  owe_coral: "#E11D48"
  brand_teal: "#0F766E"
typography:
  navigation_expense_titles_group_cards_sheets: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  exact_currency_amounts_48_50_percentages_net_totals: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "真正的无边框移动优先 PWA，在 390x844 屏幕铺满全宽，在 1440x900 桌面端以 max-w-[440px] 整洁居中（绝不画假 iPhone 边框或刘海），搭配舒适的 64px 底部导航栏与 >= 44px 触控热区。"
radius: "14px 顺滑移动卡片，全圆角胶囊分类标签与悬浮记账按钮。"
---

# 群组费用分账 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **薄雾画布灰** `#F6F7F9` — 清爽的日光移动 PWA 画布底色
- **卡片纯白** `#FFFFFF` — 消费明细卡片、清算转账项与底部导航栏
- **深板岩墨** `#0F172A` — 核心金额、行程标题与成员姓名
- **柔板岩灰** `#64748B` — 相对日期、付款人标签与分摊明细
- **应收祖母绿** `#059669` — 正向净余额（「应收」）与「已结清」胶囊
- **应付珊瑚红** `#E11D48` — 负向净余额（「应付」）
- **品牌青黛绿** `#0F766E` — 主操作「+ 记一笔」按钮与底部激活标签

## 字体排版
- **导航栏、消费名称、群组卡片与弹窗面板** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **精确货币金额（¥48.50）、百分比与净结余汇总** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：真正的无边框移动优先 PWA，在 390x844 屏幕铺满全宽，在 1440x900 桌面端以 max-w-[440px] 整洁居中（绝不画假 iPhone 边框或刘海），搭配舒适的 64px 底部导航栏与 >= 44px 触控热区。
- 圆角：14px 顺滑移动卡片，全圆角胶囊分类标签与悬浮记账按钮。

## 动效语言
- 「+ 记一笔」与「确认结清」抽屉采用轻快利落的底部上滑弹出动效
- 净余额实时重算平滑过渡，并呈现令人愉悦的「已结清」勾选状态

## 视觉与图像风格
纯粹锐利的金融科技 UI：分色成员姓名首字头像、内联 SVG 分类消费环形图，以及横向「人均已付 vs 应付份额」对比柱状图。零外部照片。

## 品牌语气
友好、通透、干脆利落且数学上令人安心——洁净的暖白卡片、祖母绿应收高亮，绝无杂乱广告横幅。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/group-expense-split-bill-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
