---
name: "工业机械精密数控规格门户"
name_en: "Industrial Machinery Spec Portal"
rounded: "none"
colors:
  brushed_gunmetal_steel: "#171A1F"
  cast_iron_slate_plate: "#20252D"
  milled_deck_steel: "#2A303B"
  industrial_safety_yellow: "#F5B700"
  anodized_bevel_rim: "#424B5A"
  machined_alloy_silver: "#C5CDD8"
  blueprint_chalk_white: "#F2F4F7"
  coolant_interlock_green: "#22C55E"
  thermal_overload_red: "#EF4444"
typography:
  industrial_nameplate_display_condensed: { family: "Barlow Condensed", weights: [600, 700, 800] }
  technical_specification_body_sans: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  tabular_metric_tolerances_g_code_mono: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "在 max-w-[1280px] 容器内遵循严谨的 12 列工业面板网格，采用紧凑 16px–24px 钢板间距、利落 20px–28px 螺栓模块内边距，以及克制的 64px–88px 区块纵深（390px 移动端 44px）。"
radius: "重型机加工几何：锐利 2px 冲压面板转角与 0px–2px 倒角控制按钮，配上下金属质感接缝——绝不使用圆润消费级胶囊卡片。"
---

# 工业机械精密数控规格门户 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **拉丝枪灰钢** `#171A1F` — 主重型机架背景，叠加细腻定向金属拉丝质感
- **铸铁板岩板** `#20252D` — 冲压钢板模块面板、模拟器机箱壳体与规格矩阵卡片
- **铣削钢工作台** `#2A303B` — 内凹仪表井、表头底面、合金选择块与控制面板壳体
- **工业安全黄** `#F5B700` — 核心信号强调色、斜纹警示带、实时 Canvas 刀路矢量、主行动按钮填充（配 #111317 深墨字）与激活开关
- **阳极氧化倒角边** `#424B5A` — 冲压钢板 1px 倒角高光边框、工程分隔线与 SVG 六角螺栓轮廓
- **机加工合金银** `#C5CDD8` — 易读次级工程文档、坐标刻度标线与公制单位标注（在 #171A1F 与 #20252D 上达 WCAG AA+）
- **蓝图粉笔白** `#F2F4F7` — 最高对比展示标题、关键等宽公差数值与铭牌标识（在 #171A1F 上达 WCAG AAA）
- **冷却液联锁绿** `#22C55E` — 机床就绪状态 LED、安全每齿进给徽章与理想温区指示
- **热过载警报红** `#EF4444` — 主轴过载警告 LED 与超限切削温度阈值告警

## 字体排版
- **工业铭牌窄体展示字** — Barlow Condensed（OFL），字重 600/700/800。请自托管字体文件。
- **工程规格正文无衬线体** — IBM Plex Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽公制公差与 G 代码字体** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内遵循严谨的 12 列工业面板网格，采用紧凑 16px–24px 钢板间距、利落 20px–28px 螺栓模块内边距，以及克制的 64px–88px 区块纵深（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码打造的工业 CAD 工程视觉：首屏实时五轴摇篮转台与叶轮毛坯动态立面蓝图、60fps 交互式 HTML5 Canvas 数控刀路模拟器（含离线 PNG 蓝图导出）、4 幅内联 SVG 机械结构剖面图（矿物铸件床身、直驱力矩摇篮、封闭光栅尺、液冷温控核心）、六角螺栓角标、斜纹警示饰带，以及 3 幅工业机械设计语法工程图版——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：重型机加工几何：锐利 2px 冲压面板转角与 0px–2px 倒角控制按钮，配上下金属质感接缝——绝不使用圆润消费级胶囊卡片。（规范档位：`none`）

## 动效语言
- 合金选择器、冷却联锁开关与加工模式按钮采用干脆的 160ms cubic-bezier(0.2, 0, 0, 1) 机械棘轮卡位动画。
- 由真实主轴 RPM、进给速度与轴向切深物理公式直接驱动的连续 60fps HTML5 Canvas 2D 五轴刀路动画；在 prefers-reduced-motion 下干脆暂停或展示清晰静态工程图。
- 开启顶栏「继电器音效」后，通过 Web Audio API 触发清脆的机械继电器咔嗒声与棘轮卡位音。
- 所有区块在首屏加载即完整可见，严禁使用 opacity: 0 或 clip-path 滚动隐藏陷阱。

## 品牌语气
硬朗、严谨、机械感十足且以工程为先——立足德国 DIN 机床铭牌的清晰度、可核验公制公差与车间务实质感，严禁出现任何公历年份或营销空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/industrial-machinery-spec-portal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
