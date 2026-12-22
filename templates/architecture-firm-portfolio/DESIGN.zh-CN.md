---
name: "建筑事务所作品集"
name_en: "Architecture Firm Portfolio"
colors:
  concrete: "#F2F1EE"
  concrete_deep: "#E8E6E1"
  paper: "#FBFAF8"
  ink: "#1A1B1D"
  ink_soft: "#5C5F63"
  rust: "#B0491F"
  rust_deep: "#8F3A17"
  hairline: "#D6D4CE"
  drawing: "#B9B7B0"
typography:
  display_h1_h2_project_names_the_wordmark_typology_filter_labels_archivo_in_wide_uppercase_with_letterspacing: { family: "Archivo", weights: [600, 800] }
  text_and_ui_body_facts_values_captions_buttons_plan_room_labels_numbers_tabular_numerals_for_areas: { family: "IBM Plex Sans", weights: [300, 400, 500] }
spacing: "以 8px 为基准单位。容器最大宽度 1280px 并居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 120px、1024px 以下 88px、640px 以下 72px——建筑作品在尺度顶端留白呼吸。区块标题采用 SectionNumber 编号系统：铁锈红 Archivo 800 13px 的 '01' + 宽字距大写 Archivo 600 13px 标签 + 延伸至容器边缘的 1px 细线灰横线。字号阶梯：H1 clamp(44px, 6.4vw, 92px) Archivo 800 大写，行高 1.0，字距 0.01em；H2 clamp(30px, 3.8vw, 52px) Archivo 800 大写；项目名 Archivo 800 26px 大写；导语 IBM Plex 300 19px / 1.7 墨黑 92%；正文 16px / 1.75（最大行宽 64ch）；标签 IBM Plex 500 11px 大写字距 0.22em 柔墨；参数值 IBM Plex 400 15px 等宽数字。按钮：高度 48px，Archivo 600 13px 大写字距 0.08em；主按钮墨黑填充配素混凝土文字，次按钮 1px 墨黑边框配墨黑文字。输入框：高度 48px，1px 细线灰边框，绘图纸填充，聚焦时变为墨黑边框。全局焦点环：2px 铁锈红 outline，偏移 3px。"
radius: "所有元素一律 0px——卡片、按钮、输入框、图片、平面图面板无一例外。事务所只画方角。"
---

# 建筑事务所作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **素混凝土** `#F2F1EE` — 全站页面主背景。
- **深混凝土** `#E8E6E1` — 交替区块背景（索引行、奖项列表）与悬停填充色。
- **绘图纸** `#FBFAF8` — 项目参数栏、咨询卡片、平面图面板表面色。
- **墨黑** `#1A1B1D` — 标题、正文、平面图墙体线条与图标颜色。
- **柔墨** `#5C5F63` — 次要文本、图注、标签与参数数值。
- **铁锈红** `#B0491F` — 唯一强调色：区块编号、筛选激活态、平面图尺寸标尺刻度、焦点外框与咨询提交按钮。
- **深铁锈** `#8F3A17` — 悬停与按下状态。
- **细线灰** `#D6D4CE` — 全站 1px 细线：列表行、参数网格、平面图边框与分隔线。
- **制图灰** `#B9B7B0` — 平面图剖面斜线填充与家具线条（浅于墨黑）。

