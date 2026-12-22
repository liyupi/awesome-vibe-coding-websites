---
name: "奢华腕表品牌网站"
name_en: "Luxury Watch Brand Website"
colors:
  onyx: "#0A0A0B"
  graphite: "#151619"
  rhodium: "#2A2D33"
  steel: "#8A9096"
  champagne: "#C8A96A"
  champagne_light: "#E3CB96"
  porcelain: "#EDEDEA"
typography:
  display_wordmark_headlines_model_names_roman_inscription_serif_often_tracked: { family: "Marcellus", weights: [400] }
  text_body_copy_form_labels_buttons_quiet_geometric_sans: { family: "Jost", weights: [300, 400, 500] }
  mono_spec_labels_prices_annotation_tags_uppercase_tracked_0_14em: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "舒朗方正：区块上下内边距桌面端 py-32 (128px) / 移动端 py-20；内容区 max-w-6xl px-6/px-10；规格表与事实行排布于 1px 铑灰细线上，行内边距 20px；除表单面板外不做多余边框盒体。"
radius: "近乎绝对直角：图片、面板与表格均为 0px 圆角；仅输入框与下拉选择框允许 2px 圆角；不使用胶囊标签或圆角卡片。"
---

# 奢华腕表品牌网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **缟玛瑙黑** `#0A0A0B` — 双页页面主底色——深邃中性近黑。
- **石墨灰** `#151619` — 浮起表面：表单面板、页脚通栏、定制器侧区。
- **铑灰** `#2A2D33` — 细线、表格分隔线、标注引线、输入框边框——以线条结构替代卡片框体。
- **冷钢灰** `#8A9096` — 次要文字：规格数值、图注、静息导航链接；手绘腕表金属中间调。
- **香槟金** `#C8A96A` — 唯一强调色：等宽标注、价格、选中芯片、表盘时标、秒针与下划线。
- **浅香槟金** `#E3CB96` — 香槟金的悬停与高亮态：链接悬停、价格强调、当前步骤编号。
- **瓷白** `#EDEDEA` — 主文字——主标题、正文、深色表盘上的腕表指针。

## 字体排版
- **展示字体 — 文字徽标、主标题、表款名（带罗马铭文气质的衬线体，常加宽字距）** — Marcellus（OFL），字重 400。请自托管字体文件。
- **正文字体 — 段落文案、表单标签、按钮（沉静几何无衬线）** — Jost（OFL），字重 300/400/500。请自托管字体文件。
- **等宽字体 — 规格标签、价格、构造标注，大写配 0.14em 字距** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：舒朗方正：区块上下内边距桌面端 py-32 (128px) / 移动端 py-20；内容区 max-w-6xl px-6/px-10；规格表与事实行排布于 1px 铑灰细线上，行内边距 20px；除表单面板外不做多余边框盒体。
- 圆角：近乎绝对直角：图片、面板与表格均为 0px 圆角；仅输入框与下拉选择框允许 2px 圆角；不使用胶囊标签或圆角卡片。

## 动效语言
- 首屏：微距表盘在页面加载时以 3s 从 scale 1.04 缓缩至 1，并随滚动呈现 0.08 倍轻微视差；压暗遮罩保持恒定。
- 工艺步骤：当每一步滚动越过视口 45% 位置时，其构造图标注引线逐条自绘展开（stroke-dashoffset 1→0，600ms，错峰 120ms），步骤编号点亮为浅香槟金。
- 摆轮：第四幅构造图中的摆轮以 3s ease-in-out 周期往复摆动 ±20°——这是全站唯一循环动效。
- 定制器：切换表盘与表带时，手绘腕表的填充色以 400ms 交叉淡变；价格行以 250ms 柔和淡入更新；选项芯片在 250ms 内展开香槟金下划线。
- 入场显影：区块与卡片通过 Motion whileInView 执行一次性淡入上浮（y 24→0，800ms cubic-bezier(0.16,1,0.3,1)），错峰 100ms。
- 在 prefers-reduced-motion 下：摆轮静止、关闭视差与缩放、引线直接完整呈现、所有入场显影退化为 200ms 纯透明度淡入。

## 视觉与图像风格
出自同一棚拍系列的博物馆级微距商业摄影，主体均为原创通用款腕表——素净无字表盘（仅简洁棒形时标）、机芯、精钢表链与皮质表带——置于哑光黑底面上受单侧柔光照亮，深邃阴影中流露香槟金与拉丝精钢高光，近黑背景、极浅景深。画面无人物、无手部、无品牌标志、无任何可辨识现实名表款型。六张照片均由 VibeFather 生成并下载至 public/images。

## 品牌语气
沉静、精准、从容不迫——宛如将精密规格表写成诗行；短促陈述句、等宽技术标注、全站零感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/luxury-watch-brand-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
