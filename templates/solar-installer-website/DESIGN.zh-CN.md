---
name: "太阳能安装商网站"
name_en: "Solar Installer Website"
colors:
  sunwhite: "#FDFBF6"
  skymist: "#EEF4F8"
  card: "#FFFFFF"
  navy: "#1B3A5C"
  navy_deep: "#12293F"
  navy_mist: "#E3EDF5"
  slate: "#5A6B78"
  amber_sun: "#F0A419"
  amber_deep: "#D08A0A"
  rule: "#DEE5EA"
  good: "#2E8B62"
typography:
  display_h1_h2_h3_step_titles_the_savings_figure_the_wordmark: { family: "Manrope", weights: [700, 800] }
  text_and_ui_body_eyebrows_buttons_form_fields_captions_tabular_numerals_for_all_math: { family: "Public Sans", weights: [400, 600, 700] }
spacing: "8px 基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 clamp(42px, 6.4vw, 80px) Manrope 800、行高 1.03；H2 clamp(28px, 3.8vw, 46px) Manrope 800；H3 20px Manrope 700；年省金额 Manrope 800 44px 琥珀色等宽数字；导语 Public Sans 400 17.5px / 1.65 深海军蓝 90%；正文 15.5px / 1.7（最大行宽 64ch）；眉标 Public Sans 700 12px 大写、字距 0.16em 石板灰；说明文字 13px 石板灰。按钮：高 50px，Public Sans 700 14px；主按钮深海军蓝底配卡片白字，次按钮 1px 深海军蓝边框配深海军蓝字。输入框：高 50px，1px 细线灰边框、卡片白底，聚焦为深海军蓝边框。全站焦点环：2px 深海军蓝外轮廓加 3px 偏移。"
radius: "卡片、按钮、输入框、标签、计算器与照片均使用 14px 圆角。仅胶囊徽章、小标签与太阳图形使用 999px。"
---

# 太阳能安装商网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖日白** `#FDFBF6` — 全站页面背景底色。
- **天雾蓝** `#EEF4F8` — 交替区块底色（流程、案例）、悬停填充、标签底色。
- **卡片白** `#FFFFFF` — 计算器面板、金融方案卡片、评估表单与确认态。
- **深海军蓝** `#1B3A5C` — 主色：标题文字、主按钮、选中标签、焦点环。
- **暗海蓝** `#12293F` — 悬停态、页脚背景、首屏深色叠层字色。
- **海雾浅蓝** `#E3EDF5` — 选中屋顶选项、步骤序号底圆、标签芯片。
- **石板灰** `#5A6B78` — 次要文字、图注、眉标、计算假设说明。
- **琥珀日光** `#F0A419` — 唯一强调色：年省金额数字、太阳图形、滑块已选进度、焦点可见细节、案例发电量数字。
- **深琥珀** `#D08A0A` — 琥珀色悬停与按压态。
- **细线灰** `#DEE5EA` — 1px 细线、卡片边框、输入框边框与分隔线。
- **校验绿** `#2E8B62` — 信任背书对勾、确认态对勾与「并网通电」点缀。

## 字体排版
- **展示字体：H1、H2、H3、步骤标题、省电金额、文字标志** — Manrope（OFL），字重 700/800。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单项、图注；所有算术数字启用等宽数字** — Public Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 clamp(42px, 6.4vw, 80px) Manrope 800、行高 1.03；H2 clamp(28px, 3.8vw, 46px) Manrope 800；H3 20px Manrope 700；年省金额 Manrope 800 44px 琥珀色等宽数字；导语 Public Sans 400 17.5px / 1.65 深海军蓝 90%；正文 15.5px / 1.7（最大行宽 64ch）；眉标 Public Sans 700 12px 大写、字距 0.16em 石板灰；说明文字 13px 石板灰。按钮：高 50px，Public Sans 700 14px；主按钮深海军蓝底配卡片白字，次按钮 1px 深海军蓝边框配深海军蓝字。输入框：高 50px，1px 细线灰边框、卡片白底，聚焦为深海军蓝边框。全站焦点环：2px 深海军蓝外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签、计算器与照片均使用 14px 圆角。仅胶囊徽章、小标签与太阳图形使用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现与数字变化；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单状态切换。整体明快笃定。
- 显现：包裹在 <Reveal> 中的区块初始为 opacity 0、translateY(12px)，进入视口 15% 时以 650ms --ease-out 落位（Motion whileInView，viewport once）。同级元素错峰 70ms。
- 首屏：屋顶照片在 2400ms 内从 1.04 缩放到 1.0；标题旁一枚太阳小图形升起并一次性绘出光芒（开启减弱动效时关闭）。
- 计算器：电费滑块的琥珀色进度条紧随滑块手柄；每项结果在 500ms --ease-io 内平滑跳数（等宽数字保持宽度稳定）；回本年限随短下划线绘制轻跳一下；切换屋顶选项时装机容量行交叉淡入。
- 安装流程：随滚动步骤连接线从左到右绘出（scaleX）；步骤编号依次弹出一次。
- 付款方案卡片：悬停上移 3px；「最适合」说明行交叉淡入并高亮示例。
- 案例库：悬停时照片微放大 1.02 且发电量数字转为琥珀色轻跳；卡片错峰显现。
- 评估表单：校验未通过时抖动 4px 并显示行内提示；提交后 300ms --ease-io 切换至确认态——手绘太阳+屋顶印章缩放显现，并展示「我们将在两天内致电」及从计算器同步过来的月均电费。
- 链接：.link-draw 在悬停及 focus-visible 时用 280ms 延展出 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭所有缩放、绘制、跳数与弹出动效（数值立即到位），保留颜色与边框悬停态。在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。

## 视觉与图像风格
风格统一的阳光实景摄影，六张均为本模板定制：辽阔蓝天、深色光伏板屋顶、温暖日光——涵盖街景住宅、光伏阵列细节、逆变器与整洁布线；绝不含人物（无人脸、无手部）。无可读文字或标牌；光伏板保持通用外观（无厂商标记）。所有照片均采用 object-fit: cover 配合素材中指定的 object-position，14px 圆角，无阴影；置于暖日白底上的照片加 1px 细线灰描边。图注使用 Public Sans 13px 石板灰。代码绘制图形：太阳图形、滑块、步骤连接线、印章、标签与 favicon。图标仅用 lucide-react，描边宽度 1.75。

## 品牌语气
坦率明朗，就像施工队里最靠谱的估价师：真实数字、写明前提、零推销施压，偶尔还能拿阴天开个小玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/solar-installer-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
