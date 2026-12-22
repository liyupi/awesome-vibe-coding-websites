---
name: "Bento 网格 SaaS 落地页"
name_en: "Bento Grid SaaS Landing Page"
colors:
  cream: "#F6F2EA"
  white: "#FFFFFF"
  sand: "#EFE8DC"
  line: "#E4DCCD"
  line_strong: "#D8CDB9"
  ink: "#1D1B17"
  muted: "#6B6459"
  burnt_orange: "#E8590C"
  burnt_orange_deep: "#C94A08"
  accent_tint: "#FCE6D9"
  avatar_tints: "#EADFCB / #F0DCCF / #DDE3D3 / #E1DDD6"
typography:
  display_hero_headline_section_headings_plan_prices_closing_band_headline: { family: "Fraunces Variable", weights: [400, 500, 600] }
  text_body_nav_buttons_tile_labels_faq: { family: "Inter Variable", weights: [400, 500, 600] }
  numbers_counters_stats_chart_values_kbd_hints_prices_cents_and_units: { family: "Geist Mono", weights: [400, 500] }
spacing: "以 8px 为基准单位。容器最大宽度 1200px，居中对齐，左右内边距 24px（640px 以下为 20px）。区块上下内边距：桌面端 128px、平板端 96px、移动端 72px。区块标题与正文内容间距 56px。Bento 网格间距 16px。卡片内边距 28px（移动端 22px）。字号规范：首屏标题桌面端 76px/1.02、平板端 56px、移动端 42px，Fraunces 500，字距 -0.02em，font-variation-settings 'opsz' 144；区块 H2 桌面端 52px/1.05、移动端 36px，Fraunces 500；正文 17px/1.6 Inter 400；磁贴标题 15px Inter 600；图注 13px Inter 500 muted；眉标 12px Inter 600 大写、字距 0.08em、muted。"
radius: "所有卡片与磁贴统一使用 28px（每块功能磁贴、评价卡与定价卡完全一致）。内部元素如图表槽、命令面板行与输入框为 16px。收尾色带与首屏预览框为 36px。按钮、胶囊标签、开关、选项卡与头像采用全圆角。"
---

# Bento 网格 SaaS 落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油底色** `#F6F2EA` — 页面主背景
- **纯白** `#FFFFFF` — 卡片、功能磁贴与命令面板表面
- **暖沙色** `#EFE8DC` — 次级承托面：首屏预览画框、未激活胶囊轨道、磁贴内嵌槽、快捷键徽标
- **细线灰米** `#E4DCCD` — 卡片 1px 极细边框、分隔线、图表网格线
- **加强细线** `#D8CDB9` — 卡片悬停边框、开关关闭态轨道
- **墨炭** `#1D1B17` — 主文字、高亮定价卡片底色、收尾色带背景、轻提示气泡
- **柔和灰褐** `#6B6459` — 次要文字、说明图注、坐标轴标签
- **焦糖橙** `#E8590C` — 唯一强调色：主按钮、开启态开关、折线描边、高亮数据点、焦点环、首个高亮统计数字。绝不用于大面积背景。
- **深焦糖橙** `#C94A08` — 主按钮悬停与按下状态
- **浅橙晕色** `#FCE6D9` — 眉标圆点光晕、命令面板高亮行、精选评价卡底色、折线面积填充顶部
- **头像柔彩** `#EADFCB / #F0DCCF / #DDE3D3 / #E1DDD6` — 评价墙首字母头像圆底色，按此顺序循环使用，首字母采用墨炭色绘制。

