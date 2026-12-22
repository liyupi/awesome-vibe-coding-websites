---
name: "陶瓷商店产品页"
name_en: "Ceramics Shop Product Page"
colors:
  bone: "#F4EFE6"
  paper: "#FBF8F3"
  sand: "#E3D8C6"
  ink: "#2B2420"
  muted: "#6E625A"
  terracotta: "#B4532F"
  terracotta_dark: "#9A4426"
  clay_foot: "#C8A27C"
  coffee: "#3B2418"
  glaze_oat: "#E6D9C2"
  glaze_ember: "#B4573A"
  glaze_moss: "#7A8260"
  glaze_tide: "#5B7380"
  glaze_coal: "#3A3330"
typography:
  display_product_name_section_headings_prices_big_rating_number_story_statement: { family: "Fraunces Variable", weights: [400, 500] }
  text_body_ui_labels_buttons_nav_captions: { family: "Inter Variable", weights: [400, 500, 600] }
spacing: "8px 基础网格。容器最大宽度 1240px 居中，移动端水平内边距 24px，1024px 及以上为 40px。区块上下内边距桌面端 112px、移动端 72px。卡片内边距 28px（移动端 20px）。网格间距 24px，首屏双栏间距 64px。字阶规范：H1 产品名 Fraunces 500，桌面端 48px/1.05、移动端 36px，字距 -0.02em，font-variation-settings 'opsz' 96, 'SOFT' 50；区块 H2 Fraunces 400，桌面端 40px/1.1、移动端 30px；卡片标题 Fraunces 500 22px；正文 Inter 400 16px/1.65；小标签 Inter 500 12px 大写、字距 0.12em，颜色「柔和褐」。"
radius: "画廊展台 28px；卡片、手风琴面板与购物车缩略图 20px；画廊缩略图 14px；按钮、步进器、色卡、角标与轻提示为全圆角（9999px）。购物车抽屉外边缘无圆角。"
---

# 陶瓷商店产品页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **骨白** `#F4EFE6` — 页面背景
- **宣纸白** `#FBF8F3` — 卡片、画廊展台、购物车抽屉与手风琴面板
- **细沙** `#E3D8C6` — 1px 细边框、分隔线、公告栏、评分条底轨与缩略图边框
- **焦墨** `#2B2420` — 主文字、页脚背景、选中色卡外环与轻提示背景
- **柔和褐** `#6E625A` — 次要文字、图注与元信息
- **赤陶红** `#B4532F` — 唯一强调色：主按钮、星级评分、进度填充、链接悬停态与购物车角标
- **深赤陶** `#9A4426` — 主按钮悬停与按压态
- **素胎足** `#C8A27C` — 每件 SVG 器物底部的未施釉胎足带（阴影侧 #A88560）
- **咖啡液** `#3B2418` — SVG 渲染中咖啡杯与分享壶内的液面颜色
- **燕麦釉** `#E6D9C2` — 釉色色卡：高光 #F6EFE2、基色 #E6D9C2、暗部 #BFAE90
- **余烬釉** `#B4573A` — 釉色色卡（默认选中）：高光 #D98A68、基色 #B4573A、暗部 #7E3622
- **青苔釉** `#7A8260` — 釉色色卡：高光 #A3AA86、基色 #7A8260、暗部 #535A40
- **潮汐釉** `#5B7380` — 釉色色卡：高光 #8DA3AE、基色 #5B7380、暗部 #3C4F59
- **炭黑釉** `#3A3330` — 釉色色卡：高光 #6A5F59、基色 #3A3330、暗部 #1F1A18

## 字体排版
- **展示标题：产品名、区块标题、价格、大号评分数字与工坊宣言** — Fraunces Variable（OFL），字重 400/500。请自托管字体文件。
- **正文文本：段落、UI 标签、按钮、导航与图注** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。容器最大宽度 1240px 居中，移动端水平内边距 24px，1024px 及以上为 40px。区块上下内边距桌面端 112px、移动端 72px。卡片内边距 28px（移动端 20px）。网格间距 24px，首屏双栏间距 64px。字阶规范：H1 产品名 Fraunces 500，桌面端 48px/1.05、移动端 36px，字距 -0.02em，font-variation-settings 'opsz' 96, 'SOFT' 50；区块 H2 Fraunces 400，桌面端 40px/1.1、移动端 30px；卡片标题 Fraunces 500 22px；正文 Inter 400 16px/1.65；小标签 Inter 500 12px 大写、字距 0.12em，颜色「柔和褐」。
- 圆角：画廊展台 28px；卡片、手风琴面板与购物车缩略图 20px；画廊缩略图 14px；按钮、步进器、色卡、角标与轻提示为全圆角（9999px）。购物车抽屉外边缘无圆角。

