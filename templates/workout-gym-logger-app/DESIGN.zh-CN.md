---
name: "健身训练记录 App"
name_en: "Workout & Gym Logger App"
colors:
  energetic_charcoal: "#0D0F12"
  elevated_surface: "#171A21"
  neon_volt: "#C8F902"
  slate_gray: "#94A3B8"
  crisp_white: "#F8FAFC"
  hairline_dark: "#262B36"
typography:
  athletic_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_and_form_cues: { family: "Inter", weights: [400, 500, 600, 700] }
  weights_reps_rest_countdowns_and_volume_stats: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）采用 16px 两侧边距与舒适的 44px+ 触控热区，便于健身房单手快速记录，并为底部标签栏与悬浮休息计时器预留充足避让空间。桌面端（>=768px）展开为 240px 左侧导航栏 + 双栏训练与实时遥测工作台。"
radius: "动作与图表卡片采用 14px 圆角，负重/次数数字输入框采用 10px 圆角，休息时长预设与肌群筛选胶囊采用 999px 全圆角。"
---

# 健身训练记录 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **劲能炭黑** `#0D0F12` — 健身房暗色主画布底色
- **抬升面板灰** `#171A21` — 动作卡片、计划卡片与分屏面板底色
- **霓虹电光绿** `#C8F902` — 完组勾选、PR 突破徽章、激活态标签与主操作按钮（务必搭配 #0D0F12 深色文字）
- **板岩灰** `#94A3B8` — 次级标签、上次训练参考提示与未激活图标
- **纯净霜白** `#F8FAFC` — 主标题、核心数字与输入框文字
- **暗调细线** `#262B36` — 卡片边框与组数表格分割线

## 字体排版
- **运动感展示大标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面文案与动作要领提示** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **负重、次数、休息倒计时与训练容量统计** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）采用 16px 两侧边距与舒适的 44px+ 触控热区，便于健身房单手快速记录，并为底部标签栏与悬浮休息计时器预留充足避让空间。桌面端（>=768px）展开为 240px 左侧导航栏 + 双栏训练与实时遥测工作台。
- 圆角：动作与图表卡片采用 14px 圆角，负重/次数数字输入框采用 10px 圆角，休息时长预设与肌群筛选胶囊采用 999px 全圆角。

## 动效语言
- 勾选完组时呈现瞬时霓虹电光绿弹跳反馈，触发 PR 时平滑滑入高对比度庆祝横幅。
- 悬浮组间休息计时器内部配流畅的环形 SVG 倒计时进度弧。
- 遵循 prefers-reduced-motion，确保所有内容即刻可见。

## 视觉与图像风格
100% 锐利纯代码绘制的运动视觉资产：解剖几何风 SVG 动作姿态规范图、周训练容量 SVG 柱状图、28 天连续打卡热力图及 Lucide 图标。

## 品牌语气
专注干练、富有运动张力、高对比利落感，拒绝冗余废话或医疗宣称。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/workout-gym-logger-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