## 字体排版
- **展示字体：H1、H2、项目名称、文字标志、建筑类型筛选标签——宽字距全大写 Archivo** — Archivo（OFL），字重 600/800。请自托管字体文件。
- **正文与界面字体：正文、参数数值、图注、按钮、平面图房间标注、数字（面积采用等宽数字）** — IBM Plex Sans（OFL），字重 300/400/500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1280px 并居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 120px、1024px 以下 88px、640px 以下 72px——建筑作品在尺度顶端留白呼吸。区块标题采用 SectionNumber 编号系统：铁锈红 Archivo 800 13px 的 '01' + 宽字距大写 Archivo 600 13px 标签 + 延伸至容器边缘的 1px 细线灰横线。字号阶梯：H1 clamp(44px, 6.4vw, 92px) Archivo 800 大写，行高 1.0，字距 0.01em；H2 clamp(30px, 3.8vw, 52px) Archivo 800 大写；项目名 Archivo 800 26px 大写；导语 IBM Plex 300 19px / 1.7 墨黑 92%；正文 16px / 1.75（最大行宽 64ch）；标签 IBM Plex 500 11px 大写字距 0.22em 柔墨；参数值 IBM Plex 400 15px 等宽数字。按钮：高度 48px，Archivo 600 13px 大写字距 0.08em；主按钮墨黑填充配素混凝土文字，次按钮 1px 墨黑边框配墨黑文字。输入框：高度 48px，1px 细线灰边框，绘图纸填充，聚焦时变为墨黑边框。全局焦点环：2px 铁锈红 outline，偏移 3px。
- 圆角：所有元素一律 0px——卡片、按钮、输入框、图片、平面图面板无一例外。事务所只画方角。

## 动效语言
- 缓动函数：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显影与筛选重排；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于平面图绘制与咨询表单切换。结构严谨，从容不迫。
- 入场显影：由 <Reveal> 包裹的区块初始状态为 opacity 0、translateY(14px)，进入视口 12% 时在 700ms 内以 --ease-out 落位（Motion whileInView，viewport once）。同级元素错峰 70ms。
- 首屏主视觉：大幅项目照片在 2800ms 内从 1.04 缩放至 1.0；事务所名称字符以 40ms 错峰上浮；区块编号 '01' 最后轻点显现。
- 索引筛选：列表行使用 Motion layout 配合 AnimatePresence mode 'popLayout'；退场行 180ms 淡出，留存行 380ms --ease-io 平滑滑动；计数交叉淡变；空索引状态（默认值下不会触发，但仍需实现）显示「该建筑类型暂无作品——档案如实呈现。」并附「重置」按钮。
- 索引列表行：悬停时填充深混凝土并从左侧滑入 4px 铁锈红竖线；配图饱和度降低 5%。
- 平面图绘制：平面图进入视口后，墙体线条在 1100ms 内通过 stroke-dashoffset 逐笔绘出，随后房间标注以 60ms 错峰淡入，铁锈红尺寸刻度跳出，斜线填充最后落位。减弱动态效果下直接完整呈现。
- 参数栏：数值在显现时执行一次递增计数（面积采用等宽数字，600ms）。
- 项目咨询：校验未通过时水平抖动 4px 并显示行内提示；提交后 280ms --ease-io 切换为已送达状态——绘制的铁锈红方形印章「已收悉」从 6deg 旋转落定至 -3deg。
- 获奖记录：列表行以 40ms 错峰显现；年份跨度保持静止。
- 链接：.link-draw 在悬停与 focus-visible 时于 250ms 内拉出 1px 墨黑下划线。
- prefers-reduced-motion: reduce——关闭缩放、错峰、绘制与数字递增，一切静止完整呈现。在 index.css 使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
建筑摄影共六张，均为本模板同批次定制拍摄：阴天均匀漫射光、素混凝土与浅色木材、低饱和绿植、正立面与一点透视构图；事务所照片为 AI 生成的虚构建筑师工作场景（一致的阴天窗光）；建筑摄影保持无人且无可读招牌。每张照片均采用 object-fit cover 及素材章节指定的 object-position，0px 直角，无阴影；素混凝土底上的照片加 1px 细线灰描边。图注用 IBM Plex 12px 柔墨色。纯代码绘制：各项目平面图（墙体、斜线填充、家具线、房间标注、尺寸刻度——纯 SVG 几何）、区块编号系统、「已收悉」印章与 favicon。图标仅限 lucide-react，线宽 1.5，克制使用（ArrowUpRight、Plus、Check、X、ArrowRight）。

## 品牌语气
精准而沉静，宛如一套建筑技术说明书。使用简短的陈述句和精确的数字（平方米、年份），除非涉及结构逻辑，否则不对光影大发诗意。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/architecture-firm-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
