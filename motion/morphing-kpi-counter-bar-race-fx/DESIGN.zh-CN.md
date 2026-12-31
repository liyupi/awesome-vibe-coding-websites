---
name: "动态 KPI 滚动计数器与竞速条形图特效"
name_en: "Morphing KPI Counter Bar Race FX"
rounded: "full"
colors:
  deep_broadcast_obsidian: "#05070B"
  telemetry_frame_slate: "#0C111B"
  electric_cyan_leader: "#22D3EE"
  amber_milestone_flare: "#F59E0B"
  coral_pulse: "#FB7185"
  violet_telemetry: "#A78BFA"
  emerald_velocity: "#34D399"
  editorial_ivory: "#F8FAFC"
  axis_hairline_slate: "#334155"
typography:
  hero_odometer_kpi_counter_broadcast_metric_title_racing_series_names: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  tabular_bar_values_rank_indices_growth_deltas_phase_ruler_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
  collapsed_studio_drawer_form_labels_presets_export_controls: { family: "Inter Variable", weights: [400, 500, 600] }
spacing: "全视口锁定无滚动工作室画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`），在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保留 >= 72px 底部间距；画布内部保持 6% 水平与 6.5% 垂直外边距，顶部 28% 指标带、中部 56% 五条竞速赛道与底部 10% 阶段标尺层次分明。"
radius: "广播舞台外框 14px 圆角，8px 右端高光圆头竞速柱，9999px 里程碑徽章与底部控制胶囊，16px 磨砂工作台弹出抽屉。"
---

# 动态 KPI 滚动计数器与竞速条形图特效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深广播曜石黑** `#05070B` — 全视口纯净无冗余工作室舞台主画布底色，提供饱满画廊对比度
- **遥测边框深岩灰** `#0C111B` — 细腻抬升的广播画框表面、标尺轨道与右下角磨砂悬浮控制胶囊底色
- **电光青领跑色** `#22D3EE` — 默认 [ACCENT_COLOR]，点亮夺冠第 1 名竞速柱、发光速度拖尾与主里程表强调高光
- **琥珀里程碑辉光** `#F59E0B` — 第二梯队挑战者柱体填充色、激活态里程碑横幅徽章与反超火花高光
- **珊瑚脉冲红** `#FB7185` — 第三系列竞速柱渐变色，增强鲜明广播级色彩区分
- **紫罗兰遥测紫** `#A78BFA` — 第四系列竞速柱渐变色，实现一目了然的多系列辨识度
- **翡翠疾速绿** `#34D399` — 第五系列竞速柱色值与正向增长率增量徽章读数
- **编辑象牙白** `#F8FAFC` — 高对比度滚动里程表数字、主系列名称与清晰等宽条形数值
- **轴线极细岩灰** `#334155` — 细腻纵向参考网格线、零点基准线与阶段进度标尺刻度

## 字体排版
- **主里程表 KPI 计数器、广播指标标题与竞速系列名称** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **等宽条形数值、排名索引、增长增量、阶段标尺、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600/700。请自托管字体文件。
- **折叠工作台抽屉表单标签、预设与导出控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定无滚动工作室画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`），在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保留 >= 72px 底部间距；画布内部保持 6% 水平与 6.5% 垂直外边距，顶部 28% 指标带、中部 56% 五条竞速赛道与底部 10% 阶段标尺层次分明。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 广播动效绘制：科技点阵底纹、动态伸缩网格线、高光渐变竞速柱、发光领跑彗星拖尾、纵向遮罩滚动里程表数字、里程碑横幅与阶段进度标尺，零外部图片。

## 形状与圆角
- 圆角规范：广播舞台外框 14px 圆角，8px 右端高光圆头竞速柱，9999px 里程碑徽章与底部控制胶囊，16px 磨砂工作台弹出抽屉。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 8.0 秒无缝循环并挂载 window.__VF_RENDER_AT__(t)，初始加载从峰值主画面帧 t = 5.60s 起播（prefers-reduced-motion 下定格于 t = 5.60s）。
- 阶段 1（t = 0.00s 至 2.20s）：五条基准竞速柱开篇即饱满亮相，总值自约 8.80 单位稳步攀升，动态参考网格线左移，里程表与柱值精确同步。
- 阶段 2（t = 2.20s 至 4.60s）：[LEADER_SERIES] 连续完成 #3 -> #2（t ~ 2.75s）与 #2 -> #1（t ~ 4.10s）阻尼弹簧反超换位，点亮发光领跑拖尾并滑入里程碑横幅。
- 阶段 3（t = 4.60s 至 6.75s）：总 KPI 迈入 18.40+ 峰值区间，领跑拖尾确定性微闪，峰值里程碑横幅清晰锁定，五条竞速柱呈现均衡榜单构图。
- 阶段 4（t = 6.75s 至 8.00s）：平滑回流至与 t = 0.00s 无缝衔接的阶段 1 基准态，全程零黑屏与零空帧。

## 品牌语气
广播级暗黑编辑感未来主义：曜石遥测景深、高对比度等宽数字、发光电青领跑拖尾、极细刻度网格线与利落的弹簧阻尼排名编排。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/morphing-kpi-counter-bar-race-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
