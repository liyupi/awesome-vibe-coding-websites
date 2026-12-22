---
name: "电子书销售落地页"
name_en: "Ebook Sales Landing Page"
colors:
  paper: "#FBF7EF"
  cream: "#F3EDE0"
  card: "#FFFFFF"
  ink: "#201B14"
  soft_ink: "#5C544A"
  amber: "#B7521E"
  amber_deep: "#93411A"
  amber_mist: "#F6E4D7"
  rule: "#E7DFCF"
  moss: "#6B7F4F"
  cover_navy: "#223042"
typography:
  display_h1_h2_tier_names_chapter_titles_the_cover_title_italic_pull_quotes_fraunces_warm_ink_serif_with_soft_terminals: { family: "Fraunces", weights: [400, 600] }
  text_and_ui_body_buttons_forms_captions_chapter_metadata_tabular_numerals_for_page_counts_and_prices: { family: "Public Sans", weights: [400, 500, 600] }
spacing: "以 8px 为基准单位。容器最大宽度 1160px，居中对齐，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 clamp(40px, 5.6vw, 68px) Fraunces 600、行高 1.08；H2 clamp(26px, 3.4vw, 40px) Fraunces 600；章节标题 Fraunces 600 21px；导语 Public Sans 400 17.5px / 1.65 90% Ink，最大宽度 54ch；正文 15.5px / 1.7；眉标 Public Sans 600 12px 全大写、字距 0.16em Soft Ink；图注 13px Soft Ink。按钮：高 48px，Public Sans 600 14px；主按钮 Amber 底配 Paper 字，次按钮 Card 底配 1px Ink 边框。输入框：高 48px，1px Rule 边框，Card 底色，聚焦 Amber 边框 + 2px 偏移外环。全局焦点：2px Amber 外轮廓，3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片均为 8px。封面样机与定价卡片为 10px。"
---

# 电子书销售落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **宣纸白 Paper** `#FBF7EF` — 全站页面主背景色。
- **米霜色 Cream** `#F3EDE0` — 交替区块背景（试读条、读者评价）、标签底色、悬停底色。
- **纯白卡片 Card** `#FFFFFF` — 卡片、定价卡片、FAQ 行、表单输入框底色。
- **深墨黑 Ink** `#201B14` — 标题与正文墨色、图标颜色。
- **柔墨灰 Soft Ink** `#5C544A` — 辅助正文、眉标、图注、章节承诺文案。
- **琥珀橙 Amber** `#B7521E` — 主强调色：章节编号、链接、主按钮、高亮定价框边框、星标、焦点轮廓环。
- **深琥珀 Amber Deep** `#93411A` — 主按钮悬停与按压态。
- **浅琥珀雾 Amber Mist** `#F6E4D7` — 选中标签底色、「最受欢迎」徽章背景。
- **细线灰 Rule** `#E7DFCF` — 1px 细分割线、卡片边框、输入框边框。
- **苔藓绿 Moss** `#6B7F4F` — 定价权益勾选图标与信任清单勾选图标。
- **封面海蓝 Cover Navy** `#223042` — 封面书脊、封面正面眉标标签、米霜背景上的深色引文文字。

## 字体排版
- **展示字体：H1、H2、定价档位名、章节标题、封面书名、斜体引文 —— Fraunces，笔触柔和的暖调墨色衬线体** — Fraunces（OFL），字重 400/600。请自托管字体文件。
- **正文与界面字体：正文、按钮、表单、图注、章节元数据；页数与价格使用等宽数字** — Public Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1160px，居中对齐，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 clamp(40px, 5.6vw, 68px) Fraunces 600、行高 1.08；H2 clamp(26px, 3.4vw, 40px) Fraunces 600；章节标题 Fraunces 600 21px；导语 Public Sans 400 17.5px / 1.65 90% Ink，最大宽度 54ch；正文 15.5px / 1.7；眉标 Public Sans 600 12px 全大写、字距 0.16em Soft Ink；图注 13px Soft Ink。按钮：高 48px，Public Sans 600 14px；主按钮 Amber 底配 Paper 字，次按钮 Card 底配 1px Ink 边框。输入框：高 48px，1px Rule 边框，Card 底色，聚焦 Amber 边框 + 2px 偏移外环。全局焦点：2px Amber 外轮廓，3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 8px。封面样机与定价卡片为 10px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显隐入场；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于封面倾斜。整体保持书店般的沉静节奏。
- 入场显隐：被 <Reveal> 包裹的区块初始状态为 opacity 0、translateY(14px)，进入视口 15% 时以 700ms --ease-out 落位（Motion whileInView，仅一次）。同级元素错峰 70ms。
- 首屏：封面样机从 rotateY(-40deg) opacity 0 在 900ms 内旋转落位至静置姿态；H1 文本行上浮 12px；信任清单最后淡入。
- 封面倾斜：指针在首屏移动时按配置插值旋转；移出后 300ms 平滑回弹至静置姿态。
- 章节目录：各行按序显隐；悬停时琥珀色章节编号上浮 2px，标题下方滑出 24px 琥珀色下划线。
- 试读表单：提交后表单以 260ms 交叉淡入淡出切换为确认勾选提示行；底部说明小字保持常驻可见。
- 读者评价：卡片以 60ms 错峰显隐；首次进入视口时星标按 40ms 间隔逐一填满琥珀色。
- 定价方案：高亮推荐档位悬停时上浮 6px；权益勾选图标在首次入视口时以 SVG 描边方式绘出。
- 常见问题：折叠行以 240ms 高度缓动展开；加号图标旋转 45deg 变为叉号。
- 链接：.link-draw 在悬停与 focus-visible 时用 260ms 展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭倾斜、入场旋转、星标与勾选描边动画；内容直接处于静止就绪状态；保留色彩与边框悬停反馈。结合 index.css 中的 CSS @media 与 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
四张专为本模板创作的同系列暖调编辑风格摄影图：米霜与琥珀色系、柔和自然光、纸张质感。封面底图为抽象层叠纸艺几何图形，不含可读文字——书名与作者名通过 CSS 排印在样机上以响应变量。作者肖像为 AI 生成的虚构人物（一位四十多岁在书桌前写作的女性，自然工作状态，不与任何真实人物相似）。所有照片不含 Logo、可读文字或品牌标识；其余照片不含人物。每张照片 object-fit cover、8px 圆角；置于 Paper 背景上的照片加 1px Rule 描边。图标仅用 lucide-react，描边宽度 1.75。favicon 与星标行为手绘 SVG。

## 品牌语气
温暖、质朴而笃定，就像一本精装书的版权页。拒绝浮夸词藻，不用「释放潜能」之类的营销套话，每一屏最多留一句冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ebook-sales-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
