---
name: "手机油耗里程与养车记录应用"
name_en: "Mobile Fuel Mileage Car Log App"
rounded: "full"
colors:
  machined_carbon_chassis: "#0A0C10"
  anodized_instrument_panel: "#131720"
  brushed_gunmetal_well: "#1C2230"
  hairline_bezel_steel: "#2A3244"
  instrument_cluster_white: "#F2F5FA"
  titanium_muted: "#8B96AB"
  tachometer_amber: "#F59E0B"
  telemetry_cyan: "#22D3EE"
  eco_signal_emerald: "#10B981"
  redline_alert_crimson: "#EF4444"
typography:
  app_wordmark_screen_headings_vehicle_titles_and_primary_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  service_descriptions_receipt_notes_driving_mix_labels_and_helper_captions: { family: "Inter", weights: [400, 500, 600] }
  mpg_and_l_100km_gauge_numerals_odometer_counters_keypad_keys_pump_prices_and_chart_axes: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 视口内遵循紧凑克制的 4px 精密深色 SaaS 栅格：16px 左右边距、12px 纵向模块间距、14px 面板内边距，且每个数字按键、单位切换胶囊、油品标号芯片、保养重置按钮与底部导航标签均保证不小于 44px 触控热区。桌面端（>640px）保留 40px 展示留白，居中排布 410px 同步车辆总览侧栏与 390px 极简深色建筑感移动视口壳层，两者间距 52px。"
radius: "主阳极氧化仪表卡与仪表盘舱体 18px，数字键盘按键与加油小票行 12px，MPG/L-per-100km 切换胶囊、油品标号芯片与油耗差值徽章全胶囊圆角 9999px，新增保养周期底部抽屉顶部圆角 22px，桌面建筑感移动视口展示壳层外圆角 34px。"
---

# 手机油耗里程与养车记录应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **精加工碳黑底盘** `#0A0C10` — 移动端应用与桌面舞台的深邃工业座舱主背景色
- **阳极氧化仪表面板** `#131720` — 抬升遥测卡片、SVG 仪表盘罩壳、数字键盘面板与保养卡片底色
- **拉丝枪灰凹槽** `#1C2230` — 内凹数字按键、指标芯片底色、柱状图轨道与分段开关槽
- **精钢细线边框** `#2A3244` — 锐利 1px 精密仪表分割线、刻度线与精致按钮描边
- **仪表盘纯白** `#F2F5FA` — 主里程表读数、MPG/L-per-100km 数字、主标题与 WCAG AAA 高对比正文色
- **钛灰次级字** `#8B96AB` — 次级行程说明、小票副标、坐标轴注释与未激活底部导航标签
- **转速表琥珀** `#F59E0B` — 主加油记录操作按钮、指针高亮、临近保养机油环与激活标签辉光
- **遥测冷青** `#22D3EE` — 实时油耗弧形进度扫光、轮胎换位倒计时环、图表选中柱与单位切换高亮
- **节能信号翠绿** `#10B981` — 节油正向差值胶囊、健康刹车片倒计时环与小票保存成功提示
- **红线警示赤红** `#EF4444` — 逾期紧急保养告警与高油耗预警标识

## 字体排版
- **应用字标、视图标题、车型名称与主操作按钮** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **保养说明、小票备注、路况标签与辅助提示文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **MPG 与 L/100km 仪表数字、里程计数、数字键盘按键、油价与图表刻度** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循紧凑克制的 4px 精密深色 SaaS 栅格：16px 左右边距、12px 纵向模块间距、14px 面板内边距，且每个数字按键、单位切换胶囊、油品标号芯片、保养重置按钮与底部导航标签均保证不小于 44px 触控热区。桌面端（>640px）保留 40px 展示留白，居中排布 410px 同步车辆总览侧栏与 390px 极简深色建筑感移动视口壳层，两者间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密深色工业风 SVG 仪表与 Lucide 图标，零外部图片加载。包含为 [BRAND] 定制的几何里程脉冲 SVG 徽标、带精细刻度与发光扫弧的 240 度径向 SVG MPG / L-per-100km 油耗仪表盘、三枚清晰同心风格 SVG 保养倒计时环（机油、轮胎换位、刹车片）、交互式 6 周期 SVG 油费柱状与油耗折线叠加图，以及极简矢量车身俯视轮廓线稿。

## 形状与圆角
- 圆角规范：主阳极氧化仪表卡与仪表盘舱体 18px，数字键盘按键与加油小票行 12px，MPG/L-per-100km 切换胶囊、油品标号芯片与油耗差值徽章全胶囊圆角 9999px，新增保养周期底部抽屉顶部圆角 22px，桌面建筑感移动视口展示壳层外圆角 34px。（规范档位：`full`）

## 动效语言
- 在 MPG 与 L/100km 间切换或切换驾驶模式（综合 / 高速 / 市区）时，SVG 扇形仪表弧线与指针以 320ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑扫动。
- 点按定制数字键盘按键提供干脆的 100ms 机械回弹压感并瞬时刷新小票金额计算。
- 重置某项保养倒计时周期时，其 SVG 圆环描边在 380ms 内平滑复位至 100% 全新状态并闪现节能信号翠绿确认徽章。
- 在油费结构图中点击任意月度周期柱条时，对应青色/琥珀柱条抬升高亮，顶部浮显检视读数在 200ms 内平滑切换。
- 全部指针扫动、圆环过渡与微按压反馈均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
精密深色工业 SaaS、机械感车载仪表盘、利落工程清晰度与高对比度等宽遥测数字。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-fuel-mileage-car-log-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
