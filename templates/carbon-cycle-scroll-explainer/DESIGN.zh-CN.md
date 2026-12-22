---
name: "碳循环滚动科普页"
name_en: "Carbon Cycle Scroll Explainer"
colors:
  night_indigo: "#160F3D"
  dusk_violet: "#3B1F7A"
  horizon_ember: "#FF8A3D"
  deep_teal: "#06535F"
  abyss: "#03252C"
  molten_orange: "#FF6A1A"
  acid_lime: "#C6FF3D"
  glow_cyan: "#5CE1E6"
  ember_pink: "#FF3D7F"
  forest: "#0E6B4A"
  strata_rust: "#7A3A1E"
  strata_umber: "#4A2418"
  coal_black: "#120B0A"
  mist: "#F3EEFF"
  lavender_gray: "#B9B0E0"
typography:
  display_hero_headline_step_titles_section_headings_big_readout_tight_tracking_0_02em_line_height_0_95_for_hero_1_05_for_others: { family: "Bricolage Grotesque (variable)", weights: [700, 800] }
  body_text_card_copy_faq_buttons_18px_desktop_17px_mobile_line_height_1_55: { family: "Atkinson Hyperlegible", weights: [400, 700] }
  numbers_stock_labels_year_counter_illustrative_tags_axis_ticks_uppercase_for_tags_with_0_08em_tracking: { family: "JetBrains Mono", weights: [500] }
spacing: "以 8px 为基准网格。内容最大宽度 1200px，桌面端左右留白 6vw，移动端左右边距 16px。区块之间垂直间距为 160px（桌面端）/ 96px（移动端）。首屏主标题桌面端 112px / 移动端 52px（clamp(52px, 8vw, 112px)）；区块大标题 clamp(36px, 5vw, 64px)；步骤标题桌面端 40px / 移动端 28px。"
radius: "卡片与步骤面板 20px；按钮与胶囊标签全圆角（999px）；滑块轨道 999px；账本柱条 6px。场景本身全幅铺满，无圆角。"
---

# 碳循环滚动科普页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜靛蓝** `#160F3D` — 页面背景、高空区域、卡片填充（悬浮于场景上时为 90% 不透明度）
- **暮色紫罗兰** `#3B1F7A` — 天空渐变中段色标、区块色带、滑块轨道
- **地平余晖橙** `#FF8A3D` — 地平线上方的低空光晕带、太阳圆盘边缘
- **深海青** `#06535F` — 海洋表层、年度账本区块背景
- **深渊暗青** `#03252C` — 深海层、页脚背景
- **熔岩橙** `#FF6A1A` — 人类驱动通量（化石燃料燃烧）粒子与描边、主 CTA 按钮填充、高排放曲线
- **酸柠绿** `#C6FF3D` — 生物圈通量（光合作用）、滑块手柄、当前步骤标记、快速减排曲线、焦点环
- **莹亮青** `#5CE1E6` — 海洋交换粒子、链接、当前路径曲线
- **余烬粉** `#FF3D7F` — 情景实验室中天空升温色调的目标色、净变化条的警示高亮
- **森林绿** `#0E6B4A` — 山丘与树体（树木主体采用森林绿，树冠顶面点缀酸柠绿）
- **岩层锈红** `#7A3A1E` — 上层岩带
- **岩层赭棕** `#4A2418` — 中层岩带
- **煤层炭黑** `#120B0A` — 化石煤层与底层岩带
- **薄雾白** `#F3EEFF` — 深色背景上的正文与标题文字（在午夜靛蓝与深海青上达到 AA+ 对比度）
- **薰衣草灰** `#B9B0E0` — 辅助文字、坐标轴标签、图注说明（在午夜靛蓝上达到 AA 对比度）

## 字体排版
- **展示字体：首屏主标题、步骤标题、区块大标题、核心大号读数。紧凑字距 -0.02em，首屏主标题行高 0.95，其余 1.05。** — Bricolage Grotesque (variable)（OFL），字重 700/800。请自托管字体文件。
- **正文、卡片文案、常见问题、按钮。桌面端 18px / 移动端 17px，行高 1.55。** — Atkinson Hyperlegible（OFL），字重 400/700。请自托管字体文件。
- **数值、储量标签、年份计数器、「示意数据」标签、坐标轴刻度。标签采用全大写并配 0.08em 字距。** — JetBrains Mono（OFL），字重 500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准网格。内容最大宽度 1200px，桌面端左右留白 6vw，移动端左右边距 16px。区块之间垂直间距为 160px（桌面端）/ 96px（移动端）。首屏主标题桌面端 112px / 移动端 52px（clamp(52px, 8vw, 112px)）；区块大标题 clamp(36px, 5vw, 64px)；步骤标题桌面端 40px / 移动端 28px。
- 圆角：卡片与步骤面板 20px；按钮与胶囊标签全圆角（999px）；滑块轨道 999px；账本柱条 6px。场景本身全幅铺满，无圆角。

