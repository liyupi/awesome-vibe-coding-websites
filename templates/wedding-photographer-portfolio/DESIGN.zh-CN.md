---
name: "婚礼摄影师作品集"
name_en: "Wedding Photographer Portfolio"
colors:
  ink_black: "#141311"
  charcoal: "#1D1B18"
  graphite: "#2A2723"
  bone: "#E9E4DA"
  milk: "#F5F2EA"
  smoke: "#9A938A"
  brass: "#C0A268"
  brass_deep: "#A08549"
  fern: "#7E8F7A"
typography:
  display_h1_h2_wedding_titles_the_wordmark_wide_caps_prices_in_large_sizes_frame_numbers: { family: "Italiana", weights: [400] }
  text_and_ui_body_small_caps_labels_font_feature_smcp_or_uppercase_letterspaced_buttons_forms_captions_numbers_font_variant_numeric_tabular_nums: { family: "Manrope", weights: [400, 500, 700] }
spacing: "以 8px 为基准单位。容器最大宽度 1240px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 120px、1024px 以下 88px、640px 以下 72px——让画廊充分呼吸。字阶规范：H1 clamp(52px, 8vw, 108px) Italiana 400 大写，letter-spacing 0.08em，line-height 1.0；H2 clamp(34px, 4.6vw, 60px) Italiana 400 大写 letter-spacing 0.06em；H3 26px Italiana 400；导语 Manrope 400 18px / 1.7，骨白 88% 不透明度；正文 Manrope 400 15.5px / 1.75（最大行宽 62ch）；眉标 Manrope 700 11px 大写 letter-spacing 0.28em 烟灰，两侧配 32px × 1px 50% 不透明度黄铜细线；图注 Manrope 400 13px 烟灰。按钮：高度 52px，左右内边距 30px，Manrope 700 12px 大写 letter-spacing 0.22em。主按钮：骨白填充、墨黑文字。次按钮：1px 骨白/40% 边框、骨白文字（悬停边框变为黄铜）。输入框：高度 52px，1px 骨白/25% 边框，炭灰填充，骨白文字，聚焦时边框变为黄铜。全局焦点环：2px 黄铜外轮廓，3px 偏移。宽银幕画框装饰：画面四周带 1px 骨白/15% 细框，仅在悬停时呈现 8px 内缩的乳白/10% 轻纱遮罩。"
radius: "卡片、按钮、输入框、标签、画框与咨询面板统一采用 4px——呼应胶片画幅边角。仅档期状态圆点与灯箱页码胶囊使用 999px。"
---

# 婚礼摄影师作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨黑** `#141311` — 所有页面的主背景、灯箱外框与页脚底色。
- **炭灰** `#1D1B18` — 交替区块背景、暗底卡片与咨询表单面板底色。
- **石墨** `#2A2723` — 暗面悬停底色、推荐套系卡片填充色与细线分区底块。
- **骨白** `#E9E4DA` — 暗底主文字：大标题、正文、深底主按钮底色。
- **乳白** `#F5F2EA` — 照片遮幅条上的文字、灯箱图注与反色强调。
- **烟灰** `#9A938A` — 次要文字、小型大写标签、图注以及不可选日期（50% 不透明度）。
- **黄铜** `#C0A268` — 唯一主强调色：眉标文字、细分割线、价格数字、选中态、焦点环与已约日期标记。
- **深黄铜** `#A08549` — 黄铜悬停态、主按钮按下态与链接下划线。
- **蕨绿** `#7E8F7A` — 克制的第二辅助色：空闲档期勾选图标、「档期开放」提示与下一篇故事箭头悬停色。

## 字体排版
- **展示字体：H1、H2、婚礼场次标题、宽字距字标、大号价格数字与画面编号** — Italiana（OFL），字重 400。请自托管字体文件。
- **正文与界面字体：正文、眉标标签（font-feature 'smcp' 或大字距大写）、按钮、表单、图注、数字（font-variant-numeric tabular-nums）** — Manrope（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1240px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 120px、1024px 以下 88px、640px 以下 72px——让画廊充分呼吸。字阶规范：H1 clamp(52px, 8vw, 108px) Italiana 400 大写，letter-spacing 0.08em，line-height 1.0；H2 clamp(34px, 4.6vw, 60px) Italiana 400 大写 letter-spacing 0.06em；H3 26px Italiana 400；导语 Manrope 400 18px / 1.7，骨白 88% 不透明度；正文 Manrope 400 15.5px / 1.75（最大行宽 62ch）；眉标 Manrope 700 11px 大写 letter-spacing 0.28em 烟灰，两侧配 32px × 1px 50% 不透明度黄铜细线；图注 Manrope 400 13px 烟灰。按钮：高度 52px，左右内边距 30px，Manrope 700 12px 大写 letter-spacing 0.22em。主按钮：骨白填充、墨黑文字。次按钮：1px 骨白/40% 边框、骨白文字（悬停边框变为黄铜）。输入框：高度 52px，1px 骨白/25% 边框，炭灰填充，骨白文字，聚焦时边框变为黄铜。全局焦点环：2px 黄铜外轮廓，3px 偏移。宽银幕画框装饰：画面四周带 1px 骨白/15% 细框，仅在悬停时呈现 8px 内缩的乳白/10% 轻纱遮罩。
- 圆角：卡片、按钮、输入框、标签、画框与咨询面板统一采用 4px——呼应胶片画幅边角。仅档期状态圆点与灯箱页码胶囊使用 999px。

