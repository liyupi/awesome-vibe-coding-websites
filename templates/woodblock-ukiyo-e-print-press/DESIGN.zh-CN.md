---
name: "浮世绘木版画印制工坊"
name_en: "Woodblock Ukiyo-e Print Press"
rounded: "none"
colors:
  warm_mulberry_washi: "#F4EDE0"
  aged_kozo_stock: "#EAE0CE"
  woodblock_sumi_ink: "#1A1815"
  smoked_charcoal_ink: "#4A453D"
  prussian_indigo: "#1B3B5F"
  vermilion_seal_red: "#C84B31"
  pine_needle_teal: "#3B695B"
  warm_mineral_ochre: "#C99A4E"
  washi_fiber_hairline: "#D5C8B2"
typography:
  woodblock_editorial_display_serif: { family: "Shippori Mincho", weights: [400, 500, 600, 700, 800] }
  printmaker_monograph_body_serif: { family: "Lora", weights: [400, 500, 600] }
  registration_plate_index_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 容器内构建严谨的 12 列日式画廊版式，配利落双墨线版画装裱框、24px–32px 工坊卡片内边距与舒缓的 72px–96px 纵向区块节律（390px 移动端 48px）。"
radius: "利落手裁和纸几何：锐利 0px–2px 版画外框、樱木版面板与方形朱红印章；克制 2px 触感印制按键，杜绝膨胀胶囊圆角。"
---

# 浮世绘木版画印制工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润桑皮和纸** `#F4EDE0` — 主手工楮皮和纸画布，赋予全站温润的植物纤维纸面底色
- **陈年楮皮装裱纸** `#EAE0CE` — 次级套色印制台底面、图录卷宗托盘与工坊尾注页脚带
- **木版松烟墨** `#1A1815` — 主雕版墨线轮廓、权威 Shippori Mincho 标题、双墨线画框与高对比正文（在 #F4EDE0 上达 WCAG AAA）
- **烟熏炭灰墨** `#4A453D` — 易读 Lora 工艺随笔、刻版笔记与矿物颜料说明（在 #F4EDE0 上达 WCAG AA+）
- **普鲁士蓝** `#1B3B5F` — 标志性贝罗林蓝木版颜料、主行动按钮填充（配 #F4EDE0 和纸文字）、层叠海浪与激活态色版标识
- **朱印章红** `#C84B31` — 方形朱红落款印章、朝日圆盘、见当对位标线与第四版套色强调色
- **松针青绿** `#3B695B` — 海岸岬角松叶颜料、山坡阶地中调与第三版植物木版徽章
- **暖矿物赭石** `#C99A4E` — 天空晕染底色、樱木版块色泽、纸灯笼暖光与日光纸韵
- **和纸纤维发丝线** `#D5C8B2` — 精致 1px 结构分隔线、见当辅助线边框与卡片边缘

## 字体排版
- **木版编排展示衬线体** — Shippori Mincho（OFL），字重 400/500/600/700/800。请自托管字体文件。
- **版画专著正文衬线体** — Lora（OFL），字重 400/500/600。请自托管字体文件。
- **对位坐标与图版编号等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内构建严谨的 12 列日式画廊版式，配利落双墨线版画装裱框、24px–32px 工坊卡片内边距与舒缓的 72px–96px 纵向区块节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的木版画视觉艺术：4 幅定制多层内联 SVG 海岸涌浪、杉岭朝霞、松岬晨雾与灯笼栈桥风景图版，均拆分为 4 个独立可开关与平移的套色木版图层，完整呈现晕染渐变、松烟墨线、竖排题签、方形朱印、离线校样 PNG 导出以及 3 幅浮世绘工艺语法图解——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：利落手裁和纸几何：锐利 0px–2px 版画外框、樱木版面板与方形朱红印章；克制 2px 触感印制按键，杜绝膨胀胶囊圆角。（规范档位：`none`）

## 动效语言
- 调节 X/Y 见当对位偏移时采用克制的 240ms cubic-bezier(0.22, 1, 0.36, 1) 墨层叠印淡入与丝滑实时 GPU 平移。
- 支持清脆的四版逐次叠印步进（墨线主版 → 普鲁士蓝 → 赭石与松青 → 朱印落款）配轻微压纸落位，在 prefers-reduced-motion 下瞬时切换。
- 开启顶栏「古筝音效」后，通过 Web Audio API 触发轻柔木质古筝五声拨弦与竹马连擦纸声。
- 所有区块在首屏绘制即完整可见，严禁使用 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱。

## 品牌语气
沉静、严谨、匠心独具且充满纸木触感——致敬樱木雕版、竹马连拓印压强、矿物颜料与见当对位精度，严禁出现任何公历年份或真实艺术家姓名。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/woodblock-ukiyo-e-print-press · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
