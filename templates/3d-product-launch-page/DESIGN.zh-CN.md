---
name: "3D 产品发布页"
name_en: "3D Product Launch Page"
colors:
  void: "#07080B"
  graphite: "#0E1016"
  hairline: "#1C1F27"
  bone: "#ECEAE4"
  ash: "#8A8F9C"
  amber: "#FFB547"
  frost: "#E6F0FF"
  violet: "#9C7CFF"
  rim: "#5C6680"
  light_dynamic: "var(--light), updated from the 3D light color"
typography:
  display_h1_h2_big_spec_numerals: { family: "Space Grotesk", weights: [500, 600] }
  text_body_nav_buttons: { family: "Inter Variable", weights: [400, 500] }
  mono_eyebrows_hud_spec_table_values_chart_labels: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "以 8px 为基准单位。内容网格：12 列、最大宽度 1280px、列间距 24px、两侧内边距 clamp(20px, 5vw, 72px)。字号层级：H1 clamp(56px, 9vw, 148px) / 行高 0.92 / 字距 -0.04em / 字重 500；H2 clamp(36px, 5vw, 72px) / 行高 1.0 / 字距 -0.03em / 字重 500；正文 17px / 行高 1.6、烟灰色、最大宽度 440px；眉标等宽 12px 大写、字距 0.14em、颜色 var(--light)；大号规格数字：Space Grotesk 600、clamp(64px, 8vw, 128px)、等宽数字（tabular）。首屏高 100vh；每个功能章节高 160vh，文案块自章节顶部 30vh 处起排；规格表与预订区块采用自然高度，上下内边距 160px（移动端 96px）。"
radius: "按钮与胶囊 999px。移动端文案卡片、邮箱输入组与 HUD 面板 14px。规格表与分割线为 0（利落直角、仅细线）。"
---

# 3D 产品发布页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空黑 Void** `#07080B` — 页面背景、3D 场景背景与雾效颜色
- **石墨灰 Graphite** `#0E1016` — 移动端文案卡片、输入框背景、72% 不透明度页眉背景
- **极细线 Hairline** `#1C1F27` — 1px 分割线、表格线、边框与非激活章节圆点
- **骨白 Bone** `#ECEAE4` — 主文字、主按钮填充
- **烟灰 Ash** `#8A8F9C` — 正文文案、次级标签、等宽注释
- **琥珀暖光 Amber** `#FFB547` — 光色节点「暖光 Warm」（2700K）；--light 默认值；首屏与预订区块灯光色
- **冰霜白光 Frost** `#E6F0FF` — 光色节点「专注 Focus」（5000K）
- **暮紫夜光 Violet** `#9C7CFF` — 光色节点「夜灯 Night」（环境微光）
- **轮廓冷光 Rim** `#5C6680` — 3D 场景中台灯后方的恒定冷色轮廓光
- **动态光色 --light** `var(--light), updated from the 3D light color` — 全站 UI 强调色：眉标、进度条、激活章节圆点、按钮微光、HUD 色块、焦点环

## 字体排版
- **展示字体（H1、H2、大号规格数字）** — Space Grotesk（OFL），字重 500/600。请自托管字体文件。
- **正文字体（正文、导航、按钮）** — Inter Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽字体（眉标、HUD、规格表数值、图表标签）** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。内容网格：12 列、最大宽度 1280px、列间距 24px、两侧内边距 clamp(20px, 5vw, 72px)。字号层级：H1 clamp(56px, 9vw, 148px) / 行高 0.92 / 字距 -0.04em / 字重 500；H2 clamp(36px, 5vw, 72px) / 行高 1.0 / 字距 -0.03em / 字重 500；正文 17px / 行高 1.6、烟灰色、最大宽度 440px；眉标等宽 12px 大写、字距 0.14em、颜色 var(--light)；大号规格数字：Space Grotesk 600、clamp(64px, 8vw, 128px)、等宽数字（tabular）。首屏高 100vh；每个功能章节高 160vh，文案块自章节顶部 30vh 处起排；规格表与预订区块采用自然高度，上下内边距 160px（移动端 96px）。
- 圆角：按钮与胶囊 999px。移动端文案卡片、邮箱输入组与 HUD 面板 14px。规格表与分割线为 0（利落直角、仅细线）。

## 动效语言
- Lenis 惯性滚动（duration 1.15，expo-out 缓动）与 GSAP ScrollTrigger 同步。
- 滚动驱动的 3D 编排：各区块的 ScrollTrigger（scrub 1.2）在关键帧之间平滑补间同一个共享状态对象，渲染循环逐帧读取该状态。
- 入场文字显现：所有标记 data-reveal 的元素在触发 'top 75%' 时播放一次，从 opacity 0 / translateY(24px) 过渡至 1 / 0，时长 0.9s、缓动 power3.out、错峰 0.08s。
- 首屏加载开场：画布在 1.2s 内自纯黑淡入，同时灯光强度由 0 → 1 渐亮（power2.inOut）。随后于 0.4s 起，H1 各行以 clip-path inset(100% 0 0 0) → inset(0) 在 1.0s 内升起显现，错峰 0.12s。
- 静息生命感（非滚动绑定）：灯头随 sin(t·0.6) 轻柔呼吸摆动 ±1.2°，桌面端相机随鼠标指针缓动偏移至多 ±0.15 单位（lerp 0.05）。
- 每当当前 3D 灯光颜色任一通道变化超过 1/255 时，即时写入 --light CSS 变量，使全站 UI 强调色与台灯光色实时同频变色。
- 页眉底部进度线：scaleX 绑定全局滚动进度，颜色 var(--light)。
- 节律章节 SVG 昼夜曲线：stroke-dashoffset 随章节滚动从全长擦写至 0，同时一枚发光圆点沿路径同步移动。
- 按钮：box-shadow 与 transform 200ms 过渡，悬停叠加 var(--light) 微光并 translateY(-1px)。
- prefers-reduced-motion：禁用 Lenis、滚动擦洗、静息呼吸、微尘漂移与入场动画（内容立即完全可见）。改用 IntersectionObserver（threshold 0.5）在进入各区块时将 3D 状态即时切换至对应关键帧，且仅在状态变化时触发渲染。

## 视觉与图像风格
完全不使用任何位图。唯一主视觉为实时 three.js 场景：一盏石墨金属底座配哑光灯臂的台灯立于指数雾笼罩的近黑地面之上，由自身聚光灯点亮；配有体积光锥、柔光罩泛光光晕、微弱浮尘粒子与地面柔和光斑，背后以冷色轮廓光勾勒机身剪影。其余 UI 图形（品牌圆环标志、箭头、章节圆点、昼夜曲线图、favicon）均由内联 SVG 代码绘制。

## 品牌语气
静谧、自信、精确。简短的陈述式标题、具体可感的数值，禁用感叹号与浮夸营销词。整体气质应如同电影片头字幕与工程数据手册的融合。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-product-launch-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
