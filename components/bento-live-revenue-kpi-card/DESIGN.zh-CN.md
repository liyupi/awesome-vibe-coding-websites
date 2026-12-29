---
name: "Bento 实时营收 KPI 卡片"
name_en: "Bento Live Revenue KPI Card"
rounded: "full"
colors:
  obsidian_canvas: "#090D16"
  porcelain_card: "#FFFFFF"
  studio_mist: "#EEF2F8"
  vivid_emerald: "#10B981"
  electric_indigo: "#4F46E5"
  signal_coral: "#F43F5E"
  cyan_refraction: "#06B6D4"
  deep_ink: "#0F172A"
typography:
  hero_metric_counter_headings: { family: "Outfit Variable", weights: [500, 600, 700] }
  card_labels_studio_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  tabular_deltas_axis_readouts_tsx_code: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "均衡的单屏工坊布局：顶部 56px 精简导航栏，居中自适应 Bento 舞台（桌面端 min-height 460px，移动端 360px），展示一枚宽 480px 的旗舰 KPI 卡片并留足四周呼吸空间，下方配置双排悬浮控制坞，底部收敛为可折叠代码抽屉。"
radius: "旗舰 Bento KPI 卡片采用 24px 外圆角并配 1px 内镜面高光环；分段周期胶囊与增幅徽章采用 9999px 全胶囊圆角；悬浮控制坞采用 16px 外圆角。"
---

# Bento 实时营收 KPI 卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石画布** `#090D16` — 具深邃板岩层次的暗色工坊背景与暗色黑曜石卡片底色
- **釉瓷卡片** `#FFFFFF` — 搭配纤细建筑描边的纯净浅色卡片表面
- **工坊雾灰** `#EEF2F8` — 叠加微细点阵纹理的浅色工坊画布背景
- **鲜明翠绿** `#10B981` — 正向增长折线描边、面积光晕、实时脉冲圆点与正向增幅徽章（[ACCENT_HEX]）
- **电光靛蓝** `#4F46E5` — 棱镜渐变背景辅助光晕与周期/工坊激活控件强调色
- **信号珊瑚红** `#F43F5E` — 下行收缩情景的折线描边与负向增幅徽章警示色
- **青色折射** `#06B6D4` — 透过磨砂玻璃卡片表面浮现的辅助极光渐变辉光
- **深岩墨** `#0F172A` — 浅色表面上的高对比度核心数字与标题主色

## 字体排版
- **核心指标计数器与标题** — Outfit Variable（OFL），字重 500/600/700。请自托管字体文件。
- **卡片标签与工坊控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽增幅、坐标读数与 TSX 代码** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：均衡的单屏工坊布局：顶部 56px 精简导航栏，居中自适应 Bento 舞台（桌面端 min-height 460px，移动端 360px），展示一枚宽 480px 的旗舰 KPI 卡片并留足四周呼吸空间，下方配置双排悬浮控制坞，底部收敛为可折叠代码抽屉。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码精密图形：纯数学 Catmull-Rom 三次贝塞尔 SVG 折线图、多层渐变面积填充与 SVG 发光滤镜、点阵画布纹理、磨砂玻璃高光倒角环及 Lucide 图标，零外部位图。

## 形状与圆角
- 圆角规范：旗舰 Bento KPI 卡片采用 24px 外圆角并配 1px 内镜面高光环；分段周期胶囊与增幅徽章采用 9999px 全胶囊圆角；悬浮控制坞采用 16px 外圆角。（规范档位：`full`）

## 动效语言
- 弹簧阻尼 tabular-nums 等宽滚动计数器在时间周期、增长情景、实时脉冲跳动或光标擦洗目标变化时，于 420ms 内平滑插值滚动金额数字。
- 24 点 SVG 迷你折线在切换 7D、30D、1Y 或增长情景时，经由 requestAnimationFrame 三次缓出（380ms）逐点丝滑形变。
- 分段 7D / 30D / 1Y 胶囊指示条通过实测位移与宽度弹簧过渡（320ms cubic-bezier(0.22, 1, 0.36, 1)）水平滑移。
- 鼠标与触控沿折线拖动擦洗时，平滑垂直准星细线与双环发光信标精准锁定至最近曲线采样点，全程零布局抖动。
- 遵循 prefers-reduced-motion: reduce，在减弱动态模式下关闭实时脉冲光环并将过渡收敛为干脆的瞬时状态切换。

## 品牌语气
锐利、理性、具触觉精度——瑞士金融数据清晰度与现代光学玻璃工艺的融合，零冗余废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-live-revenue-kpi-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
