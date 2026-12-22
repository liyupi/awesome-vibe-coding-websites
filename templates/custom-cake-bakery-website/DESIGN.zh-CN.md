---
name: "定制蛋糕烘焙网站"
name_en: "Custom Cake Bakery Website"
colors:
  paper: "#F7F1E8"
  ink: "#30251F"
  cherry: "#A4473C"
  blush: "#EBC9C0"
  sage: "#68735D"
  cream: "#FFFCF7"
typography:
  display_and_brand_wordmark_use_76px_0_98_at_desktop_48px_1_02_on_mobile_weight_600_with_occasional_italic_emphasis: { family: "Fraunces Variable", weights: [500, 600, 700] }
  body_navigation_controls_labels_and_prices_body_17px_1_65_labels_13px_with_modest_tracking: { family: "DM Sans", weights: [400, 500, 600, 700] }
spacing: "采用 8px 基准网格。主容器上限 1280px，桌面端左右内边距 40px，移动端 20px。主要区块垂直内边距桌面端 112px，移动端 72px。表单分组间距 28px，正文行宽控制在 62 个字符以内。"
radius: "照片画框与蛋糕预览舞台使用 18px，表单控件与选项行使用 12px，小标签使用 4px。全圆形仅保留给微小状态圆点与蛋糕上的裱花装饰，不要给所有容器都用全圆角。"
---

# 定制蛋糕烘焙网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F7F1E8` — 主页面背景与充裕的留白空间
- **墨褐** `#30251F` — 标题、正文与深色控件
- **樱桃红** `#A4473C` — 主按钮、选中态、链接与小面积编排点缀
- **腮红粉** `#EBC9C0` — 首屏底板、插画背景与选中项底色晕染
- **鼠尾草绿** `#68735D` — 辅助点缀、装饰花茎与成功反馈
- **奶油白** `#FFFCF7` — 照片衬纸、表单表面与深色按钮文字

## 字体排版
- **展示标题与品牌字标；桌面端 76px/0.98，移动端 48px/1.02，字重 600，偶用斜体强调** — Fraunces Variable（OFL），字重 500/600/700。请自托管字体文件。
- **正文、导航、控件、标签与价格；正文 17px/1.65，标签 13px 配适度字距** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基准网格。主容器上限 1280px，桌面端左右内边距 40px，移动端 20px。主要区块垂直内边距桌面端 112px，移动端 72px。表单分组间距 28px，正文行宽控制在 62 个字符以内。
- 圆角：照片画框与蛋糕预览舞台使用 18px，表单控件与选项行使用 12px，小标签使用 4px。全圆形仅保留给微小状态圆点与蛋糕上的裱花装饰，不要给所有容器都用全圆角。

## 动效语言
- 主要区块标题与内容组使用 Motion whileInView 触发一次性显现：opacity 从 0 到 1，y 从 24 到 0，时长 500ms，同级元素错峰 80ms。
- 当蛋糕选项变化时，仅对受影响的 SVG 蛋糕层或装饰进行 220ms 的交叉淡入与轻柔缩放；预估总价数字采用 120ms 的克制高亮提示，而非滚动计数器。
- 画廊图片在悬停与聚焦时于 450ms 内缩放至 1.03；按钮悬停上移 2px，选中项保持清晰可见的标记且不产生布局位移。
- 订单确认弹窗采用 180ms 的透明度与缩放过渡，复制反馈使用简短 Toast 提示。在 prefers-reduced-motion 下，禁用显现动效、平滑滚动、缩放与非必要过渡。

## 视觉与图像风格
使用素材列表中提供的六张生成写实编排美食摄影图：hero-cake.webp、berry-cake.webp、pistachio-cake.webp、chocolate-cake.webp、citrus-cake.webp 与 cake-making.webp。六张图片均拥有温暖的左侧窗光、柔和阴影、细腻胶片颗粒感、真实奶油霜质感，以及奶油、赤陶、腮红与低饱和鼠尾草绿的统一色调。画面呈现完整蛋糕或近景手作细节，绝不出现人物特写面孔、文字、标识或品牌装饰。定制器中的实时蛋糕则另行采用原创内联 SVG 绘制，几何轮廓干净并带柔和肌理。

## 品牌语气
温暖、具体、笃定且带有一点轻快趣味。谈及蛋糕时使用凝练的感官描写，谈及订购流程时使用清晰务实的说明。避免浮夸宣称、奢侈品陈词滥调以及甜腻的营销套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/custom-cake-bakery-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
