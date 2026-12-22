---
name: "时尚在线商店"
name_en: "Fashion Online Store"
colors:
  warm_white: "#FAF7F1"
  bone: "#F2EDE3"
  linen: "#E9E2D4"
  card: "#FFFFFF"
  ink: "#1C1A17"
  ink_soft: "#4A4640"
  taupe: "#8C857A"
  rule: "#DED6C6"
  ochre: "#A97C2F"
  ochre_deep: "#8C6623"
  olive_gray: "#6F7263"
typography:
  display_h1_h2_h3_product_names_prices_in_large_sizes_the_wordmark: { family: "Playfair Display", weights: [500, 600] }
  text_and_ui_body_eyebrows_letterspaced_caps_buttons_nav_forms_captions_all_money_font_variant_numeric_tabular_nums: { family: "Figtree", weights: [400, 500, 600] }
spacing: "8px 基准网格。容器最大宽度 1280px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字阶：H1 clamp(44px, 6.6vw, 96px) Playfair 500，行高 1.02；H2 clamp(32px, 4vw, 56px) Playfair 500；H3 24px Playfair 600；标题中的斜体短语采用 Playfair 500 斜体（在 content.ts 中以 *星号* 标注并渲染为 <em>）；导语 Figtree 400 18px / 1.7 墨黑 88%；正文 Figtree 400 16px / 1.7（最大宽度 64ch）；眉标 Figtree 600 12px 全大写、字距 0.22em 灰褐；图注 Figtree 400 13px 灰褐。按钮：高 52px，内边距 0 30px，Figtree 600 13px 全大写字距 0.16em；主按钮墨黑底配暖白字；次按钮 1px 墨黑边框配墨黑字；小按钮高 38px。输入框：高 52px，1px 细线灰边框，纯白卡片底，16px Figtree，聚焦边框墨黑。全局焦点环：2px 赭金描边、3px 偏移。"
radius: "卡片、按钮、输入框、芯片、照片、抽屉与结账面板统一 2px 圆角——近乎方正。999px 仅用于购物车角标、色板外环、状态圆点与小圆点标识。"
---

# 时尚在线商店 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白** `#FAF7F1` — 全站页面主背景。
- **骨白** `#F2EDE3` — 交替区块背景（材质带、编辑专栏）、悬停填充与图片衬底。
- **亚麻米** `#E9E2D4` — 筛选芯片、次要表面与尺码表斑马纹底色。
- **纯白卡片** `#FFFFFF` — 卡片、输入框、购物车抽屉与结账面板。
- **墨黑** `#1C1A17` — 标题与正文、主按钮填充与图标颜色。
- **柔墨灰** `#4A4640` — 深色抽屉/面板表面与页脚背景。
- **灰褐** `#8C857A` — 次要文字、图注、眉标与无货尺码（45% 不透明度）。
- **细线灰** `#DED6C6` — 1px 细分隔线、卡片边框、输入框边框与分割线。
- **赭金** `#A97C2F` — 唯一强调色：折扣标记、选中色板圆环、焦点环、免运费进度条填充与划线价标识。
- **深赭金** `#8C6623` — 赭金悬停态与徽章文字。
- **橄榄灰** `#6F7263` — 沉静的辅助色：「现货」圆点、材质勾选与可持续说明。

## 字体排版
- **展示字体：H1、H2、H3、商品名称、大号价格与文字标志** — Playfair Display（OFL），字重 500/600。请自托管字体文件。
- **正文与界面：正文、眉标（宽字距大写）、按钮、导航、表单、图注及所有金额（font-variant-numeric tabular-nums）** — Figtree（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格。容器最大宽度 1280px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字阶：H1 clamp(44px, 6.6vw, 96px) Playfair 500，行高 1.02；H2 clamp(32px, 4vw, 56px) Playfair 500；H3 24px Playfair 600；标题中的斜体短语采用 Playfair 500 斜体（在 content.ts 中以 *星号* 标注并渲染为 <em>）；导语 Figtree 400 18px / 1.7 墨黑 88%；正文 Figtree 400 16px / 1.7（最大宽度 64ch）；眉标 Figtree 600 12px 全大写、字距 0.22em 灰褐；图注 Figtree 400 13px 灰褐。按钮：高 52px，内边距 0 30px，Figtree 600 13px 全大写字距 0.16em；主按钮墨黑底配暖白字；次按钮 1px 墨黑边框配墨黑字；小按钮高 38px。输入框：高 52px，1px 细线灰边框，纯白卡片底，16px Figtree，聚焦边框墨黑。全局焦点环：2px 赭金描边、3px 偏移。
- 圆角：卡片、按钮、输入框、芯片、照片、抽屉与结账面板统一 2px 圆角——近乎方正。999px 仅用于购物车角标、色板外环、状态圆点与小圆点标识。