## 动效语言
- 动效库采用 Motion（motion/react），全局缓动曲线 [0.22, 1, 0.36, 1]。
- 滚动显现：各区块标题与卡片从 y 24px、opacity 0 缓动上浮至 1，时长 700ms，使用 whileInView（once: true，amount: 0.2）。网格内卡片依次错开 80ms。
- 釉色切换：--glaze-hi/base/lo 自定义属性以 600ms ease 平滑过渡，全页器物同步换色。「釉色 —」旁的釉色名称以 200ms 交叉淡入淡出。
- 画廊视角切换：使用 AnimatePresence 交叉淡入淡出，叠加 scale 0.98→1，时长 300ms。
- 热气动效：套组视角与滤杯视角的滤杯和分享壶上方各绘制三条波浪状 SVG 路径，每条在 6s 循环内向上位移 translateY 0→-28px、透明度由 0→0.55→0，延迟分别为 0s、2s 与 4s；描边 #FFFFFF、宽 6、圆头端点（linecap round），施加 feGaussianBlur stdDeviation 2 模糊。
- 悬停微抬：卡片在 200ms 内 translateY -4px 并由 shadow-soft 切换为 shadow-lift；色卡放大至 1.08；缩略图边框加深至 40% 不透明度的「焦墨」。
- 加入购物车：按钮标签在 150ms 交叉切换为 Check 图标加「已加入」并维持 1.4s，随后自动打开购物车抽屉。
- 购物车抽屉：面板以 380ms 从 x 100%→0 滑入；遮罩在 250ms 内淡入至 rgba(43,36,32,0.4) 并带 2px 背景模糊。新增条目平滑展开高度与透明度，移除条目以 250ms 布局动画收起。
- 每当小计变化时，免运费进度条宽度以 500ms 动画过渡。
- 评分分布条滚动入视口时从 0 增长至目标宽度，耗时 900ms，每条错开 60ms。
- 手风琴内容高度以 280ms 自动过渡，右侧 Plus 图标旋转 45° 化作关闭符号。
- 轻提示在底部居中以 250ms 上浮 16px 并淡入，停留 3s 后淡出。
- prefers-reduced-motion: reduce（同时使用 useReducedMotion 与 CSS 媒体查询检测）：禁用位移与缩放动画、隐藏热气路径、釉色与画廊视角切换即时生效、抽屉仅用 150ms 纯透明度淡入、评分分布条直接以满宽渲染。

## 视觉与图像风格
全站零位图。每幅产品图均为统一工艺构建的原创内联 SVG（viewBox 0 0 800 800）：单件器物为简洁轮廓路径，填充 url(#glazeGrad) 水平线性渐变（0% var(--glaze-hi)、45% var(--glaze-base)、100% var(--glaze-lo)）。釉面在距底部约 18%（自顶向下约 82%）处以手绘波浪「浸釉线」收止，下方露出 #C8A27C 素胎足带（暗面 #A88560）。通过 speckle 滤镜叠加细密深色铁点（feTurbulence fractalNoise baseFrequency 0.85、numOctaves 2，再经 feColorMatrix 筛出稀疏透明阈值，着色 #3A2A20，35% 不透明度，裁剪于釉面区域内）。每只器口沿唇缘有一道 1.5px 50% 不透明度白色高光，器身带一条经模糊处理的 18% 不透明度细长竖向高光。每件器物底部坐落于柔和接地阴影椭圆（18% 焦墨，模糊 14px）。器型均为原创通用形态：滤杯为平滑微凸圆锥配卷边口沿、平整圆形底托与右侧半圆环形小耳柄，不含螺旋肋纹或标志性开孔；分享壶为圆腹壶身配短嘴拉口与收窄颈部；咖啡杯为略带锥度的无柄矮杯。画廊展台背景由中心 #FBF8F3 向边缘 #EFE7DA 呈径向渐变。全页覆盖一层固定全屏纸纹叠层（feTurbulence baseFrequency 0.9、numOctaves 2、mix-blend-mode multiply、不透明度 0.05、pointer-events none）。买家头像为对应釉色浅底圆形首字徽标，不包含任何人脸、真人、实物照片或商标。

## 品牌语气
宁静、温润、朴实自然，仿佛陶艺师在市集摊位前娓娓道来自己的作品。短句为主，多用具体数字（ml、cm、°C、天数），杜绝浮夸营销词与感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ceramics-shop-product-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