## 字体排版
- **展示标题：首屏主标题、区块大标题、方案价格、收尾色带标题** — Fraunces Variable（OFL），字重 400/500/600。请自托管字体文件。
- **正文文本：正文、导航、按钮、磁贴标签、常见问题** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **数字与代码：计数器、统计数据、图表数值、快捷键提示、价格小数与单位** — Geist Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1200px，居中对齐，左右内边距 24px（640px 以下为 20px）。区块上下内边距：桌面端 128px、平板端 96px、移动端 72px。区块标题与正文内容间距 56px。Bento 网格间距 16px。卡片内边距 28px（移动端 22px）。字号规范：首屏标题桌面端 76px/1.02、平板端 56px、移动端 42px，Fraunces 500，字距 -0.02em，font-variation-settings 'opsz' 144；区块 H2 桌面端 52px/1.05、移动端 36px，Fraunces 500；正文 17px/1.6 Inter 400；磁贴标题 15px Inter 600；图注 13px Inter 500 muted；眉标 12px Inter 600 大写、字距 0.08em、muted。
- 圆角：所有卡片与磁贴统一使用 28px（每块功能磁贴、评价卡与定价卡完全一致）。内部元素如图表槽、命令面板行与输入框为 16px。收尾色带与首屏预览框为 36px。按钮、胶囊标签、开关、选项卡与头像采用全圆角。

## 动效语言
- 滚动显现：各区块直接子元素在 0.5s 内以缓动 [0.22,1,0.36,1] 上浮淡入（opacity 0→1, y 16→0），交错 0.06s；使用 Motion whileInView 配 viewport once，进入视口 20% 时仅触发一次。
- 数字递增：元素 50% 进入视口时触发一次，通过 Motion 的 animate() 在 1.4s easeOut 内从 0 滚动至目标值，配合 Intl.NumberFormat 与等宽数字防止宽度抖动。
- 迷你折线图：进入视口及每次 pointerenter 悬停时，线条通过 stroke-dashoffset 从路径全长过渡至 0 重绘（0.9s easeOut），面积填充在 0.6s 内由 0 淡入至 1。
- 功能磁贴：悬停时 0.25s 内 translateY(-2px)，边框由 #E4DCCD 过渡至 #D8CDB9，阴影由 card 升至 lift。
- 按钮：主按钮悬停加深为 accent-deep，按下缩放至 0.98；主按钮内的 ArrowRight 图标悬停向右微移 3px。
- 开关：滑块使用 Motion 弹簧动画（stiffness 500, damping 32），轨道颜色在 0.2s 内交叉淡变。
- 定价切换：激活态胶囊背景通过共享 Motion layoutId 在选项间滑动；价格数字采用 AnimatePresence mode popLayout 纵向滚动切换，旧值上滑淡出（y 0→-14, opacity →0），新值自下而上滑入（y 14→0），时长 0.3s。
- 手风琴：高度在 0.32s 内以缓动 [0.22,1,0.36,1] 从 0 展开至 auto 并淡入内容，加号图标旋转 45° 变为 ×。
- 命令面板：遮罩 0.15s 淡入，面板在 0.18s 内从 scale 0.96, y 8 过渡至 scale 1, y 0，关闭时反向执行。
- 导航栏：页面滚动超过 8px 后，背景在 0.2s 内由透明过渡为 80% 不透明度的奶油底色加 backdrop-blur 12px，并浮现底部极细边框。
- prefers-reduced-motion：关闭显现与交错动画，计数器直接显示终值，折线图直接完整绘制，价格切换不滚动，手风琴与命令面板瞬间开合，集成图标轮播高亮停止。

## 视觉与图像风格
不使用任何照片或位图。全部图形以代码绘制：内联 SVG 折线图、柱状图、进度圆环与浅色点阵背景，搭配 1.75 描边宽度的 Lucide 图标。品牌徽标为一枚 24px 墨炭色圆角方形（圆角 7），内置三根高度依次为 8、12、16px 的奶油白竖柱，其中最高一根为焦糖橙；徽标右侧接 Fraunces 600 21px 的 [BRAND] 字标。头像为彩色柔底圆圈内的姓名缩写。收尾色带右侧装饰抽象的焦糖橙同心四分之一圆弧（22% 不透明度）。全站不含吉祥物、人物插画或第三方品牌 Logo。

## 品牌语气
从容、朴实而略带温度。短句表达、给出具体数字、不堆砌浮夸词汇、不使用感叹号。读起来像一本做工考究的笔记本，而不是喧闹的驾驶舱。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-grid-saas-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