## 动效语言
- 缓动曲线：--ease-out 为 cubic-bezier(0.22, 0.61, 0.36, 1)，用于显现、抽屉与页面动效；--ease-io 为 cubic-bezier(0.65, 0, 0.35, 1)，用于筛选、手风琴与结账步骤。轻柔克制——短位移、长时值。
- 显现动画：包裹在 <Reveal> 中的区块初始为 opacity 0、translateY(14px)，可见度达 15% 时（Motion whileInView，viewport once）以 800ms --ease-out 落定，同级元素按 index 属性错峰 90ms。
- 首屏动画：形象大片在 2800ms --ease-out 内从 1.05 缩放至 1.0；滚动时纵向平移 0% 至 8%（Motion useScroll，offset ['start start', 'end start']）。H1 各行从 translateY(20px) 错峰 150ms 上升；眉标淡入时字距从 0.3em 收敛至 0.22em。
- 商品卡片：悬停时在 500ms 内交叉淡变至备用图（双图叠放切换透明度），商品名称右缩进 4px，选购页卡片底缘向上淡入「快速加购 +」行。
- 网格筛选：商品卡片使用 Motion layout 配合 AnimatePresence mode 'popLayout'；离场卡片在 220ms 内缩放至 0.97 并位移 8px 淡出，留存卡片以 420ms --ease-io 顺滑重排；件数统计交叉淡变。
- 购物车抽屉：墨黑遮罩在 300ms 内淡入至 40%；抽屉以 420ms --ease-out 从右侧滑入（x 100% → 0），关闭时以 300ms 反向滑出。加入商品时页眉角标在 400ms 内缩放 1 → 1.3 → 1，同时一枚「+1」小芯片在 600ms 内从加购按钮飘向购物袋并淡出。数量增减时小计金额在 300ms 内平滑计数。免运费进度条以 600ms --ease-io 填充，跨过门槛时提示语交叉淡变为「本次订单已享免运费。」
- 结账步骤：以 300ms --ease-io 配合 14px 水平位移交叉淡变（AnimatePresence mode 'wait'）。下单成功页：订单号在 800ms 内逐字符键入，勾选圆章在 600ms 内描边绘出。
- 尺码指南手风琴：高度从 0 到 auto、透明度从 0 到 1，耗时 340ms --ease-io；Plus 图标旋转 45 度化作 X；表格行以 40ms 错峰显现。
- 色板与尺码：切换颜色时通过 Motion layoutId 将 2px 赭金圆环平滑移至新色板；无货尺码显示斜向删除线，点击时以 3px 轻抖拒绝。
- 页眉：位于首页首屏上方时呈透明底配暖白文字；向下滚动超过 40px 后，以 250ms 过渡为 95% 暖白底、10px 背景模糊、墨黑文字与 1px 细线灰边框。其余页面初始即呈实底。
- 文字链接：.link-draw 在悬停与 focus-visible 时，以 300ms 将 1px currentColor 下划线宽度从 0% 延展至 100%。
- prefers-reduced-motion: reduce — 禁用图片缩放与视差、H1 上升、飘动「+1」、数字计数、逐字键入与布局动画（直接静止呈现）。保留悬停变色与边框变化。在 index.css 中结合 CSS @media 与组件内 Motion useReducedMotion 实现。

## 视觉与图像风格
仅使用静奢棚拍风格真实摄影，六张图片围绕同一基调为本模板定制：暖白柔和光影、骨白与墨黑色系，以人台、衣架、晾衣绳与叠放针织呈现成衣细节——严禁出现人物、人脸、手部或可辨认身体。画面内不出现可读文字或标志（洗水标保持空白）。每张照片均使用 object-fit cover 并遵循「素材」给定的 object-position，2px 圆角，无阴影；暖白底上的照片加 1px 细线灰描边。图注采用 Figtree 13px 灰褐。用代码绘制：网站图标、文字标志（纯字体）、尺码表、色板圆环、免运费进度条、勾选圆章以及中性结账支付示意行（自绘通用卡片与芯片几何图形，绝不模仿任何真实支付品牌标志）。图标仅用 lucide-react，描边宽度 1.5。

## 品牌语气
沉静而具体，如同一张精致的成衣洗水标。句式短促，写明真实的面料克重与洗护事实，不堆砌浮夸修饰词，不使用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fashion-online-store · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
