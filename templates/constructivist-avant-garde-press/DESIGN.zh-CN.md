---
name: "构成主义先锋海报印社"
name_en: "Constructivist Avant-Garde Press"
rounded: "none"
colors:
  cream_manifesto_stock: "#F3EDE2"
  warm_newsprint_plate: "#E7DFCE"
  revolutionary_signal_crimson: "#CC2222"
  stark_carbon_black: "#111111"
  steel_industrial_slate: "#4A4E54"
  drafting_ochre_pivot: "#D49B27"
  press_rule_stone: "#C9C0B0"
typography:
  industrial_poster_display_condensed: { family: "Oswald", weights: [500, 600, 700] }
  geometric_modernist_body_sans: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  registration_grid_telemetry_mono: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "在 max-w-[1280px] 容器内构建刀锋般利落的 12 列非对称现代主义网格，以 2px–3px 炭黑框线切分、20px–28px 结构模块内边距及鲜明 68px–92px 纵向区块节律（390px 移动端 48px）。"
radius: "所有画框、按钮、横梁与输入控制台均严守 0px 粗野建筑直角；纯圆 9999px 仅保留给海报内部的构成主义靶盘与枢轴圆点。"
---

# 构成主义先锋海报印社 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **宣言卡纸米白** `#F3EDE2` — 主厚实无涂布凸版海报纸底，赋予明快锐利的印刷对比度
- **暖新闻纸版面** `#E7DFCE` — 次级海报工作台面、档案招贴托盘与印社尾注页脚底色
- **先锋信号朱红** `#CC2222` — 标志性几何楔形、斜向字体横梁、激活构图标记与主行动按钮填充（配 #F3EDE2 米白文字）
- **极黑炭墨** `#111111` — 宏大 Oswald 大写展示字标、3px 结构框线、交错靶盘圆环与硬边实墨投影（在 #F3EDE2 上达 WCAG AAA）
- **钢铁工业岩灰** `#4A4E54` — 易读 Space Grotesk 正文、网格注释与印刷技术索引（在 #F3EDE2 上达 WCAG AA+）
- **制图赭黄枢轴** `#D49B27` — 次级蓝图套准圆环、角标校准刻度与赭黄油墨方案
- **印刷标尺石灰** `#C9C0B0` — 海报工作台与规格表内的细微制图网格细分线

## 字体排版
- **工业海报展示窄体** — Oswald（OFL），字重 500/600/700。请自托管字体文件。
- **几何现代主义正文无衬线体** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **套准与网格遥测等宽体** — JetBrains Mono（OFL），字重 400/500/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内构建刀锋般利落的 12 列非对称现代主义网格，以 2px–3px 炭黑框线切分、20px–28px 结构模块内边距及鲜明 68px–92px 纵向区块节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码打造的构成主义几何海报艺术：支持 4 套构成主义构图（斜楔 14°、同心靶盘、正交桁架、阶梯立柱宣言）、实时可编辑文案与斜轴倾角的 3:4 交互式展览海报画布、离线 1200x1600 PNG 导出、4 幅招贴画廊图版以及 3 幅构成主义结构语法图解——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：所有画框、按钮、横梁与输入控制台均严守 0px 粗野建筑直角；纯圆 9999px 仅保留给海报内部的构成主义靶盘与枢轴圆点。（规范档位：`none`）

## 动效语言
- 按钮、构图切换与图录卡片采用利落 180ms cubic-bezier(0.16, 1, 0.3, 1) 硬墨偏移按压回弹。
- 在海报工坊拖动 -15° 至 +15° 轴线滑块时，斜向字体横梁与交错楔形实时丝滑旋转响应。
- 所有区块在首屏绘制即完整可见，严禁使用 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱，并尊重 prefers-reduced-motion。

## 品牌语气
充满动能、建筑感、宣言般凌厉且纯粹现代主义——礼赞斜向几何、结构排版、模数印刷网格与高反差油墨张力，严禁出现政治宣传符号、真实历史人物姓名或公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/constructivist-avant-garde-press · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
