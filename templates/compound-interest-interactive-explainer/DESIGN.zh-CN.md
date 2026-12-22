---
name: "复利互动讲解页"
name_en: "Compound Interest Interactive Explainer"
colors:
  paper: "#F6F1E7"
  paper2: "#EEE6D6"
  card: "#FFFDF8"
  ink: "#1E2226"
  muted: "#5B6168"
  rule: "#D9CFBD"
  slate: "#6E7F91"
  green: "#2F8F5B"
  greendeep: "#1F6B42"
  coral: "#E2684A"
  coraltint: "#F7DCD2"
  amber: "#D9A43B"
typography:
  display_headings_h1_64_68px_desktop_40_44px_mobile_h2_44_50px_desktop_32_36px_mobile_weight_400_with_opsz_auto_and_a_slight_negative_tracking_0_01em_italic_400_used_for_one_emphasized_phrase_per_heading: { family: "Fraunces Variable", weights: [400, 600] }
  ui_and_body_text_body_18_30px_labels_14px_weight_600_uppercase_tracking_0_08em_buttons_15px_weight_600: { family: "Public Sans Variable", weights: [400, 500, 600] }
  all_numbers_counter_slider_readouts_tooltips_axis_ticks_formula_table_tabular_figures_always: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基准单位。页面容器最大宽度 1240px，左右内边距 24px（640px 以下 16px）。区块上下内边距桌面端 128px、移动端 80px。正文栏宽上限 62ch。卡片内边距 28px（移动端 20px）。桌面端 12 列栅格，列间距 32px。"
radius: "卡片与图表槽 18px；滑块轨道全圆；按钮与分段控件 999px 胶囊；悬停提示框 10px；插画 14px 并配 1px rule 色边框。"
---

# 复利互动讲解页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白 paper** `#F6F1E7` — 页面暖米白底色
- **浅羊皮 paper2** `#EEE6D6` — 交替区块背景与图表内嵌底槽
- **卡片白 card** `#FFFDF8` — 控制面板、图表卡片、问答条目与滑块按钮
- **炭墨 ink** `#1E2226` — 标题、正文、坐标轴标签与十字准线
- **柔灰 muted** `#5B6168` — 次要文字、图注与刻度标签
- **细线灰 rule** `#D9CFBD` — 分隔细线、网格线、滑块轨道与卡片边框
- **板岩蓝 slate** `#6E7F91` — 所有图表中的本金投入层与晚起步者曲线
- **复利绿 green** `#2F8F5B` — 利息收益层、早起步者曲线、滑块已填充段、链接与主按钮
- **深绿 greenDeep** `#1F6B42` — 复利绿悬停态与浅绿底上的文字
- **珊瑚橙 coral** `#E2684A` — 仅用于通胀维度：今日购买力徽章、通胀滑块填充与缩水购物篮高亮
- **浅珊瑚 coralTint** `#F7DCD2` — 免责声明条底色（配炭墨文字）
- **琥珀黄 amber** `#D9A43B` — 仅用于反超交汇点标记圆点及其引线，不作他用

## 字体排版
- **展示标题（桌面端 H1 64/68px、移动端 40/44px；桌面端 H2 44/50px、移动端 32/36px），字重 400 开启 opsz auto 并略收字距 (-0.01em)；每个标题配一处 400 斜体强调短语** — Fraunces Variable（OFL），字重 400/600。请自托管字体文件。
- **界面与正文：正文 18/30px，标签 14px 字重 600 大写字距 0.08em，按钮 15px 字重 600** — Public Sans Variable（OFL），字重 400/500/600。请自托管字体文件。
- **全部数字：计数器、滑块读数、悬停提示、坐标刻度、公式与表格，始终启用等宽数字** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。页面容器最大宽度 1240px，左右内边距 24px（640px 以下 16px）。区块上下内边距桌面端 128px、移动端 80px。正文栏宽上限 62ch。卡片内边距 28px（移动端 20px）。桌面端 12 列栅格，列间距 32px。
- 圆角：卡片与图表槽 18px；滑块轨道全圆；按钮与分段控件 999px 胶囊；悬停提示框 10px；插画 14px 并配 1px rule 色边框。

## 动效语言
- 图表重绘：任意输入改变时，面积与折线路径在 0.5s 内按缓动 [0.22, 1, 0.36, 1] 形变过渡（通过 motion.path 动画驱动路径 'd'，两条路径始终保持相同点数以确保平滑插值）；滑块主动拖拽期间即时更新不补间，确保跟手流畅。
- 数字绝不生硬跳变：所有货币金额均通过 useTweenedNumber 在 0.6s 内平滑过渡。
- 滚动显影：区块标题与段落进入视口 25% 时从下方 16px 淡入上浮，耗时 0.6s，仅触发一次，同级元素错开 0.08s。
- 滚动叙事：激活步骤切换时，吸顶图表在 0.45s 内交叉淡换高亮图层；非激活步骤段落降至 35% 不透明度。
- 对比场景：点击「播放数十年」按钮后，年龄游标在 6s 内线性从较早起步年龄推进至 65 岁，通过 pathLength 逐步绘制两条曲线；曲线绘毕后 65 岁处的差距括号以弹簧动效弹出（0.6s，stiffness 160，damping 20）。
- 微交互：滑块拖拽时旋钮放大至 1.1 倍；分段控件通过 motion layoutId 滑动切换胶囊高亮；通胀开关切换时模式徽章文本在 0.25s 内垂直滑动替换。
- prefers-reduced-motion：关闭路径形变、数字补间、滚动显影与播放动画（直接展示游标位于 65 岁的完成态），仅保留瞬时状态切换与颜色过渡。

## 视觉与图像风格
首屏视觉锚点是精致的实时互动图表卡片本身，而非照片。配套视觉为四张定制水粉加彩铅质感编辑插画，绘于暖奶油纸底之上，色调呼应页面色盘（板岩蓝、叶绿、柔珊瑚、炭墨），每章一张，以 4:3 比例置于 14px 圆角框内，下方配 14px muted 色图注。图标统一用 18px Lucide，描边宽 1.75。其余视觉（图表、购物篮、括号、标记）全用 SVG 绘制。不使用图库照片、人物肖像或带有真实货币纹样的硬币。

## 品牌语气
平和、温暖而精准，如同精雕细琢的杂志深度科普。短句为主、数字具象，仅在描述图表内容时使用第二人称（「你的投入」、「你的余额」），绝不对读者发号施令。杜绝浮夸、焦虑营销，严禁出现「保证收益」或「你应该」类表述。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/compound-interest-interactive-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
