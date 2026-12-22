---
name: "触感桌面时钟氛围仪表盘"
name_en: "Tactile Desk Clock Ambient Dashboard"
colors:
  ivory_chassis: "#ECEAE4"
  flap_charcoal: "#1B1D20"
  flap_numeral: "#F6F5F0"
  signal_vermilion: "#E54D2E"
  obsidian_theme: "#111316"
  studio_yellow: "#E9B949"
typography:
  split_flap_digits_analog_hour_markers_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  world_clocks_pomodoro_seconds_silkscreen_badges: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中构图的建筑感桌面仪器，在 1440x900 桌面端以充裕静谧的留白完美铺陈，并在 390x844 移动端实现清爽的响应式堆叠。"
radius: "18px 精加工外框机壳，10px 翻页数字叶片且中央带有水平铰链缝隙。"
---

# 触感桌面时钟氛围仪表盘 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **象牙机身** `#ECEAE4` — 默认暖调哑光阳极氧化工作室外壳
- **翻页炭黑** `#1B1D20` — 机械翻页卡片与高对比度文字排版
- **翻页象牙字** `#F6F5F0` — 清晰锐利的高对比度翻页数字油墨
- **信号朱红** `#E54D2E` — 模拟扫秒针、运行中番茄钟与状态指示灯
- **黑曜机身** `#111316` — 可选哑光黑曜深色桌面机身主题
- **工业信号黄** `#E9B949` — 可选信号黄工业机身强调主题

## 字体排版
- **翻页数字、指针时标与品牌字标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **世界时钟、番茄钟秒数与机身丝印铭文** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：居中构图的建筑感桌面仪器，在 1440x900 桌面端以充裕静谧的留白完美铺陈，并在 390x844 移动端实现清爽的响应式堆叠。
- 圆角：18px 精加工外框机壳，10px 翻页数字叶片且中央带有水平铰链缝隙。

## 动效语言
- 每当秒数或分钟跳动时触发逼真的 3D 透视自上而下机械翻页过渡动画
- SVG 瑞士模拟计时码表盘面配备基于 requestAnimationFrame 的 60fps 丝滑连续扫秒针
- 纯粹的禅意全屏切换，淡出所有外围控件，仅留纯粹的氛围时钟画面

## 视觉与图像风格
以纯 CSS 精加工倒角、内凹翻页铰链及带 60 分钟刻度与红色桨形秒针的精密 SVG 模拟计时表盘构建纯正工业硬件质感。零外部图片或音频文件。

## 品牌语气
克制的工业精密仪器美学——利落的丝印铭文标签、精确的等宽数字排版与宁静的触感秩序。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-desk-clock-ambient-dashboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
