---
name: "3D 高定意式拉杆咖啡机配置器"
name_en: "3D Bespoke Espresso Machine Configurator"
rounded: "full"
colors:
  warm_linen_paper: "#F5EFE6"
  travertine_panel: "#EAE0D1"
  roasted_espresso_ink: "#1E1713"
  umber_slate: "#5E4F45"
  burnished_copper: "#B85324"
  aged_brushed_brass: "#B98B38"
  florentine_forest: "#1D4A3B"
  hairline_warm_stone: "#D4C6B4"
typography:
  display_headings_and_atelier_logotype: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_descriptions_and_material_catalog: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  pressure_telemetry_pid_readouts_prices_and_build_serial_codes: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "桌面端全视口工坊工作室布局（100dvh 分栏：左侧 68% 为交互式 3D 舞台，右侧 420px 为可滚动触感配置坞；顶部 56px 精简导航栏；卡片内边距 16px-20px 搭配 1px 温润石纹分割线）。移动端（< 1024px）切换为清爽纵向堆叠：上方 54vh（最小 360px）3D 舞台衔接下方标签页配置坞，触控目标不小于 44px 且零横向溢出。"
radius: "精密工业仪表圆角体系：12px 外框工作室面板、8px 触感材质色卡与滑块、9999px 胶囊式镜头预设与舞台触发按钮。"
---

# 3D 高定意式拉杆咖啡机配置器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖亚麻纸** `#F5EFE6` — 影棚主背景、页面画布与暖阳工坊基底表面
- **暖洞石面板** `#EAE0D1` — 右侧配置坞卡片、内凹仪表槽与展示石台基色
- **深烘浓缩墨** `#1E1713` — 主标题、高对比度展示排版与深色主操作按钮
- **赭褐石板灰** `#5E4F45` — 次级标签、技术注释与参数读数（在亚麻纸基底上满足 WCAG AA 对比度）
- **锻铜陶土橙** `#B85324` — 主视觉强调色，用于实时萃取压力曲线、核心按钮与激活状态指示
- **复古拉丝黄铜** `#B98B38` — 压力表细节、铭牌镶边、金色油脂指标与奢华金属点缀
- **佛罗伦萨墨绿** `#1D4A3B` — 第二强辨识度古典强调色，用于理想萃取甜区徽章、镜头预设胶囊与釉面机身饰面
- **温润石纹细线** `#D4C6B4` — 1px 建筑感分割线、仪表边框与触感控件轮廓

## 字体排版
- **展示标题与工坊标识** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件、说明文案与材质目录** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **压力遥测、PID 温控读数、价格与定制序列码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端全视口工坊工作室布局（100dvh 分栏：左侧 68% 为交互式 3D 舞台，右侧 420px 为可滚动触感配置坞；顶部 56px 精简导航栏；卡片内边距 16px-20px 搭配 1px 温润石纹分割线）。移动端（< 1024px）切换为清爽纵向堆叠：上方 54vh（最小 360px）3D 舞台衔接下方标签页配置坞，触控目标不小于 44px 且零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL Three.js 工业几何体与 HTML5 Canvas 动态 PBR 贴图（车削木纹、拉丝金属、锤纹紫铜、双模拟压力表盘与实时激光蚀刻黄铜铭牌），搭配利落的 Lucide 图标与 SVG 萃取示波曲线。零外部图片、零 CDN HDRI、零第三方 3D 模型文件。

## 形状与圆角
- 圆角规范：精密工业仪表圆角体系：12px 外框工作室面板、8px 触感材质色卡与滑块、9999px 胶囊式镜头预设与舞台触发按钮。（规范档位：`full`）

## 动效语言
- 在「全局 3/4」「冲煮头特写」「顶部温杯台」「蒸汽与双表」及「内部 X-Ray 透视」镜头预设间切换时采用平滑指数阻尼插值（每帧 lerp 系数约 0.08），用户一旦拖拽环绕即立刻平滑交还控制权。
- 3D 机身持续 60fps 精密机械动画：弹簧蓄力萃取拉杆旋转（0 至 62 度）、双模拟黄铜压力表指针平滑偏转、光泽虎斑浓缩油脂液柱自无底手柄流入双层玻璃杯并带液面上升与榛果色油脂层微光、蒸汽泄压时柔和升腾的半透明蒸汽粒子，以及 X-Ray 锅炉管路内发光流动的热水脉冲。
- 材质色卡、切换胶囊与拉杆控件具备 150ms cubic-bezier(0.22, 1, 0.36, 1) 的轻盈回弹与按压阻尼触感微交互。
- 完整遵循 prefers-reduced-motion：开启减少动态效果时停用待机微旋与蒸汽粒子飘动，但保持手动环绕、瞬时镜头切换、X-Ray 剖面检查与实时遥测完整可用。

## 品牌语气
克制典雅的米兰工业工坊美学——温润、具象、富有机械权威感、精准且克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-bespoke-espresso-machine-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
