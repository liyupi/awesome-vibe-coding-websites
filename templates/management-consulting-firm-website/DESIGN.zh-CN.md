---
name: "管理咨询公司网站"
name_en: "Management Consulting Firm Website"
colors:
  offwhite: "#FBFAF6"
  mistpaper: "#F1EFE8"
  inknavy: "#1C2B36"
  steel: "#3E6680"
  steel_mist: "#E4EBF0"
  slate: "#5F6E78"
  rule: "#DDD9CF"
  brassline: "#A98A54"
typography:
  display_h1_h2_practice_titles_case_names_partner_names_the_wordmark_spectral_serif_boardroom_sharp: { family: "Spectral", weights: [500, 600] }
  text_and_ui_body_labels_buttons_forms_captions_tabular_numerals_for_metrics: { family: "Inter", weights: [400, 600, 700] }
spacing: "以 8px 为基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 112px、1024px 以下 84px、640px 以下 64px——宛如纸质备忘录的克制留白。字号体系：H1 clamp(44px, 6.4vw, 84px) Spectral 500、行高 1.04；H2 clamp(30px, 4vw, 50px) Spectral 500；业务标题 22px Spectral 600；量化指标数字 Spectral 600 40px 钢青蓝等宽数字；导语 Inter 400 17.5px / 1.65（90% 墨海军蓝）；正文 15.5px / 1.7（max-width 64ch）；区块标签 Inter 700 11px 大写、0.22em 字距、石板灰；图注 13px 石板灰。按钮：高度 50px，Inter 700 14px。主按钮：钢青蓝填充、素纸白文字。次按钮：1px 墨海军蓝描边。输入框：高度 50px、1px 细线灰边框、素纸白底色、聚焦钢青蓝边框。全站焦点环：2px 钢青蓝轮廓配 3px 偏移。"
radius: "卡片、按钮、输入框与摄影图统一 2px——呈现硬朗的备忘录折角；仅药丸徽章与业务领域选择胶囊使用 999px。"
---

# 管理咨询公司网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **素纸白** `#FBFAF6` — 全页底层画布背景。
- **雾纸灰** `#F1EFE8` — 交替区块背景（深度洞察、合伙人团队）与悬停填充。
- **墨海军蓝** `#1C2B36` — 主副标题与正文墨色、页脚背景与首屏遮罩。
- **钢青蓝** `#3E6680` — 主色：强调元素、主按钮、选中状态、量化指标数字与焦点外环。
- **浅钢雾** `#E4EBF0` — 选中态领域胶囊与卡片浅色铺底。
- **石板灰** `#5F6E78` — 次要文字、图注与区块标签。
- **细线灰** `#DDD9CF` — 1px 极细分割线、卡片边框与输入框边框。
- **黄铜细线** `#A98A54` — 克制的第二点缀色：业务编号、案例刻度线与小型大写装饰细节。

## 字体排版
- **展示字体：H1、H2、业务标题、案例名称、合伙人姓名、文字标志 — Spectral 衬线体，凌厉如董事会备忘录** — Spectral（OFL），字重 500/600。请自托管字体文件。
- **正文与界面字体：正文、标签、按钮、表单、图注；所有指标采用等宽数字** — Inter（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 112px、1024px 以下 84px、640px 以下 64px——宛如纸质备忘录的克制留白。字号体系：H1 clamp(44px, 6.4vw, 84px) Spectral 500、行高 1.04；H2 clamp(30px, 4vw, 50px) Spectral 500；业务标题 22px Spectral 600；量化指标数字 Spectral 600 40px 钢青蓝等宽数字；导语 Inter 400 17.5px / 1.65（90% 墨海军蓝）；正文 15.5px / 1.7（max-width 64ch）；区块标签 Inter 700 11px 大写、0.22em 字距、石板灰；图注 13px 石板灰。按钮：高度 50px，Inter 700 14px。主按钮：钢青蓝填充、素纸白文字。次按钮：1px 墨海军蓝描边。输入框：高度 50px、1px 细线灰边框、素纸白底色、聚焦钢青蓝边框。全站焦点环：2px 钢青蓝轮廓配 3px 偏移。
- 圆角：卡片、按钮、输入框与摄影图统一 2px——呈现硬朗的备忘录折角；仅药丸徽章与业务领域选择胶囊使用 999px。

## 动效语言
- 缓动曲线：显现采用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单状态切换采用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。节奏精准从容，切合合伙人气质。
- 显现：包裹在 <Reveal> 中的内容块初始为 opacity 0、translateY(12px)，当进入视口 12% 时通过 Motion whileInView（viewport once）以 700ms --ease-out 落位；同级元素错峰 70ms。
- 首屏：作战室摄影图微微压暗并稳定落位；H1 两行标题以 130ms 错峰上升 16px；核心专长词下方绘制出一道 1px 黄铜细线。
- 业务卡片：黄铜编号 01–05 依次跳数显现一次；悬停时从左侧滑入一道 2px 钢青蓝边线。
- 洞察网格：卡片以 4px 轻升显现；悬停时标题下方绘出细线，阅读时长跳变为黄铜细线色。
- 案例区：指标数字在进入视野时向上计数一次（600ms）；「（示例数据）」注记始终保持静止不参与动画。
- 合伙人区：悬停时人像轻放至 1.03，一句话履历交叉淡入。
- 咨询表单：业务领域胶囊选中时由浅钢雾切换为钢青蓝填充；校验未通过提交时轻晃 4px 并显示行内提示；提交后以 300ms --ease-io 切换为确认态——手绘钢青蓝「RECEIVED」备忘录印章缩放落印，显示「感谢您，[NAME]。」与「一位合伙人将在两个工作日内回复——带着真问题，而不是一份模板 PPT。」
- 链接：.link-draw 在悬停与 focus-visible 时用 260ms 生长出 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭所有计数、绘制、缩放与错峰动画；元素保持静止就位；保留色彩与边框悬停反馈。在 index.css 中使用 CSS @media 并结合组件内 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
风格统一的实拍风摄影：阴天自然窗光下的董事会会议室、深沉墨海军蓝基调、资深顾问的笃定神态。首屏展现合伙人作战室讨论场景（AI 生成的虚构人物围绕文件长桌深度研讨——无可读文字）；合伙人肖像为同一光影下的 AI 生成虚构顾问；另有一张细节特写展现带抽象批注标记的纸质文档（无可读字词）。全站无任何客户商标，画面中无可读文字。每张照片采用 object-fit: cover 与「素材」指定的 object-position，圆角 2px，无投影。图注使用 Inter 13px 石板灰。纯代码绘制元素：favicon、业务编号、RECEIVED 印章、领域胶囊与指标行。图标仅限 lucide-react，描边宽度 1.75。

## 品牌语气
合伙人直述口吻：短促笃定的陈述句、直面真实取舍、偶有克制的冷幽默。绝不使用「协同效应」之类的空洞套话。每一个数据均附带示例标注。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/management-consulting-firm-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