## 动效语言
- 缓动曲线：进场显现与灯箱使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；咨询步骤切换与 FAQ 展开使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。缓慢、沉稳、富有电影感——绝无弹跳。
- 元素显现：由 <Reveal> 包裹的区块初始为 opacity 0、translateY(20px)，当 12% 进入视口时在 900ms 内按 --ease-out 平滑归位（Motion whileInView，viewport once）。同级元素按 90ms 依次错峰（index 属性）。
- 首屏英雄区：全出血画面在 3000ms 内按 --ease-out 从 1.06 缓慢缩放至 1.0，同时底部渐变升起；字标字符以 40ms 错峰渐显；眉标两侧的黄铜细线自中心向外舒展绘制。页面滚动时照片产生 0 至 10% 的视差位移，遮罩不透明度渐增至 55%（Motion useScroll，offset ['start start', 'end start']）。
- 婚礼卡片：悬停时照片放大至 1.03，底部遮幅图注条自下缘滑升，地点与季节眉标在 400ms 内由烟灰提亮为骨白。卡片左上角的编号（「01」）交叉淡换为 ArrowUpRight 图标。
- 故事画面：每幅画面随滚动自 opacity 0 向上轻升 12px 显现；全出血画面落位时同步由 1.03 缩回 1.0。图注在对应画面显现 200ms 后淡入。
- 全屏灯箱：以 200ms 渐显至 96% 不透明度的墨黑幕布；切换照片时以 500ms --ease-io 交叉淡化并伴随细腻的 8px 缩放定格；计数器与图注仅淡入一次。支持左右方向键切换、Escape 关闭，关闭后焦点自动回归触发该灯箱的画框。减弱动态模式下采用瞬时切换。
- 套系卡片：推荐档位向上抬升 8px 并配 1px 黄铜边框；悬停时价格不做跳动计数，仅将小型大写备注平滑淡换为交付清单首行。
- 预约咨询：档期校验触发 600ms「查询中」状态（三枚脉冲圆点），随后给出反馈——空闲日期显示蕨绿勾选与「该日期档期开放」，已约日期显示黄铜圆圈与「该日已被预订——次周档期开放」。提交表单后表单滑出、SentCard 卡片滑入（上移 16px，320ms --ease-io，AnimatePresence mode 'wait'）。
- FAQ 手风琴：高度自 0 展开至 auto，opacity 0 至 1，耗时 340ms --ease-io；右侧 Plus 图标旋转 45 度化作 X。
- 顶部导航栏：位于英雄区照片上方时保持透明、乳白文字并带底部过渡渐变；滚动超过 40px 后在 250ms 内过渡为 88% 不透明度墨黑底、backdrop-filter blur(12px) 与骨白文字。字标始终居中，导航项分居左右两侧。
- 链接下划线：.link-draw 类在悬停与 focus-visible 时于 300ms 内将 1px 黄铜下划线自 0% 延展至 100%。
- prefers-reduced-motion: reduce — 关闭英雄区缩放与视差、字母错峰、画面缩放、灯箱交叉淡化（改为即时切换）、脉冲点及计数相关动效。保留色彩与边框悬停反馈。在 index.css 中使用 CSS @media 并在组件中结合 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
仅使用真实摄影风格图像，保持统一电影质感，全部六张均为本模板同组拍摄风格定制：自然环境光、深邃暗部、克制温暖的构图、细腻胶片颗粒。绝不出现正面人脸，但保留人的存在感：暮色逆光中的一对新人剪影，与仪式场地、待穿婚纱、远景背影、烛光长桌及散场后的空舞池共同勾勒出守护隐私的人像摄影世界。画面中不得出现任何可读文字或品牌标识。每张照片均采用 object-fit cover 并按「素材」中指定的 object-position 定位，配 4px 圆角与 1px 骨白/15% 细框；图注以 Manrope 13px 烟灰置于画框下方，画面编号以 Italiana 排印。代码绘制元素：favicon、纯文字字标、画面编号、档期状态点、灯箱外框与分割线。图标仅限 lucide-react，描边宽度 1.5。

## 品牌语气
沉静、具体、略带冷幽默，宛如凌晨一点正在修图的摄影师。短促直白的陈述句、确切数字，拒绝 SEO 废话，拒绝「定格您的专属浪漫时刻」式陈词滥调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/wedding-photographer-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
