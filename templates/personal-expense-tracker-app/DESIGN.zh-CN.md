---
name: "个人记账应用"
name_en: "Personal Expense Tracker App"
colors:
  light_canvas: "#F6F7F9"
  card_white: "#FFFFFF"
  deep_ink: "#0F172A"
  crisp_emerald: "#059669"
  alert_rose: "#E11D48"
  slate_muted: "#64748B"
typography:
  app_headings_and_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  monetary_balances_keypad_digits_and_percentages: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）采用贴边 16px 水平内边距，并在固定 64px 底部标签栏上方预留 84px 底部留白；桌面端（>=1024px）采用 240px 左侧导航栏加 max-w-6xl 双栏响应式工作区。"
radius: "顶部总览卡片与底部抽屉使用 16px，交易行与预算卡片使用 12px，分类筛选胶囊使用 999px。"
---

# 个人记账应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **浅灰画布** `#F6F7F9` — 浅色模式下的主应用背景
- **纯白卡片** `#FFFFFF` — 移动端与桌面端的浮起卡片表面
- **深邃墨蓝** `#0F172A` — 核心余额数字、主标题与深色模式背景
- **清透翡翠绿** `#059669` — 收入项、剩余预算圆环、安全进度条与主「+」号记账 CTA
- **警示玫红** `#E11D48` — 支出项、超支告警与删除确认提示
- **静谧板岩灰** `#64748B` — 次级标签、时间戳与未选中标签页图标

## 字体排版
- **应用标题与界面文本** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **金额余额、键盘数字与百分比** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）采用贴边 16px 水平内边距，并在固定 64px 底部标签栏上方预留 84px 底部留白；桌面端（>=1024px）采用 240px 左侧导航栏加 max-w-6xl 双栏响应式工作区。
- 圆角：顶部总览卡片与底部抽屉使用 16px，交易行与预算卡片使用 12px，分类筛选胶囊使用 999px。

## 动效语言
- 新增/编辑支出数字键盘抽屉采用顺滑的上滑弹出过渡。
- 新增或编辑交易时，SVG 预算圆环弧段与预算进度条平滑过渡动画。
- 尊重 prefers-reduced-motion 偏好；全部内容立即可见。

## 视觉与图像风格
纯代码绘制的财务可视化图形：SVG 支出对比预算圆环、交互式 SVG 分类环形图、近 7 日支出柱状图、利落的 Lucide 分类图标，零图库照片。

## 品牌语气
沉稳、利落、值得信赖、毫无杂乱感的清晰财务视角。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/personal-expense-tracker-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
