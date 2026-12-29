---
name: "移动端三环同心运动活力圆环"
name_en: "Mobile Circular Workout Activity Rings"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  telemetry_carbon: "#11131A"
  recessed_track_well: "#1A1E2B"
  hairline_graphite: "#262B3B"
  crimson_kinetic: "#FF3B6B"
  volt_lime: "#C8FF2E"
  electric_cyan: "#22D3EE"
  glacier_white: "#F8FAFC"
  telemetry_slate: "#8A94A8"
typography:
  card_header_ring_labels_central_readout: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  tabular_ring_ratios_percentages_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。组件卡片限宽 max-w-[408px] w-full，内边距 20px，232px SVG 圆环视觉核心居中置于下方 3 行 10px 间距的指标拖动行之上。"
radius: "卡片外框 28px（rounded-[28px]），指标拆解行 16px，滑块拇指与轨道全胶囊圆角（9999px），状态与增幅胶囊全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端三环同心运动活力圆环 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石舞台黑** `#090A0E` — 纯净零装饰暗黑陈列舞台背景
- **遥测碳黑** `#11131A` — 独立活力圆环卡片机身，配精细机械边框
- **微凹轨道槽** `#1A1E2B` — 非激活同心圆环底轨与可交互指标拆解行卡片底面
- **细线石墨灰** `#262B3B` — 1px 精密卡片分隔线、滑块轨道与徽标边框
- **动能绯红** `#FF3B6B` — 外环渐变主描边、发光端帽与燃脂指标强调色
- **电光青柠** `#C8FF2E` — 中环渐变主描边、节奏指标强调色与闭环达成辉光
- **电光天青** `#22D3EE` — 内环渐变主描边、步频指标强调色与激活高亮
- **冰川纯白** `#F8FAFC` — 中心综合完成度百分比读数与清晰等宽数字
- **遥测灰蓝** `#8A94A8` — 目标分母数值、圆环标注与柔和提示文字

## 字体排版
- **卡片顶栏、圆环标签与中心读数** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **等宽指标比值、百分比与代码抽屉** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。组件卡片限宽 max-w-[408px] w-full，内边距 20px，232px SVG 圆环视觉核心居中置于下方 3 行 10px 间距的指标拖动行之上。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的多层 SVG 同心渐变圆环、发光滤镜光晕、方向起点标记、超过 100% 叠圈时带层次投影的多圈端帽、锐利 Lucide 图标，零位图与零外部文件。

## 形状与圆角
- 圆角规范：卡片外框 28px（rounded-[28px]），指标拆解行 16px，滑块拇指与轨道全胶囊圆角（9999px），状态与增幅胶囊全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 首次挂载及点击「重播扫掠」时，三条同心 SVG 圆环以 90ms 错峰顺时针由 0% 平滑扫掠至当前值（88%、74%、92%），采用 Motion 弹簧物理（stiffness 120、damping 20、mass 0.9）
- 拖动任意圆环滑块时，对应的 SVG 圆弧角度、发光圆角端帽坐标与中心百分比以 60fps 及干脆弹簧阻尼实时联动
- 悬停或点击任意圆环弧线或指标拆解行时，该圆环平滑高亮（opacity 1.0 并增强外发光），其余两环柔和淡至 0.38 透明度，同时中心枢纽交叉淡变为该单项指标的精准读数
- 任一圆环跨越 100% 目标阈值时，端帽周围触发 420ms 径向发光脉冲，其百分比徽标切换为发光对勾态，且开启音效时播放柔和上行 Web Audio 和弦
- 全部动效严格遵循 prefers-reduced-motion，在减弱动效偏好下直接定格渲染目标弧度，不播放入场扫掠与脉冲爆闪

## 品牌语气
富有运动张力、流光通透、精密工程感、聚焦清晰且充满活力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-circular-workout-activity-rings · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
