---
name: "交互式漏斗指标瀑布动效"
name_en: "Interactive Funnel Metric Cascade"
rounded: "full"
colors:
  deep_obsidian_canvas: "#070B12"
  bento_chamber_slate: "#0D1422"
  blueprint_hairline: "#1A253B"
  stage_1_electric_cyan: "#22D3EE"
  stage_2_luminous_cobalt: "#3B82F6"
  stage_3_electric_indigo: "#8B5CF6"
  stage_4_signal_emerald: "#10B981"
  metric_pure_white: "#F8FAFC"
  telemetry_slate_mist: "#94A3B8"
typography:
  funnel_heading_stage_names_brand_tag: { family: "Space Grotesk", weights: [600, 700] }
  primary_stage_volume_metrics_conversion_rate_badges_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
  controls_popover_labels_presets_capsule_buttons: { family: "Inter", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 深黑曜石（#070B12）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中 Bento 技术舱室占约 84% 宽 × 76% 高，四阶收窄漏斗配右侧正交引导转化率徽章；390x844 竖屏移动端居中展示并在喉道内嵌转化率胶囊（字号 >= 16px，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "外层黑曜石 Bento 舱室采用 22px 圆角（移动端 16px）；漏斗层级面板 10px；转化率徽章、总转化率胶囊与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层 14px；输入框与配色色块 8px。"
---

# 交互式漏斗指标瀑布动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑曜石画布** `#070B12` — 全出血 100dvh 深邃工作室背景，叠加微弱蓝图点阵网格
- **Bento 舱室石板** `#0D1422` — 居中深色玻璃技术 Bento 容器，承载四阶漏斗与右侧转化率徽章轨
- **蓝图精密细线** `#1A253B` — 精密 1px Bento 分割线、漏斗层级导轨与水平指标刻度线
- **一阶电光青** `#22D3EE` — 顶层 Traffic 层级发光边框、主入流微粒子束与激活高亮环
- **二阶耀光钴蓝** `#3B82F6` — Signups 层级梯形边缘光辉与 15.3% 转化率徽章点亮色
- **三阶电光靛紫** `#8B5CF6` — Activated 层级梯形表面光晕与 50.0% 转化率徽章高亮色
- **四阶信号翠绿** `#10B981` — Paid Pro 底部转化层级光辉、30.4% 徽章高亮与代码复制勾选确认色
- **指标纯锐白** `#F8FAFC` — 锐利高对比漏斗数值读数（120K、18.4K、9.2K、2.8K）与层级标题
- **遥测石板雾灰** `#94A3B8` — 次级层级索引编号（01–04）、吞吐副标签与细线注释

## 字体排版
- **漏斗标题、层级名称与品牌标签** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **核心层级体量数值、转化率徽章与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。
- **控制弹层标签、预设芯片与胶囊按钮** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 深黑曜石（#070B12）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中 Bento 技术舱室占约 84% 宽 × 76% 高，四阶收窄漏斗配右侧正交引导转化率徽章；390x844 竖屏移动端居中展示并在喉道内嵌转化率胶囊（字号 >= 16px，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 深黑曜石（#070B12）技术 Bento 转化漏斗可视化：蓝图网格、四阶发光收窄梯形、96 枚渐变拖尾微粒子、正交细引导线与脉冲转化率徽章。零外部图片或第三方商标。

## 形状与圆角
- 圆角规范：外层黑曜石 Bento 舱室采用 22px 圆角（移动端 16px）；漏斗层级面板 10px；转化率徽章、总转化率胶囊与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层 14px；输入框与配色色块 8px。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.2 秒无缝循环（432 帧，支持 0.5x–2.0x 变速），经由 renderFunnelFrame(ctx, w, h, t, config) 计算并对外暴露 window.__vfSeek(t)，保证微粒子与徽章脉冲 100% 可复现。
- 关键第 0 帧即刻丰满点亮（0.00s–0.90s）：全部四阶漏斗（Traffic 120K、Signups 18.4K、Activated 9.2K、Paid Pro 2.8K）、三枚精准转化率徽章（15.3%、50.0%、30.4%）与 >= 90 枚流动微粒子在 t = 0.00s 即充分呈现。
- 下行微粒子瀑布物理：96 枚闭式周期微粒子沿收窄贝塞尔流线向下汇聚，渐变拖尾从青至翠绿平滑过渡并于 t = 7.20s -> 0.00s 无缝回绕。
- 逐阶转化率脉冲波：光能扫波在 7.2s 循环内自上而下依次点亮各阶喉道与转化率徽章（t = 0.9s / 2.1s / 3.9s / 5.5s / 6.3s），展开精致同心光环同时维持全时段清晰亮度。
- 减动效适配与交互：点击舞台循环切换 3 套 SaaS 增长预设并自动重算转化率，空格键切换播放/暂停；遵循 prefers-reduced-motion: reduce 时定格于 t = 2.10s。

## 品牌语气
精密技术 Bento 清晰质感——深邃黑曜石玻璃、锐利电光青至信号翠绿发光几何、克制等宽数据排版与高管路演级权威感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-funnel-metric-cascade · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
