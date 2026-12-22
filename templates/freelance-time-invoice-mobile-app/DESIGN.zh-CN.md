---
name: "自由职业计时开票移动应用"
name_en: "Freelance Time Invoice Mobile App"
colors:
  ledger_alabaster: "#F7F7F4"
  receipt_paper_white: "#FFFFFF"
  ink_ledger_black: "#12151B"
  paid_emerald: "#059669"
  unbilled_amber: "#D97706"
  action_cobalt: "#2563EB"
typography:
  app_title_section_headings_and_invoice_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  project_lists_descriptions_and_controls: { family: "Inter", weights: [400, 500, 600] }
  live_stopwatch_digits_hourly_rates_invoice_numbers_and_totals: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "严禁假手机边框——全视口响应式 PWA：1440x900 桌面端为 236px 左侧栏 + 分栏工作区；390x844 移动端为清爽全屏界面 + 64px 固定底部 4 标签栏（触控热区 >=44px）。"
radius: "利落的 10px-12px 金融科技账本卡片，搭配清晰的 1px 描边。"
---

# 自由职业计时开票移动应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **账本雪花白** `#F7F7F4` — 外部主工作区画布
- **收据纸白** `#FFFFFF` — 计时卡片、项目列表行与可打印账单纸张
- **账本墨黑** `#12151B` — 主排版文字、运行中秒表数字与打印表头
- **已付款翡翠绿** `#059669` — 启动计时按钮、已付款徽章与营收图表填充
- **待开票琥珀橙** `#D97706` — 未开票工时胶囊与草稿账单状态标识
- **操作钴蓝** `#2563EB` — 转为账单主按钮与当前导航高亮指示

## 字体排版
- **应用标题、区块标题与账单抬头** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **项目列表、说明文字与操作控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时秒表数字、时薪、账单编号与合计金额** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：严禁假手机边框——全视口响应式 PWA：1440x900 桌面端为 236px 左侧栏 + 分栏工作区；390x844 移动端为清爽全屏界面 + 64px 固定底部 4 标签栏（触控热区 >=44px）。
- 圆角：利落的 10px-12px 金融科技账本卡片，搭配清晰的 1px 描边。

## 动效语言
- 计时运行时的平稳脉冲圆点、一键转账单后的即时确认提示条、流畅的 SVG 柱状图过渡，并遵循 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的 SVG 月度营收柱状图、客户工时利用率拆分图及精密可打印账单排版。

## 品牌语气
利落、可靠、迅捷、零阻力——专为独立专业人士打造的沉稳财务清晰感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/freelance-time-invoice-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
