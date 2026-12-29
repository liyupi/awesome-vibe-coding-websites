---
name: "北欧雪松地热疗愈圣殿"
name_en: "Nordic Cedar Thermal Sanctuary"
rounded: "full"
colors:
  mist_limestone: "#F3F1EC"
  warm_birch_plaster: "#EAE5DC"
  smoked_cedarwood: "#7C5840"
  thermal_moss: "#4E6254"
  glacial_fjord_slate: "#3F5D6B"
  slate_charcoal: "#222524"
  weathered_stone_ink: "#525754"
  limestone_hairline: "#D9D3C7"
typography:
  scandinavian_editorial_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  calm_architectural_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  thermal_cycle_timer_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 容器内构建舒展的 12 列北欧建筑韵律，留足日光留白、28px–36px 沉静卡片内边距与从容 80px–108px 纵向呼吸间距（390px 移动端 52px）。"
radius: "温润手工刨木有机几何：柔和 8px–12px 木石界面卡片、纯圆 9999px 热力进度环与内敛 6px 触感仪式按钮。"
---

# 北欧雪松地热疗愈圣殿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晨雾石灰岩** `#F3F1EC` — 主浅色天然石灰岩画布，营造通透沉静的北欧日光呼吸感
- **温润白桦灰泥** `#EAE5DC` — 次级浴室卡片、疗愈规划工作台面与宁静浴场页脚底色
- **烟熏雪松木** `#7C5840` — 主原木建筑强调色、桑拿阶段标识、雪松格栅纹样与主行动按钮填充（配 #F3F1EC 石灰岩文字）
- **温泉苔绿** `#4E6254` — 草本蒸汽香氛强调色、桉叶与银桦点缀、静憩阶段圆环与激活态音效徽章
- **冰川峡湾岩蓝** `#3F5D6B` — 6°C 冰浴阶段强调色、峡湾水面倒影与冷热温差刻度
- **板岩炭黑** `#222524` — 主高对比 Cormorant Garamond 展示标题与沉稳正文墨色（在 #F3F1EC 上达 WCAG AAA）
- **风化石墨灰** `#525754` — 柔和 Plus Jakarta Sans 仪式指引、香氛手记与浴场礼仪文字（在 #F3F1EC 上达 WCAG AA+）
- **石灰岩发丝线** `#D9D3C7` — 细腻 1px 石材接缝、卡片细边与柔和建筑分隔线

## 字体排版
- **北欧编排展示衬线体** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **沉静建筑正文无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **温度与循环计时等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内构建舒展的 12 列北欧建筑韵律，留足日光留白、28px–36px 沉静卡片内边距与从容 80px–108px 纵向呼吸间距（390px 移动端 52px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码打造的北欧建筑氛围视觉：飘散大气蒸汽丝缕 HTML5 Canvas 首屏背景、悬立峡湾雾水之上的定制内联 SVG 海岸雪松桑拿亭、随草本香氛变幻蒸汽色调的玄武岩炉石水勺交互器皿、4 幅建筑浴室线稿平面图以及 3 幅北欧水疗材质语法图解——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：温润手工刨木有机几何：柔和 8px–12px 木石界面卡片、纯圆 9999px 热力进度环与内敛 6px 触感仪式按钮。（规范档位：`full`）

## 动效语言
- 60fps 大气蒸汽丝缕 HTML5 Canvas 首屏背景在石灰岩底面上徐徐飘升；在 prefers-reduced-motion 下平滑定格为静雾氛围。
- 热力阶段切换、草本香氛蒸汽色韵过渡与圆形 SVG 计时弧推进均采用舒缓的 320ms cubic-bezier(0.22, 1, 0.36, 1) 缓动。
- 开启顶栏「圣殿音效」后，通过 Web Audio API 触发如耳语般轻柔的泼水热石蒸气声与五声风铃泛音。
- 所有区块在首屏绘制即完整可见，严禁使用 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱。

## 品牌语气
从容、修复感、回归自然元素且充满建筑宁静感——植根天然石材、油润雪松、清冽海风、草本蒸汽与舒缓呼吸节奏，严禁出现任何公历年份或真实水疗品牌名。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/nordic-cedar-thermal-sanctuary · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
