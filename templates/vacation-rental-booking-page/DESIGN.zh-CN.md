---
name: "度假屋预订页"
name_en: "Vacation Rental Booking Page"
colors:
  cream: "#F7F3E9"
  bark: "#EFE8D9"
  card: "#FDFBF5"
  timber: "#4A3A2C"
  pine: "#2E3B2E"
  moss: "#6E7F5E"
  clay: "#B5652F"
  clay_deep: "#97521F"
  rust: "#8C4A3C"
  rule: "#DFD6C3"
typography:
  display_h1_h2_h3_the_property_name_totals_day_prices_the_wordmark: { family: "Bitter", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_nav_form_fields_captions_all_money_math_font_variant_numeric_tabular_nums: { family: "Work Sans", weights: [400, 500, 600] }
spacing: "采用 8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，栏间距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号层级：H1 clamp(44px, 6.4vw, 88px) Bitter 600、行高 1.02；H2 clamp(32px, 4.2vw, 54px) Bitter 600、行高 1.08；H3 24px Bitter 600；导语 Work Sans 400 18px/1.7 原木深棕 88%；正文 Work Sans 400 16px/1.7（最大行宽 64ch）；眉标 Work Sans 600 12px 全大写、字距 0.16em 苔藓橄榄，前接一条 24px × 2px 陶土暖橙短线并留 12px 间距；图注 Work Sans 400 13px 苔藓橄榄。按钮高 50px，左右内边距 26px，Work Sans 600 14px、字距 0.04em；主按钮陶土暖橙底配卡片暖白字，次按钮 1px 原木深棕描边配原木深棕字；小号按钮高 38px。输入框高 50px，1px 细线亚麻边框、卡片暖白底、16px Work Sans，聚焦时边框变陶土暖橙。全局焦点环：2px 陶土暖橙轮廓线配 3px 偏移。"
radius: "卡片、输入框、芯片、照片、日历面板与预订确认卡统一使用 12px。仅胶囊标签、人数步进按钮与地图定位针使用 999px。"
---

# 度假屋预订页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油米白** `#F7F3E9` — 全站主页面背景。
- **树皮浅棕** `#EFE8D9` — 交替区块背景（木屋设施、周边指南），以及行与芯片的悬停底色。
- **卡片暖白** `#FDFBF5` — 卡片表面（日历面板、价格明细、入住须知、表单、图库图注）与输入框填充色。
- **原木深棕** `#4A3A2C` — 标题与正文文本、主描边按钮与图标颜色。
- **松针深绿** `#2E3B2E` — 页脚背景、照片暗角遮罩（rgba(46,59,46,x)）与深色日历顶栏。
- **苔藓橄榄** `#6E7F5E` — 辅助文字、眉标、图注、可订日期房价与周末价强调色。
- **陶土暖橙** `#B5652F` — 唯一主强调色：主按钮、选中日期填充、总价数字、焦点环与地图定位针。
- **深陶土棕** `#97521F` — 主按钮悬停色与选中日期区间的起止边缘。
- **铁锈红褐** `#8C4A3C` — 已订日期删除线色、规则警示图标与「起价」标注。
- **细线亚麻** `#DFD6C3` — 1px 发丝分隔线、卡片边框、输入框边框与日历网格线。

## 字体排版
- **展示字体：H1、H2、H3、木屋名称、总价、每日房价与字标** — Bitter（OFL），字重 500/600。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、导航、表单字段、图注与全部金额运算（font-variant-numeric tabular-nums）** — Work Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，栏间距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号层级：H1 clamp(44px, 6.4vw, 88px) Bitter 600、行高 1.02；H2 clamp(32px, 4.2vw, 54px) Bitter 600、行高 1.08；H3 24px Bitter 600；导语 Work Sans 400 18px/1.7 原木深棕 88%；正文 Work Sans 400 16px/1.7（最大行宽 64ch）；眉标 Work Sans 600 12px 全大写、字距 0.16em 苔藓橄榄，前接一条 24px × 2px 陶土暖橙短线并留 12px 间距；图注 Work Sans 400 13px 苔藓橄榄。按钮高 50px，左右内边距 26px，Work Sans 600 14px、字距 0.04em；主按钮陶土暖橙底配卡片暖白字，次按钮 1px 原木深棕描边配原木深棕字；小号按钮高 38px。输入框高 50px，1px 细线亚麻边框、卡片暖白底、16px Work Sans，聚焦时边框变陶土暖橙。全局焦点环：2px 陶土暖橙轮廓线配 3px 偏移。
- 圆角：卡片、输入框、芯片、照片、日历面板与预订确认卡统一使用 12px。仅胶囊标签、人数步进按钮与地图定位针使用 999px。

## 动效语言
- 缓动曲线：显现与日历过渡采用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；月份切换与表单切换采用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。全站不使用弹性回弹。
- 显现动效：由 <Reveal> 包裹的区块从不透明度 0、translateY(16px) 起步，露出 15% 时（Motion whileInView，viewport once）以 700ms --ease-out 平缓就位，同级元素通过 index 属性交错 80ms。
- 首屏照片：加载时在 2400ms 内以 --ease-out 从 1.06 缩放至 1.0；随页面滚动平移 0% 至 10%（Motion useScroll，offset ['start start', 'end start']），同时标题块渐隐至 0.3。H1 从 translateY(24px) 以 140ms 交错升起。「每晚 $[NIGHTLY] 起」最后滑入并伴随一条 2px 细下划线绘制。
- 图库：悬停时照片上移 6px 且图注条略微加深；点击打开灯箱（82% 不透明度松针深绿遮罩、图片最高 82vh、卡片暖白图注、X 关闭、方向键与 Escape 导航），伴随 240ms 淡入与 8px 缩放落定。
- 日历：切换月份时在 280ms 内以 --ease-io 水平滑动 24px（AnimatePresence mode 'wait'）。悬停日期格时房价数字上浮 2px。选定入住日填充陶土暖橙；选定退房日后以 15% 不透明度的陶土暖橙圆角色带串联整段区间；点击已订日期格以 4px 横向微颤拒绝选中。价格明细逐行重绘（每行上移 8px 淡入、交错 60ms），总价在 500ms 内滚动计数至新数值。
- 价格明细：当入住晚数达到 7 晚时，周租优惠行显现并绘制一枚苔藓橄榄勾选图标。
- 入住须知：每条规则显现时伴随其图标一次性描边绘制（stroke-dashoffset），彼此交错 80ms。
- 手绘小地图：进入视口时道路线条在 800ms 内绘制完成，随后定位针轻柔落下，周边点位以 100ms 交错弹出。
- 预订表单：人数步进器数字变化时在 240ms 内轻度脉动 1.0→1.15→1.0；提交后表单滑出、RequestCard 以 320ms --ease-io 上浮 16px 滑入；预订编号（brandInitials + '-' + 四位数字）在 700ms 内逐字键入显现。
- 顶部栏：位于首屏上方时透明并配卡片暖白文字；滚动超过 40px 后在 250ms 内过渡为 94% 不透明度奶油米白、backdrop-filter blur(10px)、原木深棕文字与 1px 细线亚麻底边；右侧始终保留小巧的陶土暖橙「立即预订」→ #book 按钮。
- 链接：.link-draw 在悬停与 focus-visible 时，于 300ms 内将一条 1px currentColor 下划线宽度从 0% 延展至 100%。
- prefers-reduced-motion: reduce — 禁用首屏缩放与视差、H1 上浮、小地图描边、数字滚动、逐字键入、拒绝微颤与滑动切换（直接呈现静止态）；保留颜色与边框悬停反馈。在 index.css 使用 CSS @media 并在组件中结合 Motion 的 useReducedMotion。

## 视觉与图像风格
仅采用真实纪实风格摄影，温润木质氛围，全部六张照片专为本模板以统一风格制作：黄昏提灯暖光与清晨薄雾、原木与苔藓色调、纪实编辑质感与细腻颗粒。画面中绝不出现人物——仅呈现外景、室内空间、门廊与湖畔码头，无任何可读文字或徽标。每张照片均采用 object-fit cover 及「素材」中指定的 object-position、12px 圆角、无阴影；落在奶油米白底上的照片配 1px 细线亚麻描边。照片下方配 Work Sans 13px 苔藓橄榄图注。代码绘制元素：favicon、纯文字字标、手绘小地图、价格胶囊、勾选圆圈与分隔线。图标仅使用 lucide-react，描边宽度统一为 1.5。

## 品牌语气
温暖而实在，宛如房东贴在冰箱门上的便签。短句为主，写明精确数字（英里、分钟、美元），杜绝「静谧栖居」「避世桃源」等陈词滥调，也不使用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/vacation-rental-booking-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
