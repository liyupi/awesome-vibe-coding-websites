---
name: "空间磨砂玻璃日历预约组件"
name_en: "Spatial Glass Calendar Booking Widget"
rounded: "full"
colors:
  cool_daylight_studio_backdrop: "#F5F5F7"
  frosted_optical_glass_surface: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  cool_graphite_secondary: "#475569"
  refractive_cobalt_accent: "#2563EB"
  daylight_sky_refraction: "#38BDF8"
  iris_daylight_bloom: "#818CF8"
  confirmed_jade_signal: "#059669"
typography:
  session_title_month_name_confirmation_heading: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  host_metadata_calendar_grid_controls: { family: "Inter", weights: [400, 500, 600] }
  time_slots_utc_offsets_booking_token_tsx_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中影棚舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）。独立磨砂玻璃预约卡片宽度限定为 max-w-[760px] w-full，桌面端由三栏通透玻璃面板以细腻 1px 半透明细线分隔，<768px 窄屏自然纵向堆叠。"
radius: "外层空间玻璃主卡 26px 并附带高光内环，内部日期/时段按钮与确认回执子卡 14px，时长切换胶囊与右下角控制胶囊采用 9999px 全圆角。"
---

# 空间磨砂玻璃日历预约组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷调日光影棚画布** `#F5F5F7` — 居中磨砂玻璃卡片背后的全视口纯色统一影棚背景
- **光学磨砂玻璃表面** `#FFFFFF` — 以 76% 不透明度叠加 backdrop-blur-2xl 与 1px 纯白镜面内倒角高光渲染的半透明玻璃主体
- **深板岩主墨** `#0F172A` — 主标题、月份标题、活跃日期数字与确认摘要（满足 WCAG AA/AAA 高对比度）
- **冷石墨次级墨** `#475569` — 主持人职位、星期标题、时长标注与未选中时段文字
- **折射钴蓝强调色** `#2563EB` — 当前选中日期胶囊、激活时段光环及主确认预约按钮
- **日光天蓝折射** `#38BDF8` — 卡片背后局部柔和光学折射光晕与悬停高光
- **鸢尾紫日光微光** `#818CF8` — 卡片背后次级局部光学光晕，营造真实的磨砂玻璃色散层次
- **翠玉确认信号** `#059669` — 可预约状态微灯、预约成功对勾光环与凭证已复制徽章

## 字体排版
- **会议主题、月份标题与确认主标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **主持人信息、日历网格与交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **预约时段、UTC 偏移、预约凭证码与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中影棚舞台（min-h-screen flex items-center justify-center p-4 sm:p-8）。独立磨砂玻璃预约卡片宽度限定为 max-w-[760px] w-full，桌面端由三栏通透玻璃面板以细腻 1px 半透明细线分隔，<768px 窄屏自然纵向堆叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制光学视觉：叠加于局部柔和径向光斑之上的多层 CSS 磨砂玻璃折射层、定制几何 SVG 主持人徽标及 Lucide 图标，零外部图片与设备边框。

## 形状与圆角
- 圆角规范：外层空间玻璃主卡 26px 并附带高光内环，内部日期/时段按钮与确认回执子卡 14px，时长切换胶囊与右下角控制胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 触感弹簧选日反馈（220ms cubic-bezier(0.22, 1.2, 0.36, 1)），点击不同日期时晶莹钴蓝胶囊平滑切换
- 切换日期或时区时，时段列表以微幅错峰渐入（每项间隔 30ms）顺滑刷新，零布局跳动
- 时长切换胶囊（15m / 30m / 45m）与选中时段确认按钮采用干脆的弹簧微压反馈
- 点击确认后，在原卡片框架内以 280ms 平滑淡入与纵向落位过渡至磨砂玻璃预约确认回执，点击重新预约同样丝滑返回
- 完整响应 prefers-reduced-motion，所有选日、时区、时长与预约状态切换均保持利落清晰

## 品牌语气
澄澈透亮、静谧光学层次、精准细腻的日光磨砂玻璃触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spatial-glass-calendar-booking-widget · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