## 动效语言
- 首屏加载：场景从午夜靛蓝在 600ms 内淡入，随后首屏主标题逐行上浮 24px 并淡入，行间错开 90ms（power3.out，700ms）。粒子从加载伊始即刻启动，不存在静止首帧。
- 粒子时钟：在 flows.ts 中由单个 requestAnimationFrame 循环统一驱动全部通量。每条通量路径在初始化时通过 getPointAtLength 一次性采样为 240 个点（Float32Array）。通量中第 i 个粒子位于 u = (time * speed + i / count) mod 1，渲染为半径 2.5 至 4px 的圆形并带有柔光效果（在通量分组上应用 feGaussianBlur stdDeviation 2 滤镜）。粒子数量 count = clamp(round(value / 3), 3, 44)；速度 speed = 0.05 + value / 1500（每周/秒）。每条引导路径同时以 25% 不透明度、1.5px 线宽、dash 2 6 虚线描边。
- 当叙事区块完全离开视口（IntersectionObserver 检测）或 document.hidden 为 true 时，自动暂停动画循环。
- 镜头调度：一条与叙事轨道绑定（scrub 0.6）的 GSAP 时间线驱动代理对象 {x, y, w, h} 在每一步的关键帧之间补间，并在 onUpdate 中写回场景的 viewBox。具体关键帧详见叙事区块说明。
- 步骤激活：每个步骤面板均绑定 ScrollTrigger（start 'top 60%'，end 'bottom 40%'）；当前激活面板不透明度为 1，非激活面板为 0.3；场景中对应的激活储层在 400ms 内淡入 3px 酸柠绿外发光描边，且储量仪表中对应行同步高亮。
- 工业时代过渡：第二条滚动联动补间在步骤 5 中将 industry 数值从 0 推进至 1；化石燃料燃烧通量的描边宽度由 1px 增至 7px，粒子数量由 3 增至 40，流速提升至 3 倍，同时年份计数器在 1850 至 2025 之间线性插值（取整为完整年份）。
- 滚动计数：步骤 6 中的大气碳储量随滚动从 600 递增至 900（滚动绑定、整数显示、使用 tabular-nums 等宽数字）。
- 当年度账本区块首次进入视口时（仅触发一次），各柱条在 900ms（power2.out）内从 0 增长至目标宽度，行间错开 120ms。
- 情景曲线：拖动滑块时，每次 input 事件都在相邻两个情景的数据点数组之间实时插值重绘预测路径；松手后手柄吸附至最近档位，曲线通过相同的插值逻辑在 500ms（power2.inOut）内平滑过渡到目标情景。核心读数同步补间更新；天空色调变量 --heat（三个档位分别为 0、0.45、1）同步渐变。
- 按钮交互：悬停时上移 2px 且亮度提升 8%；按下时缩放至 0.97。常见问题条目以 280ms 高度过渡展开，加号图标旋转 45 度。
- prefers-reduced-motion 降级：禁用镜头补间与滚动联动。各步骤激活时，viewBox 直接瞬时切换至对应关键帧（分步静态画面）。粒子不做动态飞行，每条通量改以带箭头的静态虚线描边呈现，线宽按通量数值比例缩放。计数器直接显示终值。滑块即时刷新曲线且不做补间。移除加载淡入动画。

## 视觉与图像风格
不使用任何照片或位图。全部画面均由代码绘制为带可见颗粒感的扁平分层矢量图形：在整个场景上方叠加一个 9% 不透明度、mix-blend-mode overlay 的 SVG feTurbulence（baseFrequency 0.9，numOctaves 2）噪点矩形，并在各区块背景中使用同一 SVG 滤镜的 data URL 叠加 CSS 颗粒纹理。图形具备海报质感：轮廓利落、无描边、每个物体最多使用三种色调，除天空与海洋深度外不使用渐变。图标选用 20px、线宽 1.75 的 Lucide 图标，着色为薄雾白或对应通量色。不出现吉祥物、卡通角色、人物、可辨认地标或真实工厂设施；工厂仅为带两根烟囱的通用几何方块。

## 品牌语气
平实、温和而精确。采用短句与具体的取整数值，不制造恐慌，也不对严肃议题开玩笑。海报般鲜明的视觉搭配沉静克制的文字。所有文案均按下方默认值撰写并集中存放在 src/content.ts 中；若变量发生变化，请以相同的篇幅与节奏重写每一条标题、步骤文案、账本行、常见问题解答及数据来源说明，使其完全契合新主题。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/carbon-cycle-scroll-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
